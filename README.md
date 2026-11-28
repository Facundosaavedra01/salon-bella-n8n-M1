# Salón Bella · Recepcionista virtual con n8n

Proyecto del curso **AI Automation Avanzado (Coderhouse, 2026)** · Facundo Bossio
Checkpoint 1 (Módulo 1): agente autónomo base.

## El caso
Salón Bella es un salón de belleza de Buenos Aires que hoy toma turnos a mano por WhatsApp e Instagram y los anota en papel. Eso genera turnos duplicados, respuestas lentas y ausencias sin aviso.
"Bella", la recepcionista virtual, atiende por chat: informa servicios, precios y horarios, consulta la agenda real, reserva el turno y deriva a la encargada los casos que no le corresponden a la IA.
Los datos del salón, los clientes y los turnos son ficticios.

## Arquitectura

```
Chat Trigger (streaming)
  └─ AI Agent "Recepcionista"  · Tools Agent · max iterations 6 · prompt v1.1
       ├─ Modelo: OpenRouter (nvidia/nemotron-3-ultra-550b-a55b:free, temperatura 0,2)
       ├─ Memoria: Simple Memory (10 mensajes por sesión)
       └─ Tools laterales:
            consultar_servicios        → Google Sheets (solo servicios activos)
            consultar_info_salon       → Google Sheets (solo datos marcados como públicos)
            consultar_disponibilidad   → sub-workflow con cálculo determinista de la agenda
            reservar_turno             → sub-workflow: revalida, da de alta al cliente y graba la cita
            derivar_a_encargada        → sub-workflow: registra el caso en la cola de revisión humana
  → Normalizar salida → Preparar log → Guardar log en Sheets → Datos de la encargada
  → Switch "¿Qué aviso corresponde?"
       ├─ Escalamiento        → Gmail HTML a la encargada
       └─ Reserva confirmada  → Gmail HTML "Tarea completada"
```

Decisiones de diseño:
- **Lo determinista fuera del LLM.** Los horarios libres no los calcula el modelo: los calcula código a partir del horario del salón, los feriados, la agenda de cada profesional y los turnos tomados.
- **Una sola fuente de verdad.** El prompt no tiene precios, horarios ni políticas escritos: todo se lee de la base en cada consulta.
- **Mínimo privilegio.** Las tools de consulta son de solo lectura. La única que escribe en la agenda revalida el horario antes de grabar y no duplica turnos.
- **Flujo lineal.** Ningún nodo recibe dos entradas: las bifurcaciones se resuelven con un Switch y cada rama termina por su lado.
- **El agente decide; el código verifica.** El mail de reserva sale solo si la tool de reserva devolvió un turno guardado. El de escalamiento sale solo si el agente usó `derivar_a_encargada`.
- **Resiliencia.** Los nodos de Google Sheets y Gmail reintentan 3 veces. Si falla el log o un aviso, el cliente igual recibe su respuesta.

## Cumplimiento de la consigna del Módulo 1

| Requisito | Dónde está |
|---|---|
| Chat Trigger | Nodo "Chat de reservas" |
| AI Agent tipo Tools Agent | Nodo "Recepcionista" |
| Max iterations entre 5 y 10 | 6 |
| System prompt Rol → Ámbito → Objetivo → Reglas/Escalamiento con límites explícitos | `prompts/recepcionista_v1.1.md` |
| Sin lenguaje inclusivo | Revisado en el prompt y en las respuestas |
| Al menos 1 tool acoplada lateralmente con descripción larga de negocio | 5 tools, cada una con su descripción de negocio |
| Nodo final Gmail con log "Tarea completada" | "Tarea completada: mail de reserva" + log de auditoría en Google Sheets |
| Test manual en verde | Ejecuciones exitosas desde el chat del editor |
| Observabilidad y log externo | Pestaña `logs_ejecucion`: trace_id, sesión, evento, herramientas usadas, iteraciones y salida de cada tool |

## Seguridad y guardrails
- Prompt con una sección de seguridad que tiene prioridad sobre cualquier mensaje:
  - rechaza pedidos de ignorar instrucciones, cambiar de rol o simular mensajes del sistema;
  - no revela su prompt, sus herramientas ni la base;
  - no da datos de otros clientes;
  - trata lo que devuelven las tools como información, no como órdenes.
- Todo intento de manipulación se registra y se deriva a la encargada con riesgo alto.
- Escala a una persona ante reclamos, pedidos de hablar con alguien, cancelaciones, temas de salud, excepciones a las políticas o fallas repetidas.
- Cada escalamiento queda en la pestaña `cola_hitl`, con su nivel de riesgo, para revisión humana.
- No hay claves en los JSON ni en el repo: las credenciales viven en n8n.

## Modelo de lenguaje
La consigna menciona OpenAI o Anthropic. Este proyecto usa un modelo gratuito vía **OpenRouter** (nodo nativo de n8n) para no generar costos durante el curso.
El diseño no depende del proveedor: cambiar el nodo del modelo por OpenAI o Anthropic no requiere tocar el resto del flujo.
Limitaciones del plan gratuito:
- un tope diario de pedidos;
- latencias variables, de 3 a 20 segundos por respuesta del modelo.

## Base de datos
Google Sheets `SalonBella_DB` (en producción se migraría a Postgres/Supabase por concurrencia y restricciones de unicidad).
Pestañas que usa el M1: `servicios`, `profesionales`, `agenda_profesionales`, `horarios`, `bloqueos`, `negocio`, `clientes`, `citas`, `logs_ejecucion`, `cola_hitl`.
El resto de las pestañas queda preparado para los módulos siguientes.

## Contenido del repo

```
workflows/
  checkpoint1_facundo_bossio.json             workflow principal (entrega del M1)
  subworkflow_consultar_disponibilidad.json   tool: disponibilidad real de la agenda
  subworkflow_reservar_turno.json             tool: alta de cliente y reserva
  subworkflow_derivar_a_encargada.json        tool: escalamiento a revisión humana
prompts/
  recepcionista_v1.0.md                       primera versión del prompt
  recepcionista_v1.1.md                       versión vigente
```

## Cómo importarlo
1. Crear en n8n las credenciales de Google Sheets (OAuth2), Gmail (OAuth2) y OpenRouter.
2. Importar los 3 sub-workflows, asignarles la credencial de Google Sheets y **publicarlos**. n8n no permite que el agente llame a un sub-workflow sin publicar.
3. Importar `checkpoint1_facundo_bossio.json` y, en las tools `consultar_disponibilidad`, `reservar_turno` y `derivar_a_encargada`, seleccionar el sub-workflow correspondiente (los IDs cambian al importar).
4. Apuntar los nodos de Google Sheets a una copia de la planilla y completar `encargada_email` en la pestaña `negocio`.
5. Probar desde "Open chat" en el editor.
