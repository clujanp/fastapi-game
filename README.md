# FastAPI Game

REST API con FastAPI y conceptos SOLID para juego multijugador.

## 🚀 Stack

FastAPI • Python 3.13 • MySQL • SQLAlchemy • Docker • JWT

## 🛠️ Setup

```bash
cp .env.example .env
docker-compose up --build
```

**API**: <http://localhost:8000>  
**Docs**: <http://localhost:8000/docs>

## 🐛 Debugging

Localmente docker-compose levanta la app con debugpy en el puerto 5678.

## �📚 Documentación de la API

Una vez que la aplicación esté corriendo, puedes acceder a:

- **Swagger UI**: http://localhost:8000/docs
- **ReDoc**: http://localhost:8000/redoc
- **OpenAPI JSON**: http://localhost:8000/openapi.json

## 🗄️ Base de Datos

### Configuración de MySQL

El servicio MySQL en Docker está configurado con:

- **Puerto**: 3306
- **Base de datos**: fastapi_game
- **Usuario**: gameuser
- **Contraseña**: gamepassword
- **Root Password**: rootpassword

### Migraciones con Alembic

Inicializar Alembic (si no existe):

```bash
uv run alembic init alembic
```

Crear una migración:

```bash
uv run alembic revision --autogenerate -m "descripción del cambio"
```

Aplicar migraciones:

```bash
uv run alembic upgrade head
```

## 🧪 Testing

```bash
# Ejecutar tests (cuando se implementen)
uv run pytest
```

## 📁 Estructura

```text
app/
├── main.py       # FastAPI entry point
├── database.py   # SQLAlchemy config
├── config.py     # Settings
├── models/       # DB models
├── schemas/      # Pydantic schemas
├── routers/      # API endpoints
└── services/     # Business logic
```
