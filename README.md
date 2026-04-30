## Festival

A linha no modelo `Concerto`:

```python
ordering = ["dia__data", "hora"]
```

define a ordenação padrão dos concertos. São ordenados primeiro pela **data do dia** (crescente)
e depois pela **hora** (crescente) dentro de cada dia.

- Se retirar esta linha: os concertos aparecem sem ordem definida (ordem de inserção na BD).
- Se alterar para `["-dia__data", "hora"]`: os dias aparecem em ordem decrescente.