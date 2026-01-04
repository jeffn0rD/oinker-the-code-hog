# Analysis & Generation IR Specification (v0.1.0)

> NOTE: This is a living draft. YAML spec fragments (in `spec/ir/**/*.yaml`)
> reference this file by section and/or line. Keep headings stable; when
> editing, prefer adding subsections over renaming/removing existing ones.

---

## 1. Introduction

### 1.1 Purpose

This specification defines a language-agnostic **Intermediate Representation (IR)** for:

- Analyzing existing code (starting with Python).
- Representing algorithms, control flow, data flow, and side effects in a uniform graph form.
- Driving code generation and refactoring tools from that graph.
- Enabling an iterative loop: **code → IR → transformed IR → new code → IR …**.

The IR is designed to be:

- **Language-agnostic**: one conceptual model, multiple language frontends.
- **Round-trippable**: for a supported language subset, code → IR → code should be functionally equivalent.
- **Analysis-friendly**: suitable for static and (later) dynamic analysis, pattern mining, and complexity estimation.
- **Generation-friendly**: rich enough to serve as the direct input to code generators.

### 1.2 Design Goals

The IR should:

1. **Support static analysis first**, with a clear path to integrate dynamic information later.
2. **Represent hierarchy and scope**:
   - Projects → Modules → Scopes (module, class, function, lambda, block).
3. **Represent control flow**:
   - Control Flow Graphs (CFGs) with per-statement nodes and edges.
4. **Represent data flow**:
   - Variable/symbol definitions and uses.
   - Cross-scope data through calls and returns.
5. **Represent side effects**:
   - IO, environment access, global mutations, network/DB, logging, etc.
6. **Support abstraction and views**:
   - From detailed statement-level CFGs to higher-level “views” (module graph, IO map, etc.).
7. **Be schema-driven**:
   - JSON Schema (versioned) for IR instances.
   - YAML spec fragments referencing this document.

### 1.3 Non-Goals (for v0.1.0)

For the initial version:

- No full-blown type system or sound type inference.
- No detailed GC or lifetime modeling beyond very coarse hints.
- No concurrency semantics beyond basic async/await representation.
- No guarantee of **syntactic** equivalence in round-trips (only functional / behavioral equivalence).

Future versions may expand on these.

---

## 2. High-Level Architecture

### 2.1 Core Concepts

The IR is structured around these core entities:

- **ProjectIR**: root of an analysis or generation unit; aggregates modules.
- **ModuleIR**: represents a single module/file.
- **ScopeIR**: represents a lexical scope (module, class, function, lambda, block).
- **SymbolIR**: describes named entities (variables, parameters, functions, classes, modules) within scopes.
- **ControlFlowGraphIR (CFG)**: describes control flow within a scope.
  - **NodeIR**: per-statement or control structure nodes.
  - **EdgeIR**: directed edges connecting nodes, with edge kinds (normal, true/false branch, exception, etc.).
- **ExpressionIR**: language-agnostic representation of expressions (names, calls, operators, literals, etc.).
- **SideEffectIR**: classification and description of side effects.
- **ContextSummaryIR**: scope-level summary of inputs, outputs, and side effects.
- **FunctionSignatureIR / ParameterIR**: function/method signatures.
- **CallBindingIR / ArgumentBindingIR**: mapping from call sites to callee scopes and parameters.

### 2.2 Language Frontends

Each language frontend (e.g. Python) is responsible for:

- Parsing source code into its native AST.
- Mapping that AST into the common IR:
  - Creating `ModuleIR`, `ScopeIR`, `SymbolIR`, `ControlFlowGraphIR`, etc.
  - Populating `ExpressionIR` for expressions.
  - Populating `SideEffectIR` using language-specific rules and registries.
- Ensuring the generated IR conforms to the JSON Schema for the current version.

The IR itself is language-agnostic; language-specific aspects are confined to:

- Frontend mapping logic.
- Side-effect classification rules.
- Optional type and lifetime hints.

### 2.3 Analysis and Generation Loop

The IR supports an iterative loop:

1. **Analysis**: Existing code (e.g. Python) is parsed and translated to IR.
2. **Transformation**: IR is analyzed and transformed:
   - Pattern detection, refactoring, optimization, re-structuring.
3. **Generation**: New code is generated from the transformed IR:
   - Potentially in the same or a different language.
4. **Re-analysis**: Generated code is re-analyzed to IR for:
   - Equivalence checking.
   - Metrics, validation, and further iteration.

The IR is the central exchange format between these stages.

---

## 3. IR Entities

This section provides conceptual definitions of the IR entities. Each entity also has a dedicated YAML spec fragment under `spec/ir/entities/*.yaml`, which refines this description and aligns with the JSON Schema.

### 3.1 ProjectIR

**Concept**: The top-level container for an analysis/generation unit.

**Responsibilities**:

- Group related modules.
- Provide global metadata (schema version, project name/id, configuration hints).

**Key properties (conceptually)**:

- `schema_version: str` — version of the IR schema (e.g. `"0.1.0"`).
- `modules: List<ModuleIR>` — modules belonging to this project.

**Invariants**:

- All `ModuleIR.id` values within a `ProjectIR` are unique.
- All referenced scopes/symbols must belong to modules in the same `ProjectIR` (or be marked external).

### 3.2 ModuleIR

**Concept**: Represents a single module (typically a source file).

**Responsibilities**:

- Identify the module (name, filesystem path).
- Group top-level scopes and symbols in that module.

**Key properties**:

- `id: str` — unique identifier, e.g. `"mod:pkg.module"`.
- `name: str` — logical name, e.g. `"pkg.module"`.
- `file: str` — file path or URI.
- `scopes: List<ScopeIR>` — all scopes defined in this module (module scope itself, plus nested scopes).

**Invariants**:

- Exactly one `ScopeIR` of `kind="module"` must correspond to the module-level scope.
- All `ScopeIR.parent` inside this module either:
  - Refer to another scope within this module, or
  - Are `null` for the module-level scope.

### 3.3 ScopeIR

**Concept**: Represents a **lexical scope** in the program.

**Kinds**:

- `"module"` — module/file level.
- `"class"` — class definition.
- `"function"` — function or method (`def`, `async def`).
- `"lambda"` — lambda expression.
- `"block"` — optional finer-grained block (e.g. `if` body, loop body) if modeled separately.

**Responsibilities**:

- Define the region within which symbols are resolved lexically.
- Group CFGs representing executable code for that scope.
- Expose a summarized view of inputs, outputs, and side effects (`ContextSummaryIR`).
- For callable scopes, hold a `FunctionSignatureIR`.

**Key properties**:

- `id: str` — globally unique within a project (e.g. `"scope:pkg.module:Class.method"`).
- `kind: str` — one of the above.
- `name: str` — human-readable identifier.
- `parent: Optional<ScopeID>` — parent lexical scope.
- `symbols: List<SymbolIR>` — declared symbols in this scope.
- `graphs: List<ControlFlowGraphIR>` — zero or more CFGs belonging to this scope.
- `context: ContextSummaryIR` — derived summary of inputs, outputs, side effects.
- `signature: Optional<FunctionSignatureIR>` — present for function/lambda scopes.
- `completion: "stub" | "partial" | "complete"` — degree of elaboration.
- `tags: List<str>` — free-form tags (e.g., `"api_endpoint"`, `"utility"`).

**Notable behaviors**:

- **Scopes may have zero CFGs**:
  - `completion="stub"` indicates interface-only or skeleton definitions.
  - This supports top-down design and generation before implementation.
- **Class scopes**:
  - Primarily containers for method/function scopes and class-level symbols.
  - May or may not have a CFG for class-body execution; this is configurable.

### 3.4 SymbolIR

**Concept**: Represents a named entity defined within a scope.

**Kinds**:

- `"variable"` — local variable, attribute, or module-level binding.
- `"parameter"` — function/method/lambda parameter.
- `"function"` — function or method symbol.
- `"class"` — class symbol.
- `"module"` — imported module symbol.

**Responsibilities**:

- Capture declaration site and properties of named entities.
- Serve as the anchor for type and lifetime hints.

**Key properties**:

- `name: str`
- `kind: str`
- `declared_in: ScopeID` — scope where the symbol is declared.
- `is_mutated: bool` — true if written to at least once in that scope.
- `is_captured: bool` — true if referenced in an inner scope (closure).
- `is_reassigned: bool` — true if assigned multiple times in the same scope.
- `is_effectively_const: bool` — heuristic; true if binding appears single-assignment.
- `type_info: Optional<TypeInfoIR>`
- `lifetime_hint: Optional[str]` — `"local" | "escape_to_heap" | "global" | "unknown"`.

### 3.5 ControlFlowGraphIR (CFG)

**Concept**: Represents control flow within a scope.

**Responsibilities**:

- Represent execution paths as nodes (`NodeIR`) and directed edges (`EdgeIR`).
- Anchor dataflow and side-effect annotations to specific control points.

**Key properties**:

- `id: str` — unique within the project.
- `scope: ScopeID` — the scope this CFG belongs to.
- `nodes: List<NodeIR>`
- `edges: List<EdgeIR>`

**Invariants**:

- `scope` must refer to an existing `ScopeIR`.
- Every `EdgeIR.from_node` and `EdgeIR.to_node` refers to `NodeIR.id` within the same CFG.
- There may be:
  - a designated `entry` node of kind `"entry"`,
  - a designated `exit` node of kind `"exit"`.

### 3.6 NodeIR

**Concept**: Represents an atomic control-flow step within a CFG, typically a single statement or control structure element.

**Kinds** (initial set):

- `"entry"` — entry point of a CFG.
- `"exit"` — normal exit point of a CFG.
- `"statement"` — a generic statement node (assignment, expression statement, etc.).
- `"call"` — a statement whose primary role is a function/method call.
- `"branch"` — a conditional branch decision point (e.g., `if` test).
- `"loop_header"` — loop entry/condition node.
- `"exception_handler"` — entry to exception handling block (e.g., `except`).

**Responsibilities**:

- Provide per-statement-level granularity for:
  - Variable reads/writes (`VarRefIR`).
  - Side effects (`SideEffectIR`).
  - Call structure (`CallBindingIR`).
  - Expressions (`ExpressionIR`).

**Key properties**:

- `id: str`
- `kind: str`
- `ast_span: SpanIR` — file/line/column range in source.
- `code: Optional[str]` — original source snippet.
- `expr: Optional<ExpressionIR>` — structured expression content (may be `None` initially).
- `reads: List<VarRefIR>`
- `writes: List<VarRefIR>`
- `side_effects: List<SideEffectIR>`
- `call: Optional<CallBindingIR>` — present if `kind="call"`.
- `tags: List<str>`

### 3.7 EdgeIR

**Concept**: Directed edge between nodes in a CFG.

**Kinds**:

- `"normal"` — fall-through or straightforward control flow.
- `"true"` / `"false"` — branch outcomes from conditional nodes.
- `"exception"` — edge representing exceptional control flow.
- `"break"` / `"continue"` — edges corresponding to loop control.
- `"return"` — edge from return site to `exit` node.

**Key properties**:

- `id: str`
- `from_node: NodeID`
- `to_node: NodeID`
- `kind: str`

### 3.8 ExpressionIR

**Concept**: A language-agnostic, structured representation of expressions.

**Responsibilities**:

- Allow reversible mapping from source expressions to IR and back.
- Support pattern recognition and transformation at expression level.
- Enable language-agnostic reasoning about expression trees.

**Typical kinds** (non-exhaustive):

- `"name"` — variable or symbol reference.
- `"literal"` — literal value (number, string, bool, etc.).
- `"binop"` — binary operation (e.g., `+`, `-`, `*`, `/`).
- `"unop"` — unary operation (e.g., unary `-`, `not`).
- `"call"` — function/method call expression.
- `"attribute"` — attribute access (e.g., `obj.attr`).
- `"subscript"` — indexing (e.g., `a[i]`).
- `"compare"` — comparison operations.
- `"boolop"` — boolean operations (`and`, `or`).
- `"lambda"` — lambda expressions.
- Others as needed.

**Key properties** (conceptual):

- `kind: str`
- `op: Optional[str]` — operator symbol or name (for binop/unop/compare/boolop).
- `value: Optional<any>` — literal value (for `literal` kind).
- `children: List<ExpressionIR>` — sub-expressions.
- `meta: Dict[str, any]` — optional metadata (types, annotations, etc.).

ExpressionIR will be incrementally enriched: initial versions may be shallow, with deeper expression trees added later.

### 3.9 SideEffectIR

**Concept**: Represents a side effect occurring at a node.

**Kinds** (initial categories):

- `"io"` — input/output to console, files, streams.
- `"global_mutation"` — writes to global or module-level state.
- `"env_access"` — access/mutation of environment (e.g., `os.environ`).
- `"network"` — network operations (e.g., HTTP requests).
- `"db"` — database operations.
- `"logging"` — logging to loggers or similar sinks.
- `"external_call"` — call to an external or unknown function that may have side effects.
- `"time_random"` — operations dependent on time or randomness.

**Key properties**:

- `kind: str`
- `description: str` — human-readable summary.
- `target: Optional[str]` — resource or symbol affected (filename, env var, etc.).
- `direction: Optional["read" | "write" | "invoke" | "both"]`
- `callee: Optional[str]` — fully-qualified name of called function, if applicable.

**Conservative rule**:

- Unknown or unanalyzed calls are treated as at least `"external_call"` side effects, unless explicitly whitelisted as pure.

### 3.10 ContextSummaryIR and ContextEndpointIR

**Concept**: Summarizes the “interface” and observable behavior of a scope.

**ContextSummaryIR** key properties:

- `inputs: List<ContextEndpointIR>` — what the scope consumes.
- `outputs: List<ContextEndpointIR>` — what the scope produces.
- `side_effects: List<SideEffectIR>` — aggregated side effects originating in or escaping from this scope.

**ContextEndpointIR.kinds**:

- `"parameter"` — input function parameters.
- `"return"` — values returned from the scope.
- `"yield"` — yielded values (for generators).
- `"global_read"` — reads from global or module-level values.
- `"global_write"` — writes to global or module-level values.
- `"external_resource"` — external resources (files, network endpoints, environment) accessed.

Additional properties:

- `name: Optional[str]` — name or identifier (e.g., parameter name, global variable name, resource label).
- `type: Optional[str]` — type hint or textual classification.
- `details: Optional<Dict>` — custom metadata (e.g., `"via": "builtins.input"`).

### 3.11 FunctionSignatureIR and ParameterIR

**Concept**: Captures the interface of a function/method or lambda.

**FunctionSignatureIR**:

- `parameters: List<ParameterIR>`
- `return_type: Optional[str]` — textual representation (from annotations, stubs, or inferred).

**ParameterIR**:

- `name: str`
- `type_hint: Optional[str]`
- `default: Optional[str]` — textual representation of default value, if any.
- `kind: "positional" | "var_positional" | "keyword_only" | "var_keyword"`

FunctionSignatureIR is attached to `ScopeIR` where `kind="function"` or `"lambda"`.

### 3.12 CallBindingIR and ArgumentBindingIR

**Concept**: Represents call-site to callee binding, enabling cross-scope dataflow tracking.

**CallBindingIR** properties:

- `callee_scope: Optional<ScopeID>` — scope ID of callee if it is part of the project; `None` if external.
- `callee_symbol: Optional[str]` — fully-qualified name (e.g., `"mypkg.mymodule.func"`).
- `is_external: bool` — true if the callee is outside the current project analysis.
- `arguments: List<ArgumentBindingIR>` — mapping of call arguments to callee params.
- `result_target: Optional<VarRefIR>` — variable that receives the return value (if any).

**ArgumentBindingIR** properties:

- `param_name: Optional[str>` — name of the parameter in the callee, if resolved.
- `argument_expr: Optional<ExpressionIR>` — IR of the argument expression.
- `source_vars: List<VarRefIR>` — variables contributing to this argument.

**Use cases**:

- Track how data flows:
  - From caller’s variables → callee’s parameters.
  - From callee’s returns → caller’s variables.
- Differentiate:
  - Project-internal calls (with full IR for the callee).
  - External calls (summarized via side effects and partial metadata).

---

## 4. Semantics

This section describes high-level semantics. Detailed rules and algorithms are further refined in YAML fragments under `spec/ir/semantics/*.yaml`.

### 4.1 Dataflow Semantics

**Intra-scope dataflow**:

- Each `NodeIR` has `reads` and `writes` lists (of `VarRefIR`).
- Edges in the CFG define possible execution order.
- Combined, these define a per-scope dataflow graph:
  - “Definition-use” and “use-def” chains.
  - Potential value flows between nodes.

**Inter-scope dataflow**:

- Function/method calls:
  - `CallBindingIR.arguments[*].source_vars` show the caller variables feeding each parameter.
  - The callee’s `ScopeIR` has:
    - `SymbolIR` for parameters.
    - Node-level `reads/writes` for those symbols.
  - The callee’s return value is represented as a synthetic variable or output endpoint (`ContextEndpointIR kind="return"`).
  - `CallBindingIR.result_target` links that return to a caller variable.
- Globals and external resources:
  - `ContextSummaryIR.inputs` and `outputs` list `"global_read"`, `"global_write"`, and `"external_resource"` endpoints.
  - These connect scopes at module and environment levels.

Dataflow tools may build higher-level graphs (e.g., function-level dataflow) by aggregating these relations.

### 4.2 Side-Effect Semantics

Side effects are:

- Detected and annotated at node level (`NodeIR.side_effects`).
- Summarized at scope level (`ContextSummaryIR.side_effects`).

Rules (static, conservative):

- Known effectful operations (e.g., `open`, `print`, `os.environ`, HTTP library calls, logging) are mapped to specific side-effect kinds using a **side-effect registry**.
- Unknown calls are treated as `is_external=true` and produce at least one `SideEffectIR` of kind `"external_call"`.
- Mutations of globals or nonlocals are annotated as `"global_mutation"`.

The spec does not prescribe a full alias analysis; frontends may use heuristics or conservative approximations.

### 4.3 Equivalence Semantics

**Goal**: For a given IR instance, a code generator and analyzer should support **functional equivalence** across code → IR → code round-trips.

**Equivalence notion (v0.1.0)**:

Given:

- Original code `C` in some language.
- Analyzer `A` that produces `IR = A(C)`.
- Generator `G` that produces new code `C' = G(IR)`.
- Analyzer `A` re-run on `C'` produces `IR' = A(C')`.

We define `IR` and `IR'` equivalent if, after suitable normalization:

- They expose the **same interfaces**:
  - Same set of top-level scopes that are considered “public”/exposed.
  - Same function signatures (up to allowed naming/formatting differences).
  - Same declared inputs/outputs/side effects in `ContextSummaryIR`.
- They represent **algorithmically equivalent** behavior:
  - Control flow and dataflow structures are isomorphic or highly similar under:
    - Variable renaming.
    - Equivalent constructs (e.g., `for` loop vs `while` loop with same semantics).
  - Side-effect patterns are preserved (e.g., same files/network endpoints used, same observable ordering within each scope, ignoring concurrency).
- They produce the **same observable behavior** (conceptually):
  - Same outputs for the same inputs (parameters and external resources).
  - Same side-effect contract (files, environment, network, etc.), modulo permitted nondeterminism (time, randomness) when such features are modeled.

**Allowed differences**:

- Different local variable names.
- Different formatting and syntactic sugar, as long as semantics match.
- Different implementation language (e.g., Python → another language) as long as the IR produced by analysis of the generated code is equivalent by the above criteria.

Formal equivalence checking (graph isomorphism, structural normalization) is left to analysis tools built on top of this IR.

---

## 5. Roadmap and Phasing (Overview)

Detailed phases and tasks are in `spec/todo_phases.yaml`. This section provides a high-level mapping.

### 5.1 Phase 0: Spec & Schema Foundation

- Define IR entities in YAML (`spec/ir/entities/*.yaml`).
- Write JSON Schema (`schemas/0.1.0/ir.schema.json`) for:
  - Structural validation of IR JSON instances.
- Align this `spec.md` with YAML fragments and schema.

### 5.2 Phase 1: Python Static Analyzer MVP

- Implement a Python-only static analysis frontend:
  - Parse AST, build `ProjectIR`, `ModuleIR`, `ScopeIR`, `CFG`, `NodeIR`, `EdgeIR`.
  - Populate basic `SymbolIR`, `SideEffectIR`, and `ContextSummaryIR`.
  - Support core language constructs (functions, classes, if, loops, returns, simple exceptions).
- Output IR JSON conforming to the schema.
- Integrate schema validation for tests.

### 5.3 Later Phases (Overview)

- ExpressionIR enrichment and deeper expression analysis.
- Visualization tools (e.g., IR → Mermaid or Graphviz).
- Pattern mining and complexity estimation using IR.
- Dynamic analysis integration (runtime traces).
- Multi-language frontends.
- Code generator(s) targeting selected languages.
- Code ↔ IR ↔ code equivalence checkers.

---

## 6. Future Work & Extensions

### 6.1 Types and Immutability

- Extend `TypeInfoIR` and associated fields:
  - Combine declared, inferred static, and inferred runtime types.
- Support constness checks:
  - Verify that bindings marked effectively-const are not mutated in generated code.
  - Allow frontends to emit immutability hints for types/constructs.

### 6.2 Lifetime and GC Hints

- Refine `lifetime_hint` for `SymbolIR` to support more precise scoping and memory behavior, particularly for languages with explicit lifetimes or ownership (e.g., Rust, C++).
- Integrate with dynamic analysis to infer escaping objects and long-lived data.

### 6.3 Concurrency and Asynchrony

- Extend `NodeIR` and `EdgeIR` to capture:
  - `async` functions and `await` points.
  - Basic concurrency primitives (threads, tasks, channels/futures) as side-effectful operations.

### 6.4 Multiple Backends

- Design language-specific mapping conventions for:
  - Python, JavaScript/TypeScript, Java, etc.
- Ensure all frontends feed into the same IR entities, enabling cross-language analysis and transformation.

---

## 7. Relationship to YAML Spec Fragments and JSON Schema

This section explains how this `spec.md` relates to:

- The YAML spec fragments under `spec/ir/**/*.yaml`.
- The JSON Schema files in `schemas/<version>/`.

### 7.1 YAML Spec Fragments

The IR design is decomposed into **small, cross-referenced YAML fragments**, each focusing on a specific concern or entity:

- `spec/ir/ir_overview.yaml` — high-level IR overview and goals.
- `spec/ir/entities/*.yaml` — entity-level specifications:
  - `project_ir.yaml`
  - `module_ir.yaml`
  - `scope_ir.yaml`
  - `symbol_ir.yaml`
  - `cfg_ir.yaml`
  - `node_ir.yaml`
  - `edge_ir.yaml`
  - `expression_ir.yaml`
  - `side_effect_ir.yaml`
  - `context_ir.yaml`
  - `function_signature_ir.yaml`
  - `call_binding_ir.yaml`
- `spec/ir/semantics/*.yaml` — semantic rules:
  - `equivalence.yaml`
  - `dataflow.yaml`
  - `side_effects.yaml`

Each YAML file:

- Has a common header (`kind`, `version`, `status`, `summary`, `references`, `spec_references`, `tags`).
- Provides a structured, machine-readable refinement of the corresponding section(s) in this `spec.md`.
- May include:
  - `requirements`: a list of requirements or constraints for that fragment.
  - `questions`: open questions that tools or humans might need to resolve.

**Example header pattern:**

```yaml
kind: spec_fragment
version: "0.1.0"
status: draft
summary: >
  Definition of ScopeIR, representing lexical scopes, completion states, and signatures.
references:
  - spec/master_toc.yaml
spec_references:
  - file: spec/spec.md
    section: "3.3 ScopeIR"
    anchor: "#33-scopeir"
    lines: [120, 185]
tags:
  - ir
  - scope

requirements:
  - Scopes must support zero or more CFGs.
  - Scope completion states must distinguish stub, partial, and complete.

questions:
  - Should we always emit a CFG for class bodies, or only if they contain non-trivial executable code?
```

---

### 7.2 JSON Schema

For each major IR version, a **JSON Schema** validates IR instances:

*   Location for v0.1.0:
    *   schemas/0.1.0/ir.schema.json
*   Responsibilities:
    *   Enforce structural integrity:
        *   Required fields
        *   Allowed kind values
        *   Reference integrity (IDs referencing other IDs).
    *   Serve as a contract between:
        *   Analyzers that produce IR JSON.
        *   Tools that consume IR (visualizers, generators, analysis passes).

The schema is:

*   Derived from:
    *   The entity YAML specs (spec/ir/entities/\*.yaml).
    *   This spec.md document (conceptual and semantic constraints).
*   Versioned:
    *   ProjectIR.schema\_version must match the schema version (e.g. "0.1.0").
    *   Breaking changes require a new schema version (e.g. "0.2.0").

**Schema usage guidelines**:

*   Analyzer implementations must:
    *   Generate IR JSON.
    *   Validate it against the JSON Schema in their test suite.
*   Downstream tools must:
    *   Assume only validated IR JSON.
    *   Optionally re-validate if IR is transformed or edited.

* * *

8\. Integration with Agentic Systems and LLMs
---------------------------------------------

This IR and spec are explicitly designed to be used by:

*   **Agentic AI systems** that:
    *   Read spec.md, YAML fragments, and JSON schemas.
    *   Build and maintain the codebase (analyzers, generators, tools).
*   **LLM-based coding agents** that:
    *   Generate or modify code in tightly scoped tasks.
    *   Use standardized prompts defined in YAML.

### 8.1 Prompt Collections and Scope Limitation

LLM prompts are stored in:

*   spec/prompts/llm\_prompts.yaml

Each prompt entry:

*   Has a unique id and title.
*   Includes:
    *   A task\_scope describing the intended granularity:
        *   "module\_skeleton" — module/class-level skeleton code.
        *   "single\_function\_high\_complexity" — one complex function body.
        *   "small\_function\_group\_low\_complexity" — a few simple functions.
        *   "single\_scope\_refactor" — refactor one function/method.
    *   A descriptive template with explicit constraints about:
        *   What the agent may modify.
        *   What the agent must not modify.
        *   Inputs (e.g., module source, IR fragments, design specs).
        *   Expected output format.

This design enforces **narrow, well-defined tasks** to:

*   Reduce the risk of uncontrolled edits.
*   Align agent behavior with the phased TODO plan.
*   Make it easier to test and validate incremental changes.

### 8.2 Example Prompt Roles

Roles for coding agents include (but are not limited to):

1.  **Module Skeleton Generator**
    
    *   Reads: high-level design spec (YAML/markdown) and function/class definitions.
    *   Writes: a Python module skeleton with:
        *   Imports.
        *   Empty function/class bodies (e.g., with pass).
    *   Scope: a single module file.
2.  **Complex Function Implementer**
    
    *   Reads:
        *   Existing module source.
        *   Detailed behavior/algorithm spec for one function.
        *   Relevant IR excerpts for that function (optional).
    *   Writes:
        *   Implementation for one function body only.
    *   Scope: a single function.
3.  **Small Function Group Implementer**
    
    *   Reads:
        *   Module source.
        *   Specs for 2–5 simple functions.
    *   Writes:
        *   Implementations for those specific functions.
    *   Scope: a small, bounded set of helpers.
4.  **Single-Scope Refactoring Agent**
    
    *   Reads:
        *   Module source.
        *   IR fragment (ScopeIR, CFG, NodeIR, SideEffectIR, ContextSummaryIR) for a target function.
    *   Writes:
        *   Refactored version of that function only, preserving IR-level semantics.
    *   Scope: a single scope (function/method).

Prompts explicitly mention:

*   That the agent must **not** modify unrelated code.
*   That external interface and side-effect contracts must be preserved unless explicitly allowed otherwise.

### 8.3 Agent Workflow with Spec & TODO

An agentic system can follow this general workflow:

1.  **Read master TOC and TODO**:
    
    *   spec/master\_toc.yaml
    *   spec/todo\_phases.yaml
2.  **Select a task**:
    
    *   Choose a TODO item based on phase, priority, status.
3.  **Gather relevant spec fragments**:
    
    *   Entity YAML files from spec/ir/entities/\*.yaml.
    *   Semantics YAML files from spec/ir/semantics/\*.yaml.
    *   Relevant sections from spec/spec.md (via spec\_references in YAML).
4.  **Select appropriate LLM prompt**:
    
    *   From spec/prompts/llm\_prompts.yaml, based on:
        *   Task type.
        *   task\_scope.
5.  **Execute task**:
    
    *   Call the LLM with:
        *   The prompt template.
        *   Inlined spec content.
        *   Current code and/or IR.
6.  **Validate outputs**:
    
    *   For IR:
        *   Validate against JSON Schema.
    *   For code:
        *   Run tests.
        *   Optionally re-analyze to IR and compare to expectations (e.g., check side-effects, dataflow, or equivalence constraints).
7.  **Update TODO**:
    
    *   Mark tasks as completed or update their status.

* * *

9\. Versioning and Evolution
----------------------------

### 9.1 IR Versioning

The IR version is identified by:

*   ProjectIR.schema\_version, e.g. "0.1.0".
*   Directory naming of schema files, e.g. schemas/0.1.0/.

Rules:

*   **Backward-incompatible changes** (e.g., renaming fields, changing required properties) require:
    *   Bumping the minor or major version (e.g., 0.2.0, 1.0.0).
*   **Backward-compatible extensions** (e.g., adding optional fields, new enum values that consumers can ignore) may:
    *   Increment patch version (e.g., 0.1.1) or minor, depending on your policy.

### 9.2 Spec and YAML Fragment Versioning

Each YAML fragment has its own version field:

*   Typically kept in sync with the IR version for simplicity in early phases.
*   May diverge in later stages if some fragments evolve independently.

Status fields:

*   status: "draft" — initial or unstable.
*   status: "stable" — ready for use in production tools.
*   status: "deprecated" — kept for reference, but replaced by a newer spec.

Agentic systems and tools should:

*   Prefer status="stable" where available.
*   Be prepared to adapt to version mismatches by:
    *   Reading schema\_version.
    *   Consulting mapping or migration scripts where needed.

* * *

10\. Implementation Guidelines (Overview)
-----------------------------------------

While detailed implementation tasks are managed in spec/todo\_phases.yaml, this section summarizes key guidelines.

### 10.1 Python Static Analyzer Frontend (v0.1.0 Target)

*   Use Python’s ast module to:
    *   Parse source files.
    *   Walk the AST to identify:
        *   Modules, classes, functions, lambdas (to create ScopeIR).
        *   Statements and expressions (to create NodeIR and ExpressionIR placeholders).
*   Build:
    *   ProjectIR from an entry script and discovered local modules.
    *   ModuleIR per file.
    *   ScopeIR with completion="complete" for real code, "stub" as needed.
*   Construct:
    *   Per-scope ControlFlowGraphIR, with:
        *   Per-statement NodeIR.
        *   Control-flow EdgeIR.
*   Compute:
    *   SymbolIR tables for each scope (names, kinds, mutation, capture).
    *   Basic SideEffectIR using a registry:
        *   Builtins like print, input, open.
        *   OS/environment-related functions.
    *   ContextSummaryIR from per-node data.

The analyzer must be structured so that:

*   Later we can:
    *   Enrich ExpressionIR.
    *   Add more precise side-effect rules.
    *   Integrate dynamic traces.

### 10.2 Safety and Conservatism

Given v0.1.0’s focus on **static, conservative analysis**, implementations should:

*   Over-approximate possible side effects:
    *   Treat unknown calls as external\_call unless known pure.
*   Avoid unsound assumptions about:
    *   Types.
    *   Lifetimes.
    *   Aliasing.

The IR must not claim more precision than the underlying analysis justifies; when in doubt, use:

*   None / "unknown" / conservative SideEffectIR and ContextEndpointIR entries.

* * *

11\. Summary
------------

This specification:

*   Defines a **language-agnostic IR** for representing code structure, control flow, data flow, side effects, and interfaces.
*   Provides the conceptual basis for:
    *   Entity-level YAML specs.
    *   JSON schemas for IR validation.
    *   Agentic workflows for analysis and code generation.
*   Emphasizes:
    *   Hierarchical scopes and per-statement CFG nodes.
    *   Cross-scope dataflow via CallBindingIR.
    *   Side-effect modeling and context summaries.
    *   Round-trippable, functionally equivalent code ↔ IR ↔ code transformations.


_End of spec v0.1.0 draft core. Specific entity details and field-level constraints are further refined in YAML spec fragments and JSON Schema._

