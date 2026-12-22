---
hide:
  - navigation
---

# UD2 · Sentencias condicionales simples, anidadas y expresiones compactas

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA2](../../guia/resultados-aprendizaje/ra2.md)** (*Reconoce las sentencias condicionales en Python aplicándolas a la resolución de problemas que impliquen toma de decisiones.*, **20 %** del módulo) cubriendo `CE2a`–`CE2j`.

---

## 1. Sentencias condicionales `if / elif / else` y control de variables

Una **sentencia condicional** evalúa una expresión booleana para ejecutar un bloque u otro. Consta de palabra clave (`if`, `elif`, `else`), condición, dos puntos (`:`) y cuerpo sangrado con 4 espacios. Las ramas `elif` son mutuamente excluyentes y se evalúan de arriba hacia abajo; asegurar que toda rama asigna las variables implicadas evita errores en tiempo de ejecución.

<iframe class="anatomy-embed" src="../../assets/ud02/condicionales-anidacion-compactas.html" loading="lazy"></iframe>

## 2. Anidaciones y estructuras compactas (ternaria y `match/case`)

Los **condicionales anidados** modelan decisiones jerárquicas (por ejemplo, comprobar autenticación antes de evaluar permisos por rol). Para asignaciones simples resulta útil la **expresión condicional compacta (ternaria)** `valor_si if cond else valor_no`, y para múltiples patrones o códigos discretos destaca **`match/case`** (Python 3.10+), más expresivo y seguro que cadenas largas de `elif`.

<iframe class="anatomy-embed" src="../../assets/ud02/patrones-decision-python.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD2](../../ejercicios/ud02.md)
  - [Ejercicio 1 · Motor de tarifas con condicionales simples y anidados](../../ejercicios/ud02.md#ex1-condicionales-anidados-tarifas) (`CE2a`, `CE2b`, `CE2c`, `CE2d`, `CE2e`, `CE2f`, `CE2g`, `CE2i`, `CE2j`)
  - [Ejercicio 2 · Refactorización con expresión ternaria y `match/case`](../../ejercicios/ud02.md#ex2-estructuras-compactas-match) (`CE2e`, `CE2f`, `CE2h`, `CE2i`)
- **Manual complementario:** [Guía práctica de control de flujo, funciones y excepciones en Python 3.13](../../recursos/manuales/flujo-funciones-excepciones.md)
- **Vídeo recomendado:** [UD2 · Sentencias condicionales simples, anidadas y expresiones compactas](../../recursos/videos.md#ud02-video)
