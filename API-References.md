# API Reference
The PGMitra backend provides a RESTful API for all client-side operations.

**Base URL**: http://localhost:1234

## Authentication
Most endpoints are protected and require a JSON Web Token (JWT) to be included in the Authorization header of the request.

**Header Format**: Authorization: Bearer <your_jwt_token>

You can obtain a token by calling the /api/auth/login endpoint.

## Common Responses

**Success**: 200 OK, 201 Created

**Client Error**: 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found

**Server Error**: 500 Internal Server Error

## Authentication Endpoints

**POST** /api/auth/owner/register

Registers a new property owner.

**Body**: { "name": "...", "email": "...", "password": "..." }

**POST** /api/auth/tenant/register

Registers a new tenant.

**Body**: { "name": "...", "email": "...", "password": "..." }

**POST** /api/auth/login

Authenticates a user and returns a JWT.

**Body**: { "email": "...", "password": "..." }

**Response**: { "accessToken": "...", "refreshToken": "..." }

## Room Management Endpoints (Owner-only)

**POST** /api/rooms

Adds a new room to a property.

**Requires**: ROLE_OWNER

**GET** /api/rooms

Retrieves a list of all rooms for the owner's property.

**Requires**: ROLE_OWNER

**PUT** /api/rooms/{roomId}

Updates the details of a specific room.

**Requires**: ROLE_OWNER

## Tenant Management Endpoints (Owner-only)

**GET** /api/tenants

Retrieves a list of all tenants in the owner's property.

**Requires**: ROLE_OWNER

**POST** /api/tenants/{tenantId}/assign-room/{roomId}

Assigns a tenant to a room.

**Requires**: ROLE_OWNER

(This is a sample list. The full list of endpoints can be found by examining the @RequestMapping annotations in the controller package of the backend source code.)