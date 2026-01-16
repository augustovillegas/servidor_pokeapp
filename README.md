<div align="center">

# 🧩 PokeApp Legacy API

Backend REST para una PokeApp fullstack que conserva la estructura original del proyecto legacy y expone endpoints para Pokemones y usuarios.

![Node.js](https://img.shields.io/badge/Node.js-18%2B-3c873a?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-4.x-000000?logo=express&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-Auth-000000?logo=jsonwebtokens&logoColor=white)

[Demo (pendiente)](#-deployment) · [API Base](http://localhost:8080/api) · [LinkedIn](https://www.linkedin.com/in/augustovillegas/)

[Descripción](#-descripción) · [Características](#-características) · [Stack](#-stack-tecnológico) · [Inicio rápido](#-inicio-rápido) · [Endpoints](#-api-integration--endpoints)

</div>

---

## 📑 Tabla de Contenidos

- [📌 Descripción](#-descripción)
- [✅ Características](#-características)
- [🧰 Stack Tecnológico](#-stack-tecnológico)
- [🚀 Inicio Rápido](#-inicio-rápido)
- [🏗️ Arquitectura](#-arquitectura)
- [🗂️ Estructura del Proyecto](#-estructura-del-proyecto)
- [🧱 Componentes / Módulos Principales](#-componentes--módulos-principales)
- [🧪 Validaciones](#-validaciones)
- [🔌 API Integration / Endpoints](#-api-integration--endpoints)
- [📜 Scripts Disponibles](#-scripts-disponibles)
- [🔐 Variables de Entorno](#-variables-de-entorno)
- [🌍 Deployment](#-deployment)
- [📘 Guías de Uso](#-guías-de-uso)
- [🛠️ Personalización / Extensión](#-personalización--extensión)
- [🤝 Contribuciones](#-contribuciones)
- [📄 Licencia](#-licencia)

---

## 📌 Descripción

Esta API resuelve la gestión de una PokeApp en su versión legacy: maneja CRUD de Pokemones, autenticación básica con JWT y endpoints de usuarios con subida de avatar. Está pensada para demostrar fundamentos backend de forma clara y presentable en un portfolio.

- **Problema que resuelve:** centraliza datos y operaciones de Pokedex en una API REST.
- **Para quién es:** desarrolladores que quieren revisar una app fullstack inicial con estructura modular.
- **Tipo de aplicación:** backend Node.js + Express con datos en memoria.

---

## ✅ Características

- ✅ CRUD completo de Pokemones con validaciones.
- ✅ Filtro por tipo de Pokemon vía query string.
- ✅ Autenticación con JWT (access y refresh).
- ✅ Gestión de usuarios con roles y estado activo.
- ✅ Subida de avatar con `connect-multiparty`.
- ✅ Respuestas consistentes y manejo global de errores.

---

## 🧰 Stack Tecnológico

| Tecnología | Propósito |
| --- | --- |
| Node.js | Runtime del servidor |
| Express.js | Framework HTTP |
| dotenv | Variables de entorno |
| jsonwebtoken | Tokens JWT |
| bcryptjs | Hash de contraseñas |
| cors | CORS |
| connect-multiparty | Upload de archivos |

---

## 🚀 Inicio Rápido

### Prerrequisitos

- Node.js 18+ (recomendado)
- npm 9+

### Instalación

```bash
npm install
```

### Ejecutar en local

```bash
node app.js
```

<details>
  <summary>¿Por qué no usar <code>npm start</code>?</summary>
  El script actual apunta a <code>index.js</code>, pero el entrypoint real es <code>app.js</code>. Para usar <code>npm start</code>, actualiza el script en <code>package.json</code> a <code>node app.js</code>.
</details>

---

## 🏗️ Arquitectura

El proyecto sigue una arquitectura por capas: rutas → controladores → lógica/validaciones → datos en memoria.

```
Request
  |
  |--> Routes (routes/)
        |
        |--> Middlewares (middlewares/)
        |
        |--> Controllers (controllers/)
              |
              |--> Utils / Models (utils/, models/)
              |
              |--> Data Store (db/db.js)
  |
Response (JSON)
```

**Patrones utilizados**
- Separación por responsabilidades (routes/controllers/middlewares).
- DTO implícito con validaciones de entrada.
- Respuestas estandarizadas en `utils/utils.js`.

---

## 🗂️ Estructura del Proyecto

```
06-webserver/
├─ app.js                 # Entry point del servidor
├─ controllers/           # Controladores de lógica HTTP
├─ db/                    # Datos en memoria (lista de Pokemones)
├─ middlewares/           # Validaciones y auth JWT
├─ models/                # Modelos (Server, User, Pokemon)
├─ public/                # Recursos estáticos (landing mínima)
├─ routes/                # Definición de endpoints
├─ uploads/               # Avatares subidos
├─ utils/                 # Helpers, constantes, JWT
├─ .env                   # Variables de entorno
└─ package.json
```

---

## 🧱 Componentes / Módulos Principales

**Backend**

- **Server**: `models/server.js` inicializa Express, middlewares y rutas.
- **Controllers**: `controllers/*.js` manejan la lógica de negocio.
- **Routes**: `routes/*.js` definen la API REST.
- **Middlewares**: `middlewares/*.js` validan datos y auth.
- **Utils**: `utils/*.js` centralizan constantes y tokens.

---

## 🧪 Validaciones

- **ID de Pokemon**: verifica entero válido (`validatePokemonId`).
- **Tipo de Pokemon**: valida contra lista permitida (`validatePokemonType`).
- **Payload de Pokemon**: asegura campos requeridos (`validatePokemonData`).
- **Auth JWT**: revisa expiración y formato de token (`asureAuth`).

---

## 🔌 API Integration / Endpoints

**Base URL:** `http://localhost:8080/api`

| Método | Endpoint | Auth | Descripción |
| --- | --- | --- | --- |
| GET | `/pokemones/all` | No | Listar todos |
| GET | `/pokemones/type?type=Fire` | No | Filtrar por tipo |
| GET | `/pokemones/:id` | No | Obtener por ID |
| POST | `/pokemones` | No | Crear Pokemon |
| PUT | `/pokemones/:id` | No | Actualizar Pokemon |
| DELETE | `/pokemones/:id` | No | Eliminar Pokemon |
| POST | `/auth/register` | No | Registrar usuario |
| POST | `/auth/login` | No | Login y token |
| POST | `/auth/refreshAccessTtoken` | No | Refrescar token |
| GET | `/users/me` | Sí | Perfil del usuario |
| GET | `/users/all?active=true` | Sí | Listar usuarios |
| POST | `/users/user` | Sí | Crear usuario |
| PATCH | `/users/:id` | Sí | Actualizar usuario |
| DELETE | `/users/:id` | Sí | Eliminar usuario |

### Modelos de datos (JSON)

```json
{
  "id": 1,
  "name": "Bulbasaur",
  "type": ["Grass", "Poison"],
  "skills": ["Overgrow"],
  "image": "https://assets.pokemon.com/assets/cms2/img/pokedex/full/001.png"
}
```

```json
{
  "id": 1,
  "firstname": "Ash",
  "lastname": "Ketchum",
  "email": "ash@kanto.com",
  "role": "admin",
  "active": true,
  "avatar": "/uploads/avatar/archivo.jpg"
}
```

---

## 📜 Scripts Disponibles

| Script | Comando | Descripción |
| --- | --- | --- |
| start | `npm start` | Ejecuta el script configurado (`node index.js`) |
| test | `npm test` | Placeholder (no hay tests configurados) |

---

## 🔐 Variables de Entorno

| Variable | Descripción | Ejemplo |
| --- | --- | --- |
| PORT | Puerto del servidor | `8080` |

Ejemplo `.env`:

```env
PORT=8080
```

> Nota: el secreto JWT y credenciales demo están en `utils/constants.js`. Para producción, muévelos a variables de entorno.

---

## 🌍 Deployment

Servicio recomendado: **Render** o **Railway**.

1. Sube el repo a GitHub.
2. Configura `PORT` en variables de entorno.
3. Comando de build: `npm install`.
4. Comando de start: `node app.js`.

---

## 📘 Guías de Uso

### 1) Listar Pokemones

```bash
curl http://localhost:8080/api/pokemones/all
```

### 2) Filtrar por tipo

```bash
curl "http://localhost:8080/api/pokemones/type?type=Fire"
```

### 3) Login y acceso protegido

```bash
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d "{\"email\":\"admin\",\"password\":\"admin123456\"}"
```

```bash
curl http://localhost:8080/api/users/me \
  -H "Authorization: Bearer <TOKEN>"
```

---

## 🛠️ Personalización / Extensión

- Reemplazar `db/db.js` por una base real (MongoDB/PostgreSQL).
- Mover `JWT_SECRET_KEY` y credenciales a `.env`.
- Agregar paginación y filtros avanzados en `/pokemones`.
- Incorporar tests con Jest o Vitest.

---

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Abre un issue con el cambio propuesto y luego un pull request con descripción clara del objetivo.

---

## 📄 Licencia

Este proyecto está licenciado bajo **ISC**.

---

<div align="center">

Hecho con pasión para preservar la primera PokeApp fullstack.  
[Volver arriba](#-pokeapp-legacy-api) · [LinkedIn](https://www.linkedin.com/in/augustovillegas/)

</div>
