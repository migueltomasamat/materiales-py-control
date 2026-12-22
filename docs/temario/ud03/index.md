---
hide:
  - navigation
---

# UD3 · Sentencias iterativas (`for`, `while`) y anidamiento de estructuras

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA3](../../guia/resultados-aprendizaje/ra3.md)** (*Utiliza sentencias iterativas analizando las necesidades del código para resolver un problema.*, **20 %** del módulo) cubriendo `CE3a`–`CE3f`.

---

## 1. Diferencia entre condicionales e iterativas: `for` y `while`

Mientras una **sentencia condicional** evalúa su condición una única vez, una **sentencia iterativa** repite su cuerpo cero, una o muchas veces:

- **`for`:** recorre cualquier objeto iterable (`list`, `tuple`, `str`, `dict`, `range`, ficheros) usando herramientas idiomáticas como `enumerate()` y `zip()`.
- **`while`:** repite mientras la condición booleana siga siendo cierta; exige modificar el estado interno (o establecer un límite de intentos) para garantizar la terminación.

<iframe class="anatomy-embed" src="../../assets/ud03/for-vs-while-python.html" loading="lazy"></iframe>

## 2. Control de saltos (`break`, `continue`, `else`) y estructuras anidadas

Combinar bucles con condicionales o **anidar bucles** permite procesar tablas 2D, matrices, menús interactivos y validaciones de entrada. Las palabras clave `break` (interrupción temprana), `continue` (salto a la siguiente iteración) y `for...else` (bloque ejecutado únicamente si no hubo `break`) aportan claridad y eficiencia.

<iframe class="anatomy-embed" src="../../assets/ud03/control-iteracion-traza.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD3](../../ejercicios/ud03.md)
  - [Ejercicio 1 · Validación con `while` y análisis de datos con `for`](../../ejercicios/ud03.md#ex1-bucles-for-while-validacion) (`CE3a`, `CE3b`, `CE3c`, `CE3d`, `CE3e`)
  - [Ejercicio 2 · Anidamiento de bucles y condicionales sobre una matriz de calificaciones](../../ejercicios/ud03.md#ex2-estructuras-anidadas-matriz) (`CE3c`, `CE3d`, `CE3e`, `CE3f`)
- **Manual complementario:** [Guía práctica de control de flujo, funciones y excepciones en Python 3.13](../../recursos/manuales/flujo-funciones-excepciones.md)
- **Vídeo recomendado:** [UD3 · Sentencias iterativas (`for`, `while`) y anidamiento de estructuras](../../recursos/videos.md#ud03-video)
