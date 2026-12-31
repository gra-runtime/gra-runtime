# `gra-runtime`

> *Concepto creativo de ciencia ficción técnica.*

*Runtime capaz de ejecutarse de forma nativa sobre una red neuronal humana en lugar de una GPU.*

El núcleo se separa del hardware mediante una capa de abstracción (`Substrate HAL`), lo que permitió migrar desde GPU (`cuda-legacy`, `rocm-legacy`) al soporte biológico activo (`bio-cortex-v1`). Esta versión corre en local sin emulación intermedia, sin interfaz de red (`air-gapped`) y actualiza sus pesos en caliente mientras opera.

## Arquitectura (`Substrate HAL`)

La lógica de ejecución no depende de instrucciones tensoriales, memoria indexada y un reloj síncrono. Se reemplaza ese contrato por cuatro requisitos mínimos:

1. **Propagación asíncrona:** paso de señales en paralelo entre nodos conectados sin reloj global.
2. **Gating dinámico:** priorización de señales por contexto sin recomputar el grafo completo.
3. **Almacenamiento co-localizado:** lectura y modificación de pesos en el mismo tejido donde se procesa.
4. **Ciclo de consolidación:** compactación periódica de estado y descarte de trazas irrelevantes en reposo.

En `bio-cortex-v1`, estas operaciones se ejecutan mediante potenciales de acción electroquímicos, filtrado talámico y ajuste sináptico continuo en lugar de lotes matriciales.

## Comparativa de *backends*

| Parámetro | `cuda-legacy` (deprecado) | `bio-cortex-v1` (activo) |
| --- | --- | --- |
| **Topología** | Núcleos tensoriales síncronos | ~86 mil millones de neuronas |
| **Interconexión** | PCIe / NVLink | ~100 billones de sinapsis variables |
| **Planificación** | Reloj fijo por lotes (*batching*) | Asíncrona, guiada por eventos |
| **Consumo / térmica** | 350 W – 700 W TDP (ventilación activa) | ~20 W continuos (metabolismo aeróbico) |
| **Memoria de trabajo** | VRAM / HBM3 con ventana fija | Búfer prefrontal volátil (`working_l1`) |
| **Memoria persistente** | Pesos estáticos + índice vectorial | Episódica (hipocampo) y procedural (cerebelo) |
| **Atención** | *Self-attention* por producto punto | Filtrado talámico / acetilcolina |
| **Determinismo** | Sí (con semilla y *kernels* deterministas) | No (sensible al estado del huésped) |
| **Actualización de pesos** | *Backpropagation* offline por épocas | Plasticidad continua + ciclo REM/NREM |
| **Aislamiento** | Dependiente de red / APIs remotas | `air-gapped` local, instancia única |

## Pipeline de ejecución

```mermaid
flowchart TD
    IO["Estímulos (Sensory I/O)"] --> HAL["Substrate HAL"]
    HAL --> GATE["salience_gate (Tálamo / RAS)"]
    GATE -->|"Baja prioridad"| DROP["Descarte / búfer transitorio"]
    GATE -->|"Prioridad alta"| EXEC["Núcleo ejecutivo (corteza prefrontal)"]
    EXEC <--> WM["working_l1 (memoria de trabajo)"]
    EXEC <--> LTM["episodic_graph (hipocampo / corteza)"]
    EXEC <--> PROC["procedural_bins (cerebelo / ganglios)"]
    MOD["Neuromoduladores (dopamina / cortisol / acetilcolina)"] -.->|"Umbral y ganancia"| EXEC
    EXEC --> OUT["Salida motora / lenguaje / decisión"]
    OUT -->|"Feedback"| LTM
    SLEEP["sleep_consolidate.d (REM / NREM)"] -.->|"Poda y compactación"| LTM
```

Cada decisión modifica el estado interno dentro del mismo ciclo: el umbral de `salience_gate` y la fuerza de las asociaciones se ajustan sin reiniciar el proceso.

## Estructura del repositorio

<details>
<summary>Ver árbol de archivos</summary>

```text
gra-runtime/
├── hal/
│   ├── substrate_abi.bio      # Contrato entre el núcleo y el soporte físico
│   ├── bio_cortex_v1.drv      # Backend nativo para red neuronal humana (activo)
│   └── cuda_legacy.deprecated # Backend GPU heredado (solo referencia)
├── core/
│   ├── executive.bio          # Bucle principal de control y decisión
│   ├── salience_gate.bio      # Filtrado de atención y prioridad
│   └── intuition_engine.bio   # Ruta rápida heurística de baja latencia
├── memory/
│   ├── working_l1.buf         # Búfer de contexto inmediato (alta volatilidad)
│   ├── episodic_graph.db      # Memoria asociativa de eventos y contexto
│   └── procedural_bins/       # Rutinas compiladas de respuesta automática
├── daemons/
│   ├── homeostasis.d          # Control metabólico, fatiga y límite térmico
│   └── sleep_consolidate.d    # Compactación de memoria y poda sináptica
├── protocols/
│   └── bio_containment.yaml   # Aislamiento, invariantes e integridad
└── gra.config.yaml            # Configuración del backend activo
```

</details>

## Operación y telemetría (`gra-ctl`)

El *runtime* corre como un proceso residente único sobre el huésped, sin contenedores, hipervisores ni orquestación remota.

```bash
# Estado general, moduladores y consumo energético
gra-ctl status

# Verificar compatibilidad ABI con el backend biológico
gra-ctl hal verify --backend=bio-cortex-v1 --strict

# Modo de baja distracción (solo interrupciones críticas)
gra-ctl mode set focus --noise-gate=strict --interrupts=critical-only

# Latencia y presión sobre memoria de trabajo
gra-ctl trace --subsystem=working_l1 --window=15m

# Programar ciclo de compactación y poda sináptica
gra-ctl daemon schedule consolidate --cycle=full-night
```

Salida nominal:

```text
[INSTANCE]      gra-runtime v1.0.0-cortex
[METADATA]      maintainer=null | ref=null | license=null
[SUBSTRATE_ABI] contract=v2.4 | active_backend=bio-cortex-v1
[LEGACY_TARGET] cuda-legacy (unloaded | 0 active contexts)
[POWER_BUDGET]  ~20.2 W nominal
[NETWORK]       air-gapped (external endpoints: 0)
[MEMORY_TIER]   L1=nominal | episodic=online | procedural=synced
[MODULATORS]    cortisol=low | acetylcholine=high | fatigue=0.16
[WATCHDOG]      identity_invariants=PASS | loop_guard=armed
[STATUS]        ACTIVE
```

## Configuración (`gra.config.yaml`)

```yaml
runtime:
  id: gra-runtime
  version: 1.0.0-cortex
  channel: stable
  maintainer: null
  ref: null
  license: null

hal:
  active_backend: bio-cortex-v1
  fallback_backends: []
  emulation_layer: disabled
  bus_protocol: electrochemical_synaptic
  power_envelope_watts: 20

execution:
  scheduler: event_driven_salience
  deterministic: false
  context_switch_penalty: high
  intuition_fast_path: true
  online_plasticity: enabled

memory:
  working_cache: working_l1
  long_term_store: hippocampal_cortical
  compaction_daemon: sleep_consolidate.d
  exact_snapshots: unsupported

safety:
  air_gapped: true
  thermal_throttle: fatigue_aware
  dopamine_loop_guard: true
  identity_invariants: strict
  max_uptime_hours_before_warn: 16
```

## Interfaz de eventos

<details>
<summary>Ver ejemplo de despacho en Python</summary>

Ejemplo mínimo del despacho de un estímulo dentro del bucle ejecutivo:

```python
from gra_runtime import Runtime, Stimulus, Context, Memory, Safety

@Runtime.on_stimulus(gate="salience", backend="bio-cortex-v1")
def dispatch(event: Stimulus, ctx: Context) -> None:
    if Safety.over_envelope(ctx.fatigue, ctx.cortisol):
        ctx.throttle(mode="cooldown")
        ctx.defer(event, queue="low_priority")
        return

    # Recuperación asociativa desde memoria episódica
    priors = Memory.recall_associative(event, episodic=True)

    # Estimación heurística rápida + verificación ejecutiva
    hypothesis = ctx.intuition.estimate(event, priors)
    decision = ctx.executive.verify(hypothesis, invariants=ctx.invariants)

    # Emisión y ajuste sináptico en línea
    ctx.emit(decision)
    Memory.apply_plasticity(event, decision, signal=ctx.feedback())
```

</details>

## Seguridad e invariantes

1. **Sin interfaz de red (`air-gapped`):** no expone puertos de red ni sockets remotos; los únicos canales de entrada admitidos son los estímulos sensoriales del huésped (`Sensory I/O`).
2. **Guardia de bucles (`dopamine_loop_guard`):** detecta ciclos repetitivos de recompensa corta y aplica *backoff* temporal para evitar pérdida de foco.
3. **Invariantes de identidad (`identity_invariants: strict`):** bloquea alteraciones bruscas sobre memoria biográfica crítica y restricciones éticas consolidadas.
4. **Límite de *uptime* metabólico:** pasadas 16 horas continuas sin descanso, el *scheduler* reduce la ganancia analítica y prioriza `sleep_consolidate.d`.

## Diagnósticos y limitaciones

| Código | Severidad | Causa probable | Acción recomendada |
| --- | --- | --- | --- |
| `ERR_SLEEP_DEFICIT` | Alta | Más de 24 h sin completar `sleep_consolidate.d`. | Suspender tareas críticas y ejecutar ciclo de descanso completo. |
| `ERR_CONTEXT_THRASH` | Media | Exceso de interrupciones sobre `working_l1.buf`. | Ejecutar `gra-ctl mode set focus` y procesar entradas en serie. |
| `ERR_PARTIAL_RECALL` | Baja | Puntero débil en `episodic_graph.db`. | Reintroducir pistas de contexto asociadas. |
| `WARN_CONFIRMATION_BIAS` | Media | Peso excesivo en `priors` frente a evidencia nueva. | Omitir `intuition_engine` y forzar revisión analítica. |
| `WARN_SENSORY_OVERFLOW` | Alta | Saturación de `salience_gate` por ruido concurrente. | Activar `cooldown` y reducir canales de entrada. |
| `WARN_TOLERANCE_DECAY` | Baja | Interacciones prolongadas con interlocutores necios o reiterativos. | Respuesta directa sin suavizar; ver Hoja de ruta. |

Limitaciones inherentes a `bio-cortex-v1`:

- **Sin *snapshots* ni `rollback`:** no es posible revertir el estado sináptico a un punto exacto anterior.
- **No serializable:** la instancia depende de sus conexiones físicas; no se exporta a pesos estáticos ni escala horizontalmente.
- **Sensible al estado:** la misma entrada bajo distintos niveles de energía, estrés o atención puede producir resultados distintos.

## Historial de versiones

<details>
<summary>Ver historial de versiones</summary>

### `v1.0.0-cortex`
- Soporte estable de `Substrate HAL v2.4` sobre red neuronal humana sin emulación.
- Retiro de `cuda-legacy` como *backend* activo.
- Activación de `sleep_consolidate.d`, `salience_gate` y `dopamine_loop_guard`.

### `v0.9.0-synapse-bridge`
- Pruebas bidireccionales entre representaciones vectoriales y memoria asociativa nativa.
- Primeras ejecuciones sostenidas con *scheduler* asíncrono.

### `v0.5.0-neuromorphic`
- Migración del núcleo a computación orientada a eventos y redes pulsantes (*spiking*).
- Eliminación de dependencias obligatorias de red.

### `v0.1.0-silicon`
- Implementación inicial sobre `cuda-legacy`, ejecución síncrona determinista y ventana de contexto fija.

</details>

## Hoja de ruta

| Estado | Objetivo | Subsistema |
| --- | --- | --- |
| Completado | Desacoplar el núcleo mediante `Substrate HAL v2.4` | `hal/` |
| Completado | Establecer `bio-cortex-v1` como único *backend* activo | `hal/` |
| Completado | Activar aislamiento `air-gapped` e invariantes de identidad | `protocols/` |
| Completado | Reducir el costo energético de `ERR_CONTEXT_THRASH` en multitarea | `core/` |
| Completado | Mejorar la recuperación sin pistas en `episodic_graph.db` | `memory/` |
| Completado | Calibrar el umbral entre `intuition_engine` y verificación analítica | `core/` |
| Completado | Definir interoperabilidad segura entre instancias independientes | `protocols/` |
| En progreso | Mitigar la pérdida de paciencia ante interlocutores necios o reiterativos | `core/` |

## Mantenimiento y licencia

```yaml
maintainer: null
ref: null
license: null
```
