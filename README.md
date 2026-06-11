# Sistema de Auto-Prompteo Evolutivo para Claude Code

Dos comandos que convierten a Claude en su propio ingeniero de prompts — y que
**aprenden de sus fallos** con versionado y aprobación humana.

> Inspirado en la tendencia de *meta-prompting* (DSPy, TextGrad, prompt
> optimizers), pero con una apuesta distinta: **humano en el bucle, cero
> código y trazabilidad total**. Sin frameworks, sin datasets, sin métricas
> sintéticas — markdown puro que aprende de fallos reales, y un núcleo
> inmutable que el sistema no puede mutarse sin firma humana.

## ¿Qué hace?

- **/prompt [tarea]** — Convierte una tarea en bruto en el mejor prompt posible:
  la analiza, genera una primera versión y la somete a un **comité de críticos**
  (Arquitecto, Verificador Epistémico y Adversario) que la refina en bucle hasta
  que pasa. Entrega el prompt final + supuestos + riesgo residual.
  Añade `EJECUTA` al final para que además lo ejecute en el momento.

- **/evoluciona [observación]** — El sistema se audita **a sí mismo** usando las
  lecciones acumuladas de fallos reales, propone mutaciones pequeñas y trazables
  (máximo 3, con diff exacto), y **no toca nada sin un "sí" humano**. Cada
  versión queda respaldada y registrada en un changelog.

- **prompt-lecciones.md** — La memoria del sistema: cada fallo reportado se
  convierte en una regla que el comité comprueba en todos los prompts futuros.

## Principios de diseño

1. **El LLM propone; la validación manda.** Nada se aplica sin gate humano.
2. **Nunca inventar datos faltantes** — lo ausente se declara, no se rellena.
3. **Trazabilidad total**: cada mutación cita la lección que la motiva.
4. **Mutaciones pequeñas**: evolución gradual y reversible, nunca reescrituras.
5. **Núcleo inmutable**: las reglas epistémicas no pueden mutarse a sí mismas.

## Instalación

Copia los comandos a tu carpeta de Claude Code:

```powershell
Copy-Item prompt.md, evoluciona.md "$HOME\.claude\commands\"
```

(En Mac/Linux: `cp prompt.md evoluciona.md ~/.claude/commands/`)

## Uso

```
/prompt resume las noticias de IA de hoy para alguien no técnico
/prompt analiza este CSV de ventas y saca las 3 conclusiones clave EJECUTA
/evoluciona los prompts generados son demasiado largos
```

Ciclo de evolución: usa `/prompt` → si un prompt falla, dilo (queda como
lección) → `/evoluciona` propone la mejora → tú apruebas → versión nueva.

## Archivos

| Archivo | Qué es |
|---|---|
| `prompt.md` | El generador (genoma actual del sistema) |
| `evoluciona.md` | El evolucionador (mutación con gate humano) |
| `prompt-lecciones.ejemplo.md` | Plantilla de la memoria de lecciones |

---

Creado por Luis Durán — sistema diseñado para máxima precisión y mínima
alucinación, sobre Claude Code.
