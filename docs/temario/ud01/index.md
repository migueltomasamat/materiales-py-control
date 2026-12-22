---
hide:
  - navigation
---

# UD1 · Estructuras de control de flujo: secuencial, selección y repetición

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA1](../../guia/resultados-aprendizaje/ra1.md)** (*Identifica las estructuras de control en Python relacionándolas con aplicaciones reales.*, **20 %** del módulo) cubriendo `CE1a`–`CE1g`.

---

## 1. Las tres estructuras fundamentales de control de flujo

Según el teorema de Böhm-Jacopini, cualquier algoritmo puede expresarse combinando únicamente tres estructuras de control:

1. **Secuencial:** ejecución lineal de instrucciones en orden.
2. **Selección (condicional):** bifurcación del flujo en función de una condición booleana (`if`, `elif`, `else`, `match`).
3. **Repetición (iterativa):** ejecución reiterada de un bloque mientras se cumpla una condición o queden elementos (`for`, `while`).

<iframe class="anatomy-embed" src="../../assets/ud01/tres-estructuras-control.html" loading="lazy"></iframe>

## 2. Diagramas de flujo, condiciones y sangrado

Representar las estructuras mediante **diagramas de flujo** permite verificar antes de codificar que las **condiciones** cubren todos los casos sin ambigüedades, que los bucles progresan hacia su terminación y que el **sangrado** de 4 espacios delimita fielmente cada bloque.

<iframe class="anatomy-embed" src="../../assets/ud01/diagrama-flujo-control.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD1](../../ejercicios/ud01.md)
  - [Ejercicio 1 · Diagrama de flujo e implementación de secuencia, selección y repetición](../../ejercicios/ud01.md#ex1-flujo-tres-estructuras) (`CE1a`, `CE1b`, `CE1c`, `CE1d`, `CE1e`, `CE1f`, `CE1g`)
- **Manual complementario:** [Guía práctica de control de flujo, funciones y excepciones en Python 3.13](../../recursos/manuales/flujo-funciones-excepciones.md)
- **Vídeo recomendado:** [UD1 · Estructuras de control de flujo: secuencial, selección y repetición](../../recursos/videos.md#ud01-video)
