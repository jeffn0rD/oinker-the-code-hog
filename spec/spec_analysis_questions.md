1\. **Critical Missing Technical Details**
------------------------------------------

### 1.1 Expression IR Structure

*   **Concrete schema for ExpressionIR**: The spec mentions it's "incrementally enriched" but I need:
    *   The exact JSON structure for each expression kind
    *   How nested expressions are represented (inline vs references)
    *   How to handle language-specific expressions that don't map cleanly
    *   Example: How does Python's x if cond else y map? What about list comprehensions?

### 1.2 VarRefIR Definition

*   **VarRefIR is referenced but never defined**:
    *   What fields does it have?
    *   How does it reference SymbolIR?
    *   Does it include position info (which node, which expression)?
    *   How are attribute accesses represented (obj.attr.subattr)?

### 1.3 SpanIR Definition

*   **Source location tracking**:
    *   Fields: file, line\_start, line\_end, col\_start, col\_end?
    *   How to handle generated/synthetic nodes with no source?
    *   UTF-8 byte offsets vs character positions?

### 1.4 TypeInfoIR Structure

*   Even for "no full type system" in v0.1.0, I need:
    *   Minimum viable structure for type hints
    *   How to represent Optional\[str\], List\[int\], etc.
    *   How to handle Any or unknown types

2\. **Ambiguities in Semantics**
--------------------------------

### 2.1 CFG Construction Rules

*   **Exception handling**:
    
    *   Do all statements have implicit exception edges?
    *   How are try/except/finally blocks represented?
    *   What about implicit exceptions (e.g., ZeroDivisionError)?
*   **Loop representation**:
    
    *   Is for x in items: one node or multiple (iterator setup, condition, body, increment)?
    *   How are break/continue represented in the CFG?
    *   What about else clauses on loops?
*   **Short-circuit evaluation**:
    
    *   Does a and b create branch nodes?
    *   How are boolean operators in conditions handled?

### 2.2 Scope Nesting Edge Cases

*   **Nested functions and closures**:
    
    *   How are captured variables tracked across multiple nesting levels?
    *   Example: def outer(): x=1; def middle(): def inner(): return x
*   **Class bodies**:
    
    *   Are class-level assignments (e.g., class C: x = 1) in a CFG?
    *   How are decorators represented?
    *   What about metaclasses?
*   **Comprehensions**:
    
    *   Do list/dict/set comprehensions get their own ScopeIR?
    *   How is the implicit loop variable scoped?

### 2.3 Call Binding Resolution

*   **Method resolution**:
    
    *   How to handle obj.method() when obj's type is unknown?
    *   What about dynamic dispatch (polymorphism)?
    *   How are super() calls represented?
*   **Partial information**:
    
    *   If we can't resolve a call target, what goes in CallBindingIR.callee\_scope?
    *   How do we represent calls through function pointers/variables?

3\. **Side Effect Registry Details**
------------------------------------

### 3.1 Registry Format

*   **Structure needed**:
    *   Is it a JSON/YAML file mapping qualified\_name -> SideEffectIR?
    *   Example entries for common functions?
    *   How to handle methods (e.g., file.write() vs sys.stdout.write())?

### 3.2 Composition Rules

*   **Transitive side effects**:
    *   If foo() calls bar() which does IO, does foo inherit that side effect?
    *   How deep do we propagate?
    *   What about conditional side effects?

### 3.3 Purity Whitelist

*   **Which functions are known pure**?
    *   All of math module?
    *   String methods?
    *   How to handle user-declared pure functions?

4\. **Practical Implementation Questions**
------------------------------------------

### 4.1 ID Generation Strategy

*   **Uniqueness guarantees**:
    *   Format for IDs (e.g., "scope:module.path:ClassName.method\_name")?
    *   How to handle:
        *   Anonymous lambdas (multiple in same scope)?
        *   Nested functions with same name?
        *   Overloaded methods (if we ever support Java/C++)?
    *   Are IDs stable across re-analysis?

### 4.2 Incremental Analysis

*   **Not in spec but critical for real use**:
    *   Can we re-analyze a single module without rebuilding the whole ProjectIR?
    *   How to handle cross-module dependencies?
    *   What if an imported module changes?

### 4.3 Error Handling

*   **Partial/malformed code**:
    *   What if source has syntax errors?
    *   How to represent incomplete analysis (e.g., unresolved imports)?
    *   Should we emit warnings/errors in the IR itself?

### 4.4 Performance Considerations

*   **Scale targets**:
    *   Expected project size (lines of code, number of modules)?
    *   Memory budget for in-memory IR?
    *   Should we support streaming/chunked processing?

5\. **Testing & Validation Strategy**
-------------------------------------

### 5.1 Test Corpus

*   **Need examples of**:
    *   Minimal valid IR JSON for each entity type
    *   Complex real-world Python code samples with expected IR output
    *   Edge cases (empty functions, recursive calls, etc.)

### 5.2 Equivalence Checking

*   **Concrete algorithm**:
    *   How to normalize IR for comparison?
    *   Which differences are acceptable (variable names, node IDs)?
    *   How to test "functional equivalence" without executing code?

### 5.3 Round-trip Testing

*   **Validation approach**:
    *   Parse Python → IR → Generate Python → Parse again → Compare IRs
    *   What's the acceptance criteria? (exact match? structural similarity?)

6\. **Tooling & Infrastructure**
--------------------------------

### 6.1 Development Environment

*   **Dependencies**:
    *   Python version (3.8+? 3.10+?)?
    *   Required libraries (beyond ast)?
    *   JSON Schema validator library?

### 6.2 Build System

*   **Project structure**:
    *   Monorepo or separate packages?
    *   How to organize: analyzer, schema, generators, tests?
    *   Package/module naming conventions?

### 6.3 CLI Interface

*   **Analyzer invocation**:
    
        # What should this look like?
        python -m ir_analyzer analyze src/ --output ir.json
        python -m ir_analyzer validate ir.json
        python -m ir_analyzer visualize ir.json --format mermaid
    

7\. **Specific Python AST Mapping Questions**
---------------------------------------------

### 7.1 Statement Mapping

*   **How do these map to NodeIR**:
    *   assert statements?
    *   with statements (context managers)?
    *   async with / async for?
    *   match statements (Python 3.10+)?
    *   global / nonlocal declarations?

### 7.2 Expression Mapping

*   **Complex expressions**:
    *   Walrus operator (:=)?
    *   F-strings with expressions?
    *   Generator expressions?
    *   await expressions?

### 7.3 Decorator Handling

*   **Representation**:
    *   Are decorators side effects?
    *   Do they modify the function's signature in IR?
    *   How to handle decorator factories?

8\. **Questions About the YAML/Schema Files**
---------------------------------------------

Since you mention they exist, I'd need to review:

### 8.1 Schema Validation

*   **Are there any conflicts** between:
    *   spec.md descriptions
    *   YAML fragment requirements
    *   JSON Schema constraints

### 8.2 Completeness Check

*   **Are all referenced entities fully specified**:
    *   VarRefIR (missing from spec.md)
    *   SpanIR (mentioned but not detailed)
    *   TypeInfoIR (mentioned as optional but structure unclear)

### 8.3 Example Instances

*   **Do the YAML files include**:
    *   Complete example IR JSON instances?
    *   Test cases with expected validation results?

9\. **Priority Questions for MVP (Phase 1)**
--------------------------------------------

If I had to start building **today**, my top 5 questions are:

1.  **What is the exact JSON structure for a minimal valid ProjectIR with one function?**
    
    *   Show me the complete JSON for def add(a, b): return a + b
2.  **How are reads/writes tracked for compound expressions?**
    
    *   In x = y + z, is that one write to x and two reads (y, z)?
    *   What about obj.attr = value?
3.  **What's the side effect registry format and initial contents?**
    
    *   Need at least: print, open, input, os.environ, sys.exit
4.  **How do I generate unique, stable IDs?**
    
    *   Concrete algorithm/format
5.  **What's the acceptance test for Phase 1 completion?**
    
    *   Specific Python file(s) that must analyze correctly?
    *   Validation criteria?

* * *

What I'd Do Next
----------------

If you can provide:

1.  **The actual YAML and JSON Schema files** (or point me to them)
2.  **One complete example** of Python code → IR JSON
3.  **Answers to the top 5 priority questions above**

Then I could start implementing the Python analyzer with confidence. The spec is excellent as a conceptual foundation, but implementation needs these concrete details to avoid making incompatible assumptions.