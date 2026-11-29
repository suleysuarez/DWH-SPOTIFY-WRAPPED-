# Mi Spotify Wrapped — Personal Data Warehouse

Aplicación full-stack para sincronizar, analizar y visualizar el historial de Spotify en un Data Warehouse personal.

**En línea:** [dwh-spotify-wrapped.vercel.app](https://dwh-spotify-wrapped.vercel.app) (frontend en Vercel, API en Render, base de datos en Neon).
La app de Spotify está en modo desarrollo: solo pueden entrar las cuentas agregadas en *User Management*. El servidor gratuito puede tardar en responder la primera vez.

**Proyecto académico — Universidad de Pamplona 2026-I**
Autoras/es: Suley Suárez y Jhonatan Vera | Profesor: Juan Alejandro Carrillo Jaimes

---

## Stack

| Capa | Tecnologías |
|---|---|
| Frontend | React 19 + TypeScript + Vite + Tailwind CSS 4 + Wouter |
| Backend | FastAPI + SQLAlchemy 2.0 + Alembic + PostgreSQL |
| Auth | OAuth 2.0 PKCE (Spotify) + JWT HS256 (8h) |
| ETL | Extract → Transform → Load → enriquecimiento (completo semanal e incremental) |
| Automatización | GitHub Actions |
| Análisis | Jupyter, pandas, matplotlib, seaborn |
| UI | Glassmorphism Premium Dark (#121212 + #1DB954) |

---

## Arquitectura General

![Arquitectura: el navegador usa el frontend en Vercel, que consulta la API en Render; la API lee y carga el Data Warehouse en Neon con datos de Spotify y Last.fm, y GitHub Actions ejecuta el ETL programado](backend/docs/images/arquitectura.png)

## Modelo de datos (estrella)

![Modelo estrella: fact_listening_history relacionada con dim_users, dim_artists y dim_tracks, más etl_audit y pkce_sessions](backend/docs/images/modelo-estrella.png)

| Tabla | Tipo | Contenido |
|---|---|---|
| `fact_listening_history` | Hechos | Una fila por reproducción: `user_id`, `track_id`, `artist_id`, `played_at` (UTC), `hour_of_day`, `day_of_week`, `context_type`. Única por `(user_id, played_at)` |
| `dim_users` | Dimensión | Perfil y tokens de Spotify |
| `dim_artists` | Dimensión | Nombre, imagen, seguidores, `genres` (`TEXT[]`) |
| `dim_tracks` | Dimensión | Canción, álbum, duración; referencia a su artista |
| `etl_audit` | Auditoría | Estado, duración, contadores, cursor, tipo de carga y origen |

`pkce_sessions` (esquema `public`) apoya la autenticación. `dim_tracks` también referencia a `dim_artists`, y `etl_audit` guarda además el origen de cada ejecución (`trigger_source`).

## Pipeline ETL

1. **Extract:** renueva el token y pide perfil, top 50 de artistas y canciones, y reproducciones recientes desde el último cursor.
2. **Transform:** mapea al esquema y deriva hora y día de la semana.
3. **Load:** usuario → artistas → canciones → historial, sin duplicados.
4. **Enriquecimiento:** imágenes, seguidores y géneros (Spotify o Last.fm). Al final restaura los géneros revisados de `backend/app/data/genre_overrides.json`.

El ETL **completo** corre los lunes o en la primera ejecución de la semana; el resto son **incrementales**.
Spotify solo entrega las últimas 50 reproducciones: lo que exceda ese número entre dos cargas se pierde.

**Flujo OAuth:**
1. Frontend → `GET /v1/auth/login` → recibe `authorization_url`
2. Redirección a Spotify (el backend genera `code_verifier` y `code_challenge`)
3. Spotify → `GET /v1/auth/callback?code=X&state=Y` → el backend guarda al usuario y genera un código de un solo uso
4. Frontend en `/callback?code=XC` → `POST /v1/auth/exchange` → guarda el JWT en `localStorage["app_token"]` → `/dashboard`

---

## Instalación Local

### Requisitos

- Node.js 22+ y pnpm (`corepack enable` si no está instalado)
- Python 3.10+
- PostgreSQL 14+ (o cuenta en [Neon](https://neon.tech))
- Aplicación registrada en [Spotify Developer Dashboard](https://developer.spotify.com/dashboard)

### 1. Configurar Backend

```bash
cd backend
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # Linux/Mac
pip install -r requirements.txt
```

Crear `backend/.env`:

```env
DATABASE_URL=postgresql://user:pass@host:5432/dbname
SPOTIFY_CLIENT_ID=...
SPOTIFY_CLIENT_SECRET=...
SPOTIFY_REDIRECT_URI=http://localhost:8000/v1/auth/callback
JWT_SECRET=...           # python -c "import secrets; print(secrets.token_hex(32))"
FRONTEND_URL=http://localhost:3000
ALLOW_HOSTS=http://localhost:3000
LASTFM_API_KEY=...       # opcional: géneros de artistas
```

Ejecutar migraciones e iniciar:

```bash
alembic upgrade head
python -m uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### 2. Configurar Frontend

```bash
# Desde la raíz del proyecto
corepack enable
pnpm install
```

Crear `.env.local` en la **raíz** del proyecto (sin él, el frontend usa el backend publicado):

```env
VITE_API_URL=http://localhost:8000
```

Iniciar:

```bash
pnpm dev     # puerto 3000
pnpm check   # tipos
pnpm build   # producción
```

### 3. Pruebas

```bash
cd backend
pytest tests/
```

---

## Flujo de Uso

1. **Login:** "Conectar con Spotify" → autorizar → `/dashboard`.
2. **ETL** (`/etl`): "Sincronizar Ahora", estado del DWH e historial con el origen de cada ejecución (Manual o Programada).
3. **Dashboard:** indicadores, top de artistas y canciones, géneros, minutos, canción favorita, actividad por hora (hora local) y buscador.
4. **Wrapped** (`/wrapped`): minutos, artista y canción favoritos y hora pico.
5. **Perfil:** datos de la cuenta Spotify.

---

## Endpoints API (bajo `/v1`)

| Método | Ruta | Auth | Descripción |
|---|---|---|---|
| GET | `/auth/login` | No | URL de autorización OAuth |
| GET | `/auth/callback` | No | Recibe el code de Spotify y redirige con un código de un solo uso |
| POST | `/auth/exchange` | No | Cambia el código de un solo uso (60 s) por el JWT |
| GET | `/artists/top` | JWT | Top 10 artistas del DWH |
| GET | `/tracks/top` | JWT | Top 10 canciones del DWH |
| GET | `/history/peak-hour` | JWT | Hora pico de escucha |
| GET | `/history/peak-hour/distribution` | JWT | Distribución por las 24 horas |
| GET | `/history/genres` | JWT | Top géneros musicales |
| GET | `/history/stats` | JWT | Stats rápidas (conteos, última sync) |
| GET | `/history/recently-played` | JWT | Reproducciones recientes |
| GET | `/history/wrapped` | JWT | Resumen: minutos, artista y canción favoritos, hora pico |
| GET | `/profile/me` | JWT | Perfil del usuario (desde DWH) |
| POST | `/etl/run` | JWT | Disparar pipeline ETL completo |
| GET | `/etl/status` | JWT | Estado del DWH + auditoría |
| GET | `/etl/history` | JWT | Historial paginado de ejecuciones |
| GET | `/etl/{run_id}/tracks` | JWT | Canciones de una ejecución |
| POST | `/etl/backfill-artists` | JWT | Completa datos faltantes de artistas |
| POST | `/etl/backfill-tracks` | JWT | Completa datos faltantes de canciones |
| GET | `/search` | JWT | Busca artistas y canciones del propio historial |

---

## Sincronización automática

`.github/workflows/sync-etl.yml` ejecuta `backend/scripts/sync_etl.py` contra la base de producción, programado **cada hora (minuto 17)**.
GitHub no garantiza la hora: las ejecuciones programadas pueden retrasarse varias horas u omitirse. Para datos al día, usar **Sincronizar Ahora** en `/etl` o **Actions → Sincronizar ETL → Run workflow**.

Secretos en el entorno **`SECRETS`** (**Settings → Environments**), con los mismos valores que Render:
`DATABASE_URL`, `SPOTIFY_CLIENT_ID`, `SPOTIFY_CLIENT_SECRET`, `JWT_SECRET`, `LASTFM_API_KEY`.

El repositorio es público: los registros de Actions solo muestran un número de usuario y cuántas reproducciones nuevas hubo.

---

## Análisis exploratorio (EDA)

| Notebook | Datos |
|---|---|
| [`notebooks/eda_spotify_vera_suarez.ipynb`](notebooks/eda_spotify_vera_suarez.ipynb) | Mayo 2026: cuatro preguntas e interpretación individual (horas en UTC) |
| [`notebooks/eda_spotify_nov_2026.ipynb`](notebooks/eda_spotify_nov_2026.ipynb) | Noviembre 2026: datos recientes (horas de Colombia) |

No guardar en las salidas consultas que muestren tokens o correos (`dim_users`).

---

## Seguridad

- **JWT:** HS256, 8h de expiración, almacenado en `localStorage["app_token"]`
- **PKCE:** `code_verifier` y `code_challenge` generados en el backend, PKCESessions en BD
- **CORS:** Controlado con `ALLOW_HOSTS` (sin wildcard)
- **Scopes Spotify:** `user-read-private user-read-email user-top-read user-read-recently-played`

---

## Troubleshooting

**CORS error:** Verificar que `ALLOW_HOSTS` en `.env` coincida exactamente con el origen del frontend.

**"No such table" en el backend:** Ejecutar `alembic upgrade head` y asegurarse que el schema `dwh` exista en PostgreSQL.

**ETL falla:** Revisar logs en `/etl`. Si la sesión de Spotify expiró, cerrar sesión y volver a entrar.

**La sincronización de Actions falla con `ArgumentError`:** los secretos están llegando vacíos; revisar que estén en el entorno `SECRETS`.

**JWT expirado:** El token dura 8h. Hacer logout y volver a autenticarse con Spotify.

---

## Estructura del Proyecto

```
├── .github/workflows/    # ci.yml (pytest) y sync-etl.yml (ETL programado)
├── backend/              # FastAPI + SQLAlchemy + Alembic
│   ├── app/
│   │   ├── core/         # configuración, base de datos, middleware
│   │   ├── data/         # genre_overrides.json (géneros revisados)
│   │   ├── models/       # ORM del esquema dwh
│   │   ├── v1/           # Código activo: routers, services, schemas
│   │   ├── routers/ schemas/ services/   # ⚠️ LEGACY, no montados en main.py
│   │   └── main.py
│   ├── docs/             # documentación y diagrama del DWH
│   ├── migrations/       # Alembic
│   ├── scripts/          # sync_etl.py, backfill_artists.py
│   └── tests/
├── frontend/             # React + Vite
│   ├── public/           # imágenes y videos
│   └── src/
│       ├── pages/        # Login, Callback, Dashboard, Wrapped, Profile, Etl, errores
│       ├── components/   # dashboard/ (sections/), etl/, layout/, ui/
│       └── lib/ hooks/ types/ router/ contexts/
├── notebooks/            # EDA
├── server/               # Express (scaffold; Vercel sirve el build de Vite)
├── shared/               # Constantes compartidas (scaffold inicial)
└── vite.config.ts        # root=frontend/, alias @ y @shared
```
