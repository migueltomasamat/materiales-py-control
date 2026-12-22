# Guía práctica de control de flujo, funciones y excepciones en Python 3.13

## Patrones idiomáticos de control en Python

- **Iteración limpia:** usa `enumerate()` y `zip()` en lugar de gestionar índices manuales `range(len(x))`.
- **Cláusulas de guarda:** devuelve o lanza excepción pronto para evitar pirámides de `if` anidados.
- **Excepciones específicas:** captura `ValueError` o `ZeroDivisionError`, nunca un `except:` desnudo que oculte errores graves.

```python
def dividir_seguro(a: float, b: float) -> float:
    try:
        return a / b
    except ZeroDivisionError as exc:
        raise ValueError("El divisor no puede ser cero") from exc
```

[&larr; Volver a Manuales prácticos](index.md)
