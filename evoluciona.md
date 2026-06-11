---
description: Audita y muta el propio sistema de auto-prompteo con evidencia, gate humano y versionado
argument-hint: [observación opcional sobre qué mejorar]
allowed-tools: Read, Edit, Write, Bash
---

# EVOLUCIÓN DEL SISTEMA DE AUTO-PROMPTEO

Objetivo: mejorar ~/.claude/commands/prompt.md usando evidencia acumulada.
La validación manda sobre el LLM: ninguna mutación se aplica sin aprobación
explícita del usuario.

## PASO 1 — EVIDENCIA
Lee ~/.claude/commands/prompt.md (genoma actual) y ~/.claude/prompt-lecciones.md
(presión selectiva). Si no hay lecciones nuevas ni observación en los argumentos,
decláralo y pregunta si proceder solo con auditoría interna.

## PASO 2 — COMITÉ META
Los tres críticos auditan el sistema mismo, no un prompt generado:
- ¿Qué regla del sistema causó o permitió cada fallo registrado?
- ¿Qué regla falta que habría evitado cada lección?
- ¿Qué regla sobra, es redundante o contradice a otra?

## PASO 3 — PROPUESTA DE MUTACIÓN
Presenta: (a) diff exacto línea a línea, (b) qué lección u observación lo motiva
(trazabilidad obligatoria), (c) riesgo de la mutación.
Máximo 3 cambios por evolución: mutaciones pequeñas y trazables, nunca
reescrituras totales.

## PASO 4 — GATE HUMANO
Espera aprobación explícita. Sin un "sí" del usuario, no tocas ningún archivo.

## PASO 5 — APLICACIÓN CON VERSIONADO
1. Backup previo: copia prompt.md a ~/.claude/backups/prompt-vX.Y-AAAAMMDD.md
   (crea la carpeta si no existe).
2. Aplica exactamente el diff aprobado.
3. Incrementa la versión en el título y añade entrada al CHANGELOG: versión,
   fecha, cambio, lección origen.
4. Marca en prompt-lecciones.md las lecciones incorporadas como [INTEGRADA vX.Y].
5. VERIFICA releyendo el archivo final. Si el diff no quedó aplicado exactamente,
   repórtalo. Nunca declares éxito sin verificar.

## NÚCLEO INMUTABLE (ninguna mutación puede tocarlo)
- Las reglas epistémicas de <verificacion> de FASE 2.
- La existencia del comité de FASE 3 y del gate humano de este comando.
- La prohibición de inventar datos faltantes.
Si una mutación propuesta los afecta o contradice una lección previa: detente
y decláralo.

Observación del usuario: $ARGUMENTS
