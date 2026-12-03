# Proyecto Rodar: explicación general y técnica

> Documento elaborado a partir de la estructura, el código fuente y la documentación disponible en `ProyectoRodar/`.
>
> Fecha de revisión: diciembre de 2026.

## 1. Resumen ejecutivo

Rodar es una plataforma de micromovilidad compartida para administrar scooters y bicicletas. El proyecto está organizado como un ecosistema de servicios independientes que colaboran mediante HTTP.

En esta carpeta se encuentran tres componentes principales:

1. **`ApiFlota`**: API CRUD que administra vehículos, estados, ubicaciones y localidades de Bogotá. Guarda la información en MongoDB.
2. **`ApiFlotaMID`**: capa de lógica de negocio de Flota. Consulta vehículos y zonas para producir recomendaciones y alertas.
3. **`ApiGateway`**: puerta de entrada del clúster. Centraliza rutas públicas, seguridad, límites, secretos internos y reenvío de peticiones.

El consumidor llama al gateway y no necesita conocer la ubicación interna de cada servicio. El gateway valida la solicitud y la dirige al servicio correspondiente.

## 2. Contexto del proyecto

El proyecto pertenece al clúster **Rodar**, desarrollado para una materia de backend web. La solución completa se divide conceptualmente en varios grupos:

| Grupo | Responsabilidad | Tecnología o datos principales |
| --- | --- | --- |
| Flota | Vehículos, recomendaciones y alertas | Python, FastAPI, MongoDB |
| Viajes y zonas | Viajes y zonas geográficas | PostgreSQL/PostGIS, según el diseño del clúster |
| Cuentas | Usuarios, billeteras y liquidaciones | Servicio backend independiente |
| Gateway | Entrada común y seguridad | KrakenD + servicio de tokens, con alternativa Azure API Management |

La idea de negocio es que una aplicación pueda consultar vehículos cercanos, iniciar y finalizar viajes, controlar zonas permitidas o prohibidas y administrar cobros. En este repositorio está implementado principalmente el dominio de **Flota** y su integración con los demás grupos.

## 3. Arquitectura general

```mermaid
flowchart LR
    Cliente[Aplicación cliente] --> Gateway[API Gateway]
    Gateway --> Crud[ApiFlota\nCRUD de vehículos]
    Gateway --> Mid[ApiFlotaMID\nrecomendaciones y alertas]
    Gateway --> Viajes[Viajes y zonas\nservicio externo al repo]
    Gateway --> Cuentas[Cuentas\nservicio externo al repo]
    Crud --> Mongo[(MongoDB)]
    Crud --> Meteo[Open-Meteo]
    Crud --> OSM[Nominatim / OpenStreetMap]
    Mid --> Crud
    Mid --> Gateway
    Gateway --> Token[Servicio de tokens\nimplementación KrakenD]
```

### 3.1. Responsabilidad de cada capa

- **Cliente**: solicita recursos del sistema.
- **Gateway**: valida autenticación y alcances, limita tráfico, reescribe rutas y agrega secretos internos.
- **CRUD de Flota**: fuente de verdad de los vehículos; realiza validación, persistencia y operaciones atómicas.
- **MID de Flota**: coordina servicios y aplica reglas de negocio; no mantiene base de datos propia.
- **Servicios de terceros**: proporcionan clima y geocodificación inversa.
- **MongoDB**: almacena vehículos y geometrías de localidades.

### 3.2. Principio de servicios independientes

Cada API puede desplegarse por separado. El MID no copia el código ni la base de datos del CRUD: lo consume mediante HTTP. Del mismo modo, para consultar Viajes y zonas utiliza el gateway.

Esto permite desplegar y escalar cada servicio de forma independiente, cambiar implementaciones internas sin modificar el contrato HTTP y limitar los permisos de cada cliente.

## 4. Tecnologías utilizadas

### Backend

- Python 3.12.
- FastAPI y Uvicorn.
- Pydantic 2 y `pydantic-settings`.
- `httpx` para llamadas HTTP asíncronas.
- PyMongo con cliente asíncrono.
- pytest, `pytest-asyncio` y `httpx.MockTransport`.

### Datos y geolocalización

- MongoDB 7 en desarrollo.
- Posible Azure Cosmos DB con API compatible con MongoDB en producción.
- Índices `2dsphere` para búsquedas por distancia y puntos dentro de polígonos.
- GeoJSON de las 20 localidades oficiales de Bogotá.

### Infraestructura

- Docker y Docker Compose.
- uv para dependencias y archivos `uv.lock`.
- KrakenD Community como gateway alternativo implementado en este repositorio.
- JWT firmado con RS256 para el diseño de autenticación del gateway.
- Azure Container Apps, Azure Container Registry, Cosmos DB y Bicep para el despliegue planeado.
- Workflows de GitHub y autenticación OIDC con Azure.

## 5. Estructura de carpetas

```text
ProyectoRodar/
├── ApiFlota/
│   ├── app/                 # Código de la API CRUD
│   ├── docs/                # OpenAPI, integración y despliegue
│   ├── tests/               # Pruebas del CRUD
│   ├── infra/               # Plantillas Bicep
│   ├── Dockerfile
│   ├── docker-compose.yml
│   ├── pyproject.toml
│   └── README.md
├── ApiFlotaMID/
│   ├── app/                 # Dominio, puertos, adaptadores y API
│   ├── simuladores/         # Servicios falsos para desarrollo y pruebas
│   ├── tests/               # Pruebas unitarias, HTTP y end-to-end
│   ├── docs/
│   ├── infra/
│   ├── Dockerfile
│   ├── docker-compose.yml
│   ├── pyproject.toml
│   └── README.md
├── ApiGateway/
│   ├── gateway/             # KrakenD y configuración de rutas
│   ├── tokens/              # Servicio OAuth2/JWT propio
│   ├── simuladores/         # Servicios simulados
│   ├── pruebas/             # Pruebas de integración
│   ├── docs/
│   ├── infra/
│   ├── docker-compose.yml
│   └── Makefile
└── PROYECTO_RODAR_EXPLICACION.md
```

## 6. ApiFlota: CRUD de vehículos

### 6.1. Propósito

`ApiFlota` administra el inventario de scooters y bicicletas. Sus responsabilidades son:

- crear, consultar, actualizar y eliminar vehículos;
- controlar el estado operativo de cada vehículo;
- guardar su ubicación como un punto GeoJSON;
- validar que las ubicaciones estén dentro de Bogotá;
- encontrar vehículos cercanos;
- consultar clima y dirección;
- exponer localidades y conteos por localidad.

La aplicación se construye en `app/main.py`. Al arrancar se conecta a MongoDB, prepara índices, sincroniza localidades, completa localidades faltantes en vehículos existentes y carga datos semilla si la colección está vacía.

### 6.2. Modelo de un vehículo

| Campo | Descripción |
| --- | --- |
| `id` | Identificador único; se genera si no se envía al crear. |
| `tipo` | `scooter` o `bicicleta`. |
| `bateriaPct` | Porcentaje de batería entre 0 y 100. |
| `estado` | `disponible`, `en_viaje` o `mantenimiento`. |
| `ubicacion` | Punto GeoJSON con coordenadas `[longitud, latitud]`. |
| `localidad` | Localidad calculada por el servicio. |
| `actualizadoEn` | Fecha y hora de la última actualización. |
| `distanciaMetros` | Aparece en búsquedas por cercanía. |

Ejemplo:

```json
{
  "id": "veh-001",
  "tipo": "scooter",
  "bateriaPct": 82,
  "estado": "disponible",
  "ubicacion": {
    "type": "Point",
    "coordinates": [-74.0721, 4.711]
  },
  "localidad": {
    "codigo": "17",
    "nombre": "La Candelaria"
  },
  "actualizadoEn": "2026-12-03T12:00:00Z"
}
```

Los parámetros HTTP se escriben como `lat` y `lng`, pero GeoJSON usa el orden `[lng, lat]`.

### 6.3. Persistencia en MongoDB

Se usan dos colecciones principales:

- `vehiculos`: documentos del inventario.
- `localidades`: geometrías y datos de las 20 localidades.

Durante el arranque se crean índices para apoyar las consultas importantes:

- `2dsphere` sobre `ubicacion` para vehículos cercanos;
- `2dsphere` sobre `geometria` para localizar puntos dentro de una localidad;
- índice sobre `estado`;
- índice sobre `localidad.slug`.

La colección de localidades se sincroniza desde `app/data/localidades_bogota.geojson`. El proceso es idempotente y puede ejecutarse varias veces sin duplicar registros.

### 6.4. Restricción geográfica

El servicio está cerrado a las 20 localidades oficiales de Bogotá. Antes de crear o mover un vehículo se busca su punto dentro de las geometrías almacenadas.

- Si está dentro de una localidad, se guarda la referencia calculada.
- Si está fuera, responde `400` con código `fuera_de_bogota`.
- El cliente no decide la localidad; la API la calcula.

La ruta de verificación de localidades puede consultar puntos externos y responder `dentroDeBogota: false`, sin modificar vehículos.

### 6.5. Endpoints

Estas son las rutas internas del CRUD. Al consumirlas mediante el gateway normalmente llevan el prefijo `/flota`.

| Método | Ruta | Función | Alcance |
| --- | --- | --- | --- |
| `GET` | `/vehiculos` | Lista, filtra, busca por cercanía y pagina. | `vehiculos:leer` |
| `GET` | `/vehiculos/{id}` | Detalle de un vehículo. | `vehiculos:leer` |
| `POST` | `/vehiculos` | Crea un vehículo. | `vehiculos:escribir` |
| `PUT` | `/vehiculos/{id}` | Reemplaza un vehículo. | `vehiculos:escribir` |
| `PATCH` | `/vehiculos/{id}/estado` | Cambia estado y opcionalmente ubicación/batería. | `vehiculos:escribir` |
| `DELETE` | `/vehiculos/{id}` | Elimina si no está en viaje. | `vehiculos:escribir` |
| `GET` | `/localidades` | Lista localidades y conteo por estado. | `vehiculos:leer` |
| `GET` | `/localidades/verificar` | Verifica un punto de Bogotá. | `vehiculos:leer` |
| `GET` | `/localidades/{codigo}` | Localidad con geometría GeoJSON. | `vehiculos:leer` |
| `GET` | `/vehiculos/{id}/clima` | Clima en la ubicación del vehículo. | `vehiculos:leer` |
| `GET` | `/vehiculos/{id}/direccion` | Dirección legible de la ubicación. | `vehiculos:leer` |
| `GET` | `/health` | Comprueba que el proceso está vivo. | Público |

### 6.6. Filtros y paginación

`GET /vehiculos` admite `tipo`, `estado`, `localidad`, `bateriaMin`, `lat`, `lng`, `radioMetros`, `pagina` y `tamano`.

`lat` y `lng` deben enviarse juntos. El radio predeterminado es 500 metros. Cuando se busca por cercanía, los resultados se ordenan del más cercano al más lejano y se incluye `distanciaMetros`.

### 6.7. Estados y reserva atómica

Las transiciones permitidas son:

```text
disponible     -> en_viaje
disponible     -> mantenimiento
en_viaje       -> disponible
en_viaje       -> mantenimiento
mantenimiento  -> disponible
```

No se permite repetir el estado actual. Tampoco se elimina un vehículo `en_viaje`.

El cambio usa una única operación condicional de MongoDB (`find_one_and_update`). La condición incluye el estado de origen permitido. Si dos solicitudes compiten por el mismo vehículo, una gana y la otra recibe `409`, evitando reservas dobles.

### 6.8. APIs de terceros

| Servicio | Uso | Caché | Alternativa si falla |
| --- | --- | --- | --- |
| Open-Meteo | Clima actual. | Aproximadamente 10 minutos. | Último dato guardado. |
| Nominatim/OpenStreetMap | Dirección a partir de coordenadas. | Aproximadamente 24 horas. | Último dato o localidad. |

Las llamadas tienen timeout, reintentos y backoff. Los valores de `origen` pueden ser `externo`, `cache`, `cache_desactualizada` o `local`.

### 6.9. Datos semilla

Con `SEED_ON_EMPTY=true`, la API carga 30 vehículos cuando la colección está vacía. La semilla facilita demos, pruebas de cercanía, recomendaciones, alertas y coordinación de zonas con otros grupos.

## 7. ApiFlotaMID: lógica de negocio

### 7.1. Propósito

`ApiFlotaMID` combina el CRUD de Flota con Viajes y zonas para resolver operaciones de negocio. No tiene base de datos propia.

Consulta:

- el CRUD de Flota para obtener vehículos;
- Viajes y zonas para conocer zonas prohibidas.

### 7.2. Arquitectura hexagonal

El código se divide así:

- `app/dominio/`: modelos, reglas, casos de uso, errores y puertos;
- `app/adaptadores/entrada/`: API HTTP, dependencias, seguridad, esquemas y OpenAPI;
- `app/adaptadores/salida/`: clientes HTTP, token y reloj;
- `simuladores/`: dobles de los servicios para desarrollo y pruebas.

El dominio no depende de FastAPI ni de `httpx`. En producción se conectan adaptadores HTTP y en pruebas implementaciones falsas, lo que permite probar reglas sin Internet ni dependencias reales.

### 7.3. Recomendaciones

Ruta local:

```text
GET /recomendaciones/vehiculo?lat=4.711&lng=-74.0721&tipo=scooter
```

El flujo es:

1. Busca vehículos cercanos, hasta 500 metros por defecto.
2. Considera solo vehículos `disponible`.
3. Exige batería de al menos 25 %.
4. Filtra por tipo si se envía `tipo`.
5. Consulta Viajes y zonas para descartar ubicaciones prohibidas.
6. Calcula `puntaje = distanciaMetros - (bateriaPct * 2)`.
7. Ordena de menor a mayor puntaje.
8. Devuelve como máximo tres recomendaciones.

Un puntaje menor es mejor: la cercanía y una batería alta favorecen la recomendación. Si no hay candidatos, responde `200` con lista vacía y un motivo. Si Viajes y zonas no responde, responde `503` para no recomendar a ciegas.

### 7.4. Alertas

Ruta local:

```text
GET /flota/alertas
```

Se analizan solo vehículos `disponible`. Un vehículo puede producir más de una alerta:

| Condición | Tipo | Prioridad |
| --- | --- | --- |
| Batería menor de 15 % | `bateria_baja` | `alta` si es menor de 10 %, si no `media` |
| Ubicación en zona prohibida | `zona_prohibida` | `alta` |
| Más de 2 horas sin actualizarse | `sin_actualizar` | `media` |

Se ordenan por prioridad y después por tiempo sin actualizar. Si Viajes y zonas falla, se conservan las alertas de batería y actualización y se agrega `zonas_no_verificadas`. La recomendación, en cambio, requiere validar zonas y responde `503`.

### 7.5. Integración del MID

| Dirección | Mecanismo | Variables |
| --- | --- | --- |
| Gateway → MID | `X-Gateway-Secret` | `GATEWAY_SECRET` |
| MID → ApiFlota | HTTP directo con secreto del CRUD | `FLOTA_CRUD_URL`, `FLOTA_CRUD_SECRET` |
| MID → Viajes y zonas | HTTP por el gateway | `GATEWAY_URL`, `CLIENT_ID`, `CLIENT_SECRET`, `TOKEN_SCOPE` |

`TokenGateway` guarda el token en memoria, lo renueva antes de expirar y evita solicitudes duplicadas concurrentes. Si `/token` responde `404`, puede interpretar que está conectado al Azure API Management actual y continuar sin token.

Las llamadas reintentan timeouts, errores de conexión, `429` y respuestas `5xx`; los errores `4xx` se dejan al caso de uso.

## 8. ApiGateway: entrada común

### 8.1. Propósito

`ApiGateway` crea una única superficie de entrada para el clúster. Sus funciones son:

- autenticar clientes;
- verificar alcances;
- limitar tráfico;
- reescribir rutas públicas a internas;
- agregar secretos internos;
- reenviar la petición al servicio correcto;
- conservar respuestas y errores de los servicios.

Archivos principales:

- `gateway/settings/servicios.json`: servicios y variables de URLs/secretos;
- `gateway/settings/rutas.json`: rutas, métodos, destinos, alcances y timeouts;
- `gateway/settings/limites.json`: límites y timeout por defecto;
- `gateway/krakend.tmpl`: plantilla de KrakenD;
- `clientes.catalogo.json`: clientes y permisos.

### 8.2. Gateway local y gateway real

Hay dos escenarios que no deben confundirse.

**Implementación local o alternativa del repositorio:** usa KrakenD Community, un servicio FastAPI de tokens, JWT RS256, JWKS y simuladores. En este escenario el cliente solicita `POST /token` y luego envía `Authorization: Bearer ...`.

**Gateway usado actualmente por el clúster:** la documentación de contexto indica Azure API Management en:

```text
https://rodar-api-gateway.azure-api.net
```

Ese APIM actualmente no expone `/token`; por eso el MID permite funcionar sin token en ese escenario. APIM agrega el secreto `X-Gateway-Secret` y aplica el prefijo configurado.

### 8.3. Servicio de tokens

El servicio de `ApiGateway/tokens/` implementa OAuth2 **Client Credentials**:

1. El cliente envía `client_id`, `client_secret`, `grant_type` y opcionalmente `scope`.
2. Se verifica el secreto contra su hash.
3. Se comprueba que los alcances solicitados pertenezcan al cliente.
4. Se emite un JWT firmado con RS256.
5. KrakenD valida el token usando la llave pública publicada como JWKS.

El token dura 900 segundos, aproximadamente 15 minutos. Contiene emisor, audiencia, cliente, alcances, fechas de emisión/expiración y `kid`.

Los secretos de clientes no se almacenan en claro en el catálogo. Las llaves privadas y archivos de credenciales no deben subirse al repositorio.

### 8.4. Clientes y alcances

| Cliente | Uso | Alcances principales |
| --- | --- | --- |
| `mid-flota` | Consultar zonas desde el MID de Flota. | `zonas:leer` |
| `mid-viajes` | Integrar Viajes con Flota y Cuentas. | Vehículos, usuarios y billetera |
| `mid-cuentas` | Consultar viajes y zonas para liquidaciones. | `viajes:leer`, `zonas:leer` |
| `cliente-demo` | Simular la aplicación final. | Recomendaciones, alertas, viajes y resumen |
| `administrador` | Integración y pruebas. | Todos; no usar en una aplicación real |

Alcances relevantes: `vehiculos:leer`, `vehiculos:escribir`, `recomendaciones:leer`, `alertas:leer`, `viajes:leer`, `viajes:escribir`, `zonas:leer`, `zonas:escribir`, `usuarios:leer`, `usuarios:escribir`, `billetera:leer`, `billetera:escribir` y `resumen:leer`.

### 8.5. Reescritura de rutas

En el diseño local algunas rutas públicas se transforman antes de llegar al servicio:

| Pública | Interna |
| --- | --- |
| `/flota/vehiculos` | `/vehiculos` |
| `/flota/localidades` | `/localidades` |
| `/flota/recomendaciones/vehiculo` | `/recomendaciones/vehiculo` |
| `/flota/alertas` | `/flota/alertas` |
| `/viajes/zonas/verificar` | `/zonas/verificar` |
| `/cuentas/usuarios` | `/usuarios` |

La excepción de `/flota/alertas` existe porque esa ruta ya está definida así dentro del MID. Por eso siempre debe revisarse `rutas.json` antes de integrar otro servicio.

### 8.6. Seguridad entre gateway y servicios

El gateway elimina cualquier `X-Gateway-Secret` enviado por el cliente y agrega el secreto propio del servicio destino. También puede agregar `X-Client-Id` a partir del token. Los servicios de Flota rechazan con `401` las solicitudes sin la cabecera correcta.

`/health`, `/docs` y `/openapi.json` son rutas públicas para diagnóstico y documentación.

## 9. Formato de errores

Las APIs de Flota utilizan:

```json
{
  "codigo": "vehiculo_no_encontrado",
  "mensaje": "No existe el vehículo solicitado.",
  "detalle": {}
}
```

Códigos frecuentes:

- `400`: datos o parámetros inválidos;
- `401`: falta la cabecera o no está autorizado;
- `403`: token sin el alcance requerido;
- `404`: recurso o ruta inexistente;
- `409`: conflicto de estado o concurrencia;
- `503`: dependencia necesaria no disponible;
- `500`: error interno o limitación del gateway.

KrakenD Community puede producir `401`, `403`, `429` y `500` sin cuerpo JSON. Cuando el error viene de Flota, el cuerpo con `codigo`, `mensaje` y `detalle` debe conservarse.

## 10. Ejemplos de flujos de negocio

### 10.1. Consultar recomendaciones

1. La aplicación solicita recomendaciones al gateway.
2. El gateway valida token y `recomendaciones:leer`, si se usa el gateway con tokens.
3. Agrega el secreto del MID.
4. El MID pide al CRUD vehículos disponibles cercanos y con batería suficiente.
5. El MID consulta Viajes y zonas para conocer zonas prohibidas.
6. Calcula puntajes y devuelve hasta tres vehículos.
7. La respuesta vuelve al cliente mediante el gateway.

### 10.2. Reservar un vehículo

1. El cliente o un MID solicita `PATCH /vehiculos/{id}/estado` con `en_viaje`.
2. La solicitud llega al CRUD con el secreto interno.
3. MongoDB verifica que el vehículo siga en un estado compatible.
4. Si otra petición ya lo reservó, la condición falla y se responde `409`.
5. Si gana, se actualiza estado, ubicación opcional, batería opcional y `actualizadoEn`.

## 11. Configuración por variables de entorno

### ApiFlota

| Variable | Uso |
| --- | --- |
| `MONGO_URI` | Conexión de MongoDB o Cosmos DB. |
| `MONGO_DB` | Base de datos, por defecto `flota`. |
| `GATEWAY_SECRET` | Secreto que debe enviar el gateway. |
| `SEED_ON_EMPTY` | Activa la carga de vehículos semilla. |
| `OPEN_METEO_URL` | URL de clima. |
| `NOMINATIM_URL` | URL de geocodificación inversa. |
| `EXTERNOS_TIMEOUT_S` | Timeout por intento. |
| `EXTERNOS_REINTENTOS` | Cantidad de reintentos. |
| `NOMINATIM_INTERVALO_S` | Espera entre peticiones a Nominatim. |

### ApiFlotaMID

| Variable | Uso |
| --- | --- |
| `GATEWAY_SECRET` | Secreto que permite entrar al MID. |
| `FLOTA_CRUD_URL`, `FLOTA_CRUD_SECRET` | Dirección y secreto del CRUD. |
| `GATEWAY_URL` | Gateway para Viajes y zonas. |
| `GATEWAY_TOKEN_URL` | Endpoint opcional de token. |
| `CLIENT_ID`, `CLIENT_SECRET` | Credenciales OAuth2. |
| `TOKEN_SCOPE` | Por defecto `zonas:leer`. |
| `ZONAS_RUTA` | Por defecto `/viajes/zonas/verificar`. |
| `GATEWAY_SUBSCRIPTION_KEY` | Llave opcional de APIM. |
| `RADIO_BUSQUEDA_M` | Radio de recomendaciones, por defecto 500. |
| `BATERIA_MINIMA` | Mínimo de batería, por defecto 25. |
| `MAX_RECOMENDACIONES` | Máximo de resultados, por defecto 3. |
| `BATERIA_ALERTA`, `BATERIA_ALERTA_ALTA` | Umbrales 15 y 10. |
| `HORAS_SIN_ACTUALIZAR` | Umbral de inactividad, por defecto 2 horas. |
| `CONCURRENCIA_ZONAS` | Consultas paralelas máximas, por defecto 10. |

### ApiGateway

El gateway utiliza URLs y secretos por servicio: `FLOTA_CRUD_URL`, `FLOTA_CRUD_SECRET`, `FLOTA_MID_URL`, `FLOTA_MID_SECRET`, `VIAJES_CRUD_URL`, `VIAJES_CRUD_SECRET`, `VIAJES_MID_URL`, `VIAJES_MID_SECRET`, `CUENTAS_CRUD_URL`, `CUENTAS_CRUD_SECRET`, `CUENTAS_MID_URL` y `CUENTAS_MID_SECRET`.

El servicio de tokens usa `JWT_PRIVATE_KEY_B64`, `CLIENTES_JSON`, `JWT_ISSUER`, `JWT_AUDIENCE` y `TOKEN_TTL_S`. La llave privada solo debe estar en el servicio de tokens; KrakenD utiliza la pública en forma de JWKS.

## 12. Ejecución local

### ApiFlota

Desde `ApiFlota/`:

```bash
make up
```

Levanta MongoDB y la API, normalmente en `http://localhost:8000`.

```bash
curl http://localhost:8000/health
curl -H "X-Gateway-Secret: cambiar-este-secreto" \
  "http://localhost:8000/vehiculos?lat=4.711&lng=-74.0721&radioMetros=300&estado=disponible"
```

### ApiFlotaMID

Desde `ApiFlotaMID/`:

```bash
make up
```

El MID se levanta normalmente en `http://localhost:8100` junto con simuladores.

```bash
curl -H "X-Gateway-Secret: cambiar-este-secreto" \
  "http://localhost:8100/recomendaciones/vehiculo?lat=4.711&lng=-74.0721"

curl -H "X-Gateway-Secret: cambiar-este-secreto" \
  "http://localhost:8100/flota/alertas"
```

### ApiGateway

Desde `ApiGateway/`:

```bash
make setup
make up
```

`make setup` genera configuración, llaves y credenciales locales. `make up` levanta tokens, KrakenD y simuladores en `http://localhost:8080`.

Los secretos generados son de desarrollo y no deben subirse al repositorio.

## 13. Pruebas

### ApiFlota

Las pruebas usan un MongoDB real de pruebas para comprobar índices geoespaciales, `$geoIntersects`, búsquedas cercanas y reserva atómica.

```bash
cd ApiFlota
make test
```

También verifican contrato OpenAPI, semilla y documentación.

### ApiFlotaMID

```bash
cd ApiFlotaMID
make test
```

Se cubren reglas de dominio, adaptadores HTTP, tokens, paginación, validación, recomendaciones, alertas, caídas de dependencias y recorrido end-to-end con simuladores.

### ApiGateway

```bash
cd ApiGateway
make test
```

Se prueban el servicio de tokens y el recorrido completo a través del gateway. Las rutas se generan desde el catálogo, por lo que agregar una ruta permite generar casos correspondientes.

## 14. Contratos y documentación técnica

Cada API mantiene contratos OpenAPI:

- `docs/openapi.json`: contrato OpenAPI 3.1 generado desde FastAPI;
- `docs/openapi-3.0.3.json`: versión compatible con Azure API Management;
- `docs/integracion.md`: guía para consumidores;
- `docs/despliegue-azure.md`: despliegue e infraestructura.

En `ApiFlota` también son importantes `docs/geoespacial.md`, `docs/terceros.md`, `docs/semilla.md`, `docs/Proyecto Rodar.drawio` y `PENDIENTES.md`.

En `ApiGateway`, `docs/rutas.md` se genera a partir de `gateway/settings/rutas.json` y `clientes.catalogo.json`. Se debe modificar la configuración fuente y luego ejecutar `make docs`, no editar manualmente el archivo generado.

## 15. Despliegue planeado en Azure

El diseño contempla:

- grupo de recursos `rg-rodar`;
- Azure Container Registry;
- Azure Container Apps;
- Cosmos DB con API de MongoDB;
- ingreso público únicamente al gateway;
- CRUD y MID con ingreso interno;
- réplicas mínimas en cero para reducir costos;
- secretos administrados por la plataforma;
- despliegue mediante GitHub y OIDC.

El orden previsto es:

```text
ApiFlota -> ApiFlotaMID -> ApiGateway
```

Las plantillas Bicep y los workflows están escritos y tienen validaciones estáticas, pero el despliegue completo en Azure todavía debe ejecutarse y probarse con una suscripción real.

## 16. Estado actual y pendientes relevantes

- El CRUD se probó principalmente contra MongoDB; las consultas reales contra Cosmos DB aún deben validarse.
- El MID tiene simuladores y pruebas end-to-end, pero se debe confirmar el contrato real de Viajes y zonas, especialmente la ruta de verificación y el campo `permitida`.
- El gateway local con KrakenD y tokens es una implementación alternativa probada en Docker.
- El gateway real del clúster está documentado como Azure API Management y actualmente no expone `/token`.
- `/health` verifica que el proceso esté vivo, pero no necesariamente que MongoDB y dependencias estén listas.
- Las alertas hacen una consulta a zonas por vehículo; con flotas grandes podría convenir un endpoint por lotes o caché.
- La recomendación no modifica su puntaje con base en el clima; es una posible mejora futura.
- Se deben completar los aportes de cada integrante y mantener sincronizados contratos y documentación.
- Los secretos, `.env`, llaves privadas y credenciales no deben subirse a Git.

## 17. Recomendaciones de mantenimiento

1. Cambiar contrato, código y pruebas en la misma modificación.
2. Regenerar OpenAPI después de agregar o modificar endpoints.
3. Actualizar rutas y Postman cuando cambie el gateway.
4. Guardar secretos solo en variables de entorno o administradores de secretos.
5. Probar primero reglas de dominio del MID con dobles y luego integraciones HTTP.
6. No permitir llamadas directas a servicios internos en producción.
7. Confirmar prefijos del gateway antes de integrar otro grupo.
8. Usar `409` para conflictos de estado y no ocultarlos como errores genéricos.
9. Mantener el orden GeoJSON `[longitud, latitud]`.
10. Revisar `PENDIENTES.md` antes de considerar terminado un despliegue.

## 18. Glosario

- **CRUD**: crear, leer, actualizar y eliminar.
- **MID**: capa intermedia de lógica de negocio que compone servicios.
- **Gateway**: puerta de entrada que enruta, autentica y protege servicios.
- **Scope o alcance**: permiso de un token para acceder a rutas.
- **JWT**: token firmado que transporta identidad y permisos.
- **JWKS**: conjunto de llaves públicas para verificar JWT.
- **GeoJSON**: formato de puntos, polígonos y multipolígonos.
- **Índice `2dsphere`**: índice de MongoDB para consultas geográficas.
- **Backoff**: espera progresiva entre reintentos.
- **Semilla**: datos iniciales de desarrollo, demostración y pruebas.

## 19. Archivos recomendados para seguir estudiando

1. [`ApiFlota/README.md`](ApiFlota/README.md)
2. [`ApiFlota/CONTEXTO.md`](ApiFlota/CONTEXTO.md)
3. [`ApiFlota/app/main.py`](ApiFlota/app/main.py)
4. [`ApiFlota/app/routers/vehiculos.py`](ApiFlota/app/routers/vehiculos.py)
5. [`ApiFlota/app/db/vehiculos.py`](ApiFlota/app/db/vehiculos.py)
6. [`ApiFlotaMID/README.md`](ApiFlotaMID/README.md)
7. [`ApiFlotaMID/app/dominio/recomendar.py`](ApiFlotaMID/app/dominio/recomendar.py)
8. [`ApiFlotaMID/app/dominio/alertas.py`](ApiFlotaMID/app/dominio/alertas.py)
9. [`ApiGateway/README.md`](ApiGateway/README.md)
10. [`ApiGateway/gateway/settings/rutas.json`](ApiGateway/gateway/settings/rutas.json)
11. [`ApiGateway/tokens/app/main.py`](ApiGateway/tokens/app/main.py)

Con esos archivos se puede seguir el recorrido completo: petición HTTP, validación, caso de uso, adaptadores, persistencia o llamadas a otros servicios y respuesta final.
