---
hide:
  - navigation
---

# UD4 · Funciones built-in, definidas por el usuario, lambda y recursividad

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA4](../../guia/resultados-aprendizaje/ra4.md)** (*Aplica funciones de Python de distintos tipos mejorando la eficiencia del programa.*, **20 %** del módulo) cubriendo `CE4a`–`CE4e`.

---

## 1. Modularización, funciones built-in y funciones de usuario

Las **funciones** encapsulan lógica reutilizable, reducen la duplicación (*DRY*) y permiten probar cada pieza de forma independiente. Python ofrece un rico conjunto de **funciones integradas (*built-in*)** (`len`, `sum`, `min`, `max`, `sorted`, `enumerate`, `zip`, `any`, `all`, `map`, `filter`) junto a funciones definidas con `def`, parámetros por defecto, argumentos variables (`*args`, `**kwargs`) y anotaciones de tipo.

<iframe class="anatomy-embed" src="../../assets/ud04/anatomia-funciones-python.html" loading="lazy"></iframe>

## 2. Funciones `lambda` y funciones recursivas

Las **funciones `lambda`** crean funciones anónimas de una sola expresión muy prácticas como criterio de ordenación (`sorted(datos, key=lambda d: d["precio"])`). Por su parte, las **funciones recursivas** resuelven problemas autosemejantes (árboles, listas anidadas, combinatoria) definiendo siempre un **caso base** alcanzable, un **paso recursivo** y, cuando hay subproblemas repetidos, memoización con `functools.lru_cache`.

<iframe class="anatomy-embed" src="../../assets/ud04/recursion-pila-memoizacion.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD4](../../ejercicios/ud04.md)
  - [Ejercicio 1 · Catálogo modular con funciones built-in, propias y `lambda`](../../ejercicios/ud04.md#ex1-builtin-usuario-lambda) (`CE4a`, `CE4b`, `CE4c`, `CE4d`)
  - [Ejercicio 2 · Diseño de funciones recursivas a partir de funciones propias](../../ejercicios/ud04.md#ex2-funciones-recursivas-memo) (`CE4c`, `CE4e`)
- **Manual complementario:** [Guía práctica de control de flujo, funciones y excepciones en Python 3.13](../../recursos/manuales/flujo-funciones-excepciones.md)
- **Vídeo recomendado:** [UD4 · Funciones built-in, definidas por el usuario, lambda y recursividad](../../recursos/videos.md#ud04-video)
