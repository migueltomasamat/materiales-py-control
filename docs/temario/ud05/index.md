---
hide:
  - navigation
---

# UD5 · Gestión de excepciones, depuración y arquitectura de código robusto

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA5](../../guia/resultados-aprendizaje/ra5.md)** (*Crea arquitectura de código de forma eficiente y escribe código robusto.*, **20 %** del módulo) cubriendo `CE5a`–`CE5f`.

---

## 1. Errores de sintaxis frente a excepciones en tiempo de ejecución

Un **error de sintaxis** impide que Python interprete el programa antes siquiera de iniciarlo; una **excepción** (`ValueError`, `ZeroDivisionError`, `KeyError`, `FileNotFoundError`) surge durante la ejecución ante una situación anómala y puede **capturarse y tratarse** limpiamente mediante `try / except / else / finally`.

<iframe class="anatomy-embed" src="../../assets/ud05/jerarquia-try-except-python.html" loading="lazy"></iframe>

## 2. Depuración de excepciones y código robusto

Escribir **código robusto** implica:

- Capturar **excepciones específicas** (evitando `except:` genéricos silenciosos).
- Liberar recursos siempre con gestores de contexto (`with`) o `finally`.
- Definir **excepciones de dominio personalizadas**, encadenar causas con `raise ... from exc`, registrar trazas con `logging.exception()` y verificar los caminos de error mediante pruebas (`pytest.raises`).

<iframe class="anatomy-embed" src="../../assets/ud05/patrones-codigo-robusto.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD5](../../ejercicios/ud05.md)
  - [Ejercicio 1 · Captura selectiva, excepciones personalizadas y flujo `try/except/else/finally`](../../ejercicios/ud05.md#ex1-captura-tratamiento-excepciones) (`CE5a`, `CE5b`, `CE5c`, `CE5d`, `CE5f`)
  - [Ejercicio 2 · Depuración de tracebacks y endurecimiento de un cargador de datos](../../ejercicios/ud05.md#ex2-depuracion-excepciones-robustez) (`CE5c`, `CE5d`, `CE5e`, `CE5f`)
- **Manual complementario:** [Guía práctica de control de flujo, funciones y excepciones en Python 3.13](../../recursos/manuales/flujo-funciones-excepciones.md)
- **Vídeo recomendado:** [UD5 · Gestión de excepciones, depuración y arquitectura de código robusto](../../recursos/videos.md#ud05-video)
