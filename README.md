# SON-IA - Reto Movistar

Prototipo para el Desafío 3 del AI Telecom Challenge: orquestación controlada
de tres agentes para Facturación, Cobranzas/Conciliación e Inteligencia de
Negocio.

## Inicio rápido

1. Lee [la guía de inicio](docs/00-inicio-rapido.md).
2. Revisa [la propuesta de arquitectura](docs/propuesta-arquitectura-sonia.md).
3. Selecciona una tarea del [backlog MVP](docs/backlog-mvp.md).

## Principios

- Una sola entrada pública y un monolito modular para el MVP.
- Dos contenedores: todos los fronts en `front` y todos los backends en `back`.
- Aprobación humana antes de acciones financieras.
- Reglas deterministas para cálculos y conciliaciones.
- IA con salidas estructuradas, evidencia y trazabilidad.
- Solo datos ficticios o anonimizados.

## Estado

El Supervisor es la única superficie de carga: publica una vez las seis fuentes
del dataset y ejecuta análisis autónomos (`runs`) que recorren Facturación,
Cobranzas y BI en orden fijo. Cada fase pasa por un Judge que decide de forma
determinista (o con modelo cuando la evidencia lo requiere): aprueba, reintenta
una vez o deriva a revisión manual. Los hallazgos se cuantifican en soles y se
muestran al analista; cuando un hallazgo no tiene magnitud, el Judge lo reporta
sin detener el análisis. El analista cierra cada run con una validación humana
final (aceptar o rechazar) sobre el paquete de evidencia.

Cada llamada al modelo de un run se sella en un objeto de auditoría con cadena
de hash verificable en OCI Object Storage (opcional; se habilita con las
variables `SONIA_OCI_*`). Facturación expone una cola de trabajo priorizada para
el analista, Cobranzas un workbench operativo y BI incorpora los KPIs de
Cobranzas.

La emisión de facturas, la aplicación de pagos y las integraciones corporativas
siguen siendo simuladas hasta contar con autorización y contratos técnicos
reales; el Judge bloquea las reglas que solicitan efectos externos reales. El
MVP visual original sigue disponible como escenario de demostración.

## Arquitectura del repositorio

```text
front/
├── agents/{billing,collections,bi}/   # integración mínima y tarjeta
├── assets/
└── Dockerfile
back/
├── src/sonia/                # API, Supervisor, orquestador de runs, Judge, persistencia
├── tests/
├── Dockerfile
└── pyproject.toml
Agente_Facturacion/           # billing_agent (especialista de Facturación)
Agente Cobranzas/             # collections_agent (especialista de Cobranzas)
Agente BI/                    # bi_agent (especialista de BI)
business/                     # reglas de proceso y casos de aceptación (YAML, CSV)
data/synthetic/               # datos ficticios
evals/                        # criterios y casos de evaluación
docs/                         # guías, decisiones de arquitectura y runbooks
openspec/                     # especificaciones del flujo de trabajo
prompts/                      # prompts de los agentes
```

El Ingress publica solo `front`; Nginx enruta `/api/*` y `/health` al Service
`back`. La decisión y el contrato para K3S están en
[ADR-002](docs/arquitectura/decisiones/ADR-002-client-server-two-pods.md).

## Ejecutar localmente en dos contenedores

```bash
docker compose up --build --wait
```

Abrir `http://localhost:8080`. Para detener el entorno:

```bash
docker compose down --volumes
```

El Supervisor en `http://localhost:8080/` es la única superficie de carga
manual. `POST /api/supervisor/dataset` valida las seis fuentes contra
Facturación, Cobranzas y BI antes de publicarlas de forma atómica. Si un agente
rechaza el paquete, ninguno cambia. El estado vive en RAM y se rehidrata desde
almacenamiento durable al arrancar (`SONIA_STORAGE_ROOT`); sin almacenamiento
configurado, un reinicio del pod pierde el dataset. Con las respuestas a las
reglas del dataset se crea y ejecuta un análisis autónomo, que el Supervisor
muestra con sus Judge gates, hallazgos cuantificados y validación final.

El Agente de Cobranzas se abre desde su tarjeta o directamente en
`http://localhost:8080/agents/collections/index.html`. Su API vive bajo
`/api/collections/*`. Las pestañas de especialistas son de solo lectura respecto
a la fuente y muestran exclusivamente lo publicado por Supervisor.

BI y Cobranzas usan OpenCode Go con `deepseek-v4-flash` cuando `OPENCODE_KEY`
está disponible. Ambos agentes ejecutan los cálculos en Python y solo entregan
evidencia compacta al modelo. La clave nunca se envía al frontend ni se incluye
en la imagen.

## Ejecutar solo el backend

### Entorno de desarrollo Python 3.12

La versión de referencia es Python 3.12, igual que en CI. Desde la raíz del
repositorio se puede crear un único entorno para el backend compartido y los
tres agentes:

```bash
uv venv --python 3.12 .venv-py312
uv pip install --python .venv-py312/bin/python \
  --editable './Agente BI/BACK[dev]' \
  --editable './Agente Cobranzas/BACK[dev]' \
  --editable './Agente_Facturacion/BACK[dev]' \
  --editable './back[dev]'
source .venv-py312/bin/activate
python --version
```

El resultado esperado es `Python 3.12.x`. El entorno `.venv` anterior no es la
referencia de validación porque fue creado con Python 3.14.

### Iniciar la API

```bash
source .venv-py312/bin/activate
python -m sonia
```

Los contratos operativos están disponibles en `GET /health`, `GET /ready`,
`GET /api/agents`, `GET /api/collections/status` y `GET /api/bi/status`.
Producción publica las dos imágenes compartidas desde `front/Dockerfile` y
`back/Dockerfile`; el `Dockerfile` raíz se conserva solo para compatibilidad
local. El despliegue a K3S (`.github/workflows/deploy-k3s.yml`) publica imágenes
inmutables en GHCR y despliega a `reto-movistar.ikigais.app`, reenviando la
configuración de OCI para el rastro de auditoría.
