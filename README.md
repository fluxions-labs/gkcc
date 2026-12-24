# gkcc

An experimental graph-based compiler for tensor computations, written in Python.

The goal is to take a small tensor program, optimize it as a graph, and generate C++ for it, with every stage simple enough to read and inspect.

**Status:** Experimental. You can build a graph and print it. gkcc does not optimize or compile anything yet.

## Quickstart

You need Python 3.9 or newer.

```sh
git clone https://github.com/fluxions-labs/gkcc
cd gkcc
python3 -m venv .venv
.venv/bin/pip install -e . pytest
.venv/bin/python examples/linear.py
```

## Example

This builds `relu(X @ W + b)`:

```python
from gkcc.frontend.graph import Graph

graph = Graph()
X = graph.input("X")
W = graph.input("W")
b = graph.input("b")

graph.set_output(graph.relu(graph.add(graph.matmul(X, W), b)))
print(graph)
```

Printing it shows gkcc's intermediate representation, in the order the operations must run:

```text
%0 = input("X")
%1 = input("W")
%3 = matmul(%0, %1)
%2 = input("b")
%4 = add(%3, %2)
%5 = relu(%4)
return %5
```

## Pipeline

```mermaid
flowchart LR
    A[Graph builder] --> B[Textual IR]
    B -.-> C[Shape inference]
    C -.-> D[Operator fusion]
    D -.-> E[Lowering to loops]
    E -.-> F[Loop scheduling]
    F -.-> G[C++ code]
    G -.-> H[Compile and run]
```

Solid arrows work today. Dotted arrows are planned.

| Stage | Where | Status |
| --- | --- | --- |
| Graph builder: `input`, `matmul`, `add`, `relu` | `gkcc/frontend` | Works |
| Dependency ordering, cycle and ownership checks | `gkcc/frontend` | Works |
| Textual IR | `gkcc/frontend` | Works |
| Shape inference, fusion, lowering | `gkcc/passes` | Planned |
| Tiling, reordering, vectorization | `gkcc/schedule` | Planned |
| C++ generation and execution | `gkcc/codegen`, `gkcc/runtime` | Planned |

The planned modules exist as empty files that mark where the code will go.

## Tests

```sh
.venv/bin/python -m pytest
```

## Limitations

- Inputs have names but no shapes or data types, so mismatched shapes are not caught.
- There are four operations, and each graph has one output.

## Contributing

See the [contributing guide](https://github.com/fluxions-labs/.github/blob/main/CONTRIBUTING.md).

## License

[MIT](LICENSE)

gkcc is a [Fluxions Labs](https://github.com/fluxions-labs) project.
