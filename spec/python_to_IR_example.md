Here’s a small, self-contained example showing:

*   A simple Python file
*   The corresponding IR JSON that should validate against your schema

I’ll keep the IR minimal but structurally correct and annotated, so you can see how everything hangs together.

* * *

1\. Example Python code (example.py)
------------------------------------

    # example.py
    
    x = 1
    
    def add(a, b):
        c = a + b
        return c
    
    y = add(x, 2)
    print(y)

Very simple:

*   Module-level variable x
*   Function add(a, b) with local c
*   Module-level call y = add(x, 2)
*   Side-effectful call print(y)

* * *

2\. Corresponding IR JSON (ProjectIR)
-------------------------------------

Assumptions:

*   Only this one file in the project.
*   Schema version is "0.1.0".
*   Some IDs are arbitrary but consistent (you can choose your own pattern).

    {
      "schema_version": "0.1.0",
      "id": "project:example",
      "modules": [
        {
          "id": "mod:example",
          "name": "example",
          "file": "example.py",
          "scopes": [
            {
              "id": "scope:example",
              "kind": "module",
              "name": "example",
              "parent": null,
              "symbols": [
                {
                  "name": "x",
                  "kind": "variable",
                  "declared_in": "scope:example",
                  "is_mutated": true,
                  "is_captured": false,
                  "is_reassigned": false,
                  "is_effectively_const": false,
                  "type_info": null,
                  "lifetime_hint": "global"
                },
                {
                  "name": "add",
                  "kind": "function",
                  "declared_in": "scope:example",
                  "is_mutated": false,
                  "is_captured": false,
                  "is_reassigned": false,
                  "is_effectively_const": true,
                  "type_info": null,
                  "lifetime_hint": "global"
                },
                {
                  "name": "y",
                  "kind": "variable",
                  "declared_in": "scope:example",
                  "is_mutated": true,
                  "is_captured": false,
                  "is_reassigned": false,
                  "is_effectively_const": false,
                  "type_info": null,
                  "lifetime_hint": "global"
                }
              ],
              "graphs": [
                {
                  "id": "cfg:scope:example",
                  "scope": "scope:example",
                  "nodes": [
                    {
                      "id": "node:example:1",
                      "kind": "statement",
                      "ast_span": {
                        "file": "example.py",
                        "start_line": 3,
                        "start_col": 0,
                        "end_line": 3,
                        "end_col": 5
                      },
                      "code": "x = 1",
                      "expr": null,
                      "reads": [],
                      "writes": [
                        {
                          "name": "x",
                          "scope": "scope:example",
                          "is_global": true,
                          "is_nonlocal": false
                        }
                      ],
                      "side_effects": [],
                      "call": null,
                      "tags": []
                    },
                    {
                      "id": "node:example:2",
                      "kind": "call",
                      "ast_span": {
                        "file": "example.py",
                        "start_line": 8,
                        "start_col": 0,
                        "end_line": 8,
                        "end_col": 14
                      },
                      "code": "y = add(x, 2)",
                      "expr": null,
                      "reads": [
                        {
                          "name": "x",
                          "scope": "scope:example",
                          "is_global": true,
                          "is_nonlocal": false
                        }
                      ],
                      "writes": [
                        {
                          "name": "y",
                          "scope": "scope:example",
                          "is_global": true,
                          "is_nonlocal": false
                        }
                      ],
                      "side_effects": [],
                      "call": {
                        "callee_scope": "scope:example:add",
                        "callee_symbol": "example.add",
                        "is_external": false,
                        "arguments": [
                          {
                            "param_name": "a",
                            "argument_expr": null,
                            "source_vars": [
                              {
                                "name": "x",
                                "scope": "scope:example",
                                "is_global": true,
                                "is_nonlocal": false
                              }
                            ]
                          },
                          {
                            "param_name": "b",
                            "argument_expr": null,
                            "source_vars": []
                          }
                        ],
                        "result_target": {
                          "name": "y",
                          "scope": "scope:example",
                          "is_global": true,
                          "is_nonlocal": false
                        }
                      },
                      "tags": ["call"]
                    },
                    {
                      "id": "node:example:3",
                      "kind": "call",
                      "ast_span": {
                        "file": "example.py",
                        "start_line": 9,
                        "start_col": 0,
                        "end_line": 9,
                        "end_col": 9
                      },
                      "code": "print(y)",
                      "expr": null,
                      "reads": [
                        {
                          "name": "y",
                          "scope": "scope:example",
                          "is_global": true,
                          "is_nonlocal": false
                        }
                      ],
                      "writes": [],
                      "side_effects": [
                        {
                          "kind": "io",
                          "description": "Write to stdout via print()",
                          "target": "stdout",
                          "direction": "write",
                          "callee": "builtins.print"
                        }
                      ],
                      "call": {
                        "callee_scope": null,
                        "callee_symbol": "builtins.print",
                        "is_external": true,
                        "arguments": [
                          {
                            "param_name": null,
                            "argument_expr": null,
                            "source_vars": [
                              {
                                "name": "y",
                                "scope": "scope:example",
                                "is_global": true,
                                "is_nonlocal": false
                              }
                            ]
                          }
                        ],
                        "result_target": null
                      },
                      "tags": ["call", "io"]
                    }
                  ],
                  "edges": [
                    {
                      "id": "edge:example:1",
                      "from_node": "node:example:1",
                      "to_node": "node:example:2",
                      "kind": "normal"
                    },
                    {
                      "id": "edge:example:2",
                      "from_node": "node:example:2",
                      "to_node": "node:example:3",
                      "kind": "normal"
                    }
                  ]
                }
              ],
              "context": {
                "inputs": [],
                "outputs": [],
                "side_effects": [
                  {
                    "kind": "io",
                    "description": "Write to stdout via print()",
                    "target": "stdout",
                    "direction": "write",
                    "callee": "builtins.print"
                  }
                ]
              },
              "signature": null,
              "completion": "complete",
              "tags": ["module"]
            },
            {
              "id": "scope:example:add",
              "kind": "function",
              "name": "add",
              "parent": "scope:example",
              "symbols": [
                {
                  "name": "a",
                  "kind": "parameter",
                  "declared_in": "scope:example:add",
                  "is_mutated": false,
                  "is_captured": false,
                  "is_reassigned": false,
                  "is_effectively_const": true,
                  "type_info": null,
                  "lifetime_hint": "local"
                },
                {
                  "name": "b",
                  "kind": "parameter",
                  "declared_in": "scope:example:add",
                  "is_mutated": false,
                  "is_captured": false,
                  "is_reassigned": false,
                  "is_effectively_const": true,
                  "type_info": null,
                  "lifetime_hint": "local"
                },
                {
                  "name": "c",
                  "kind": "variable",
                  "declared_in": "scope:example:add",
                  "is_mutated": true,
                  "is_captured": false,
                  "is_reassigned": false,
                  "is_effectively_const": false,
                  "type_info": null,
                  "lifetime_hint": "local"
                }
              ],
              "graphs": [
                {
                  "id": "cfg:scope:example:add",
                  "scope": "scope:example:add",
                  "nodes": [
                    {
                      "id": "node:example:add:1",
                      "kind": "statement",
                      "ast_span": {
                        "file": "example.py",
                        "start_line": 5,
                        "start_col": 4,
                        "end_line": 5,
                        "end_col": 15
                      },
                      "code": "c = a + b",
                      "expr": null,
                      "reads": [
                        {
                          "name": "a",
                          "scope": "scope:example:add",
                          "is_global": false,
                          "is_nonlocal": false
                        },
                        {
                          "name": "b",
                          "scope": "scope:example:add",
                          "is_global": false,
                          "is_nonlocal": false
                        }
                      ],
                      "writes": [
                        {
                          "name": "c",
                          "scope": "scope:example:add",
                          "is_global": false,
                          "is_nonlocal": false
                        }
                      ],
                      "side_effects": [],
                      "call": null,
                      "tags": []
                    },
                    {
                      "id": "node:example:add:2",
                      "kind": "statement",
                      "ast_span": {
                        "file": "example.py",
                        "start_line": 6,
                        "start_col": 4,
                        "end_line": 6,
                        "end_col": 14
                      },
                      "code": "return c",
                      "expr": null,
                      "reads": [
                        {
                          "name": "c",
                          "scope": "scope:example:add",
                          "is_global": false,
                          "is_nonlocal": false
                        }
                      ],
                      "writes": [],
                      "side_effects": [],
                      "call": null,
                      "tags": []
                    }
                  ],
                  "edges": [
                    {
                      "id": "edge:example:add:1",
                      "from_node": "node:example:add:1",
                      "to_node": "node:example:add:2",
                      "kind": "normal"
                    }
                  ]
                }
              ],
              "context": {
                "inputs": [
                  {
                    "kind": "parameter",
                    "name": "a",
                    "type": null,
                    "details": {}
                  },
                  {
                    "kind": "parameter",
                    "name": "b",
                    "type": null,
                    "details": {}
                  }
                ],
                "outputs": [
                  {
                    "kind": "return",
                    "name": null,
                    "type": null,
                    "details": {}
                  }
                ],
                "side_effects": []
              },
              "signature": {
                "parameters": [
                  {
                    "name": "a",
                    "type_hint": null,
                    "default": null,
                    "kind": "positional"
                  },
                  {
                    "name": "b",
                    "type_hint": null,
                    "default": null,
                    "kind": "positional"
                  }
                ],
                "return_type": null
              },
              "completion": "complete",
              "tags": ["function"]
            }
          ],
          "meta": {}
        }
      ],
      "meta": {
        "created_by": "example_static_analyzer",
        "created_at": "2026-01-04T12:00:00Z"
      }
    }

* * *

This example:

*   Shows a full ProjectIR JSON document.
*   Demonstrates:
    *   Module scope vs function scope.
    *   Symbols and their scopes.
    *   CFGs with nodes/edges.
    *   Reads/writes for dataflow.
    *   CallBindingIR for:
        *   Internal call to add.
        *   External print with an io side effect.
    *   ContextSummaryIR for module and function.

You can:

*   Use this as a test vector for your JSON Schema.
*   Use it as a target when you start writing your Python analyzer: given example.py, you want to get “something like this” (IDs and exact spans can differ).