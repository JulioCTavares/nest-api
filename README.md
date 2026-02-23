# Boilerplate API: NestJS + Bun + Drizzle + PostgreSQL + Redis

Este repositório agora serve como **guia/base de boilerplate** para novos projetos backend com foco em:

- performance
- manutenibilidade
- segurança
- escalabilidade

---

## 1) Recomendação de stack (TypeScript vs Java vs Go)

Como você quer uma base para acelerar novos projetos, minha sugestão prática é:

### Opção recomendada (equilíbrio melhor para produtividade + robustez)
- **Linguagem/Runtime:** TypeScript + Bun
- **Framework:** NestJS
- **ORM:** Drizzle ORM
- **Banco:** PostgreSQL
- **Cache:** Redis
- **Filas/Eventos (opcional robustez):** BullMQ + Redis / NATS / Kafka
- **Observabilidade:** OpenTelemetry + Prometheus + Grafana

### Quando escolher Java
Escolha Java (Spring Boot) se seu cenário exigir:
- ecossistema enterprise muito tradicional
- times grandes já experientes em Java
- requisitos de compliance corporativa com stack padronizada

### Quando escolher Go
Escolha Go se seu cenário exigir:
- serviços ultra enxutos de alta concorrência
- baixa latência extrema com footprint menor
- arquitetura de microserviços com times maduros em Go

### Conclusão
Para **boilerplate de múltiplos projetos** com time fullstack, velocidade de entrega e padrão de código consistente, **NestJS + TypeScript (rodando em Bun)** é a melhor relação custo/benefício.

---

## 2) Escopo mínimo do boilerplate

### Funcionalidades obrigatórias
- cadastro (`POST /auth/register`)
- login (`POST /auth/login`)
- perfil autenticado (`GET /auth/me`)
- refresh token (`POST /auth/refresh`)
- logout (`POST /auth/logout`)

### Segurança JWT
- Access Token curto (ex: 15 min)
- Refresh Token longo (ex: 7-30 dias)
- refresh token **hash** armazenado em banco
- rotação de refresh token a cada refresh
- invalidar sessão no logout

### Cache Redis
- cache de leitura de `/auth/me`
- blacklist opcional de access token (quando necessário)
- rate limiting em endpoints críticos (`/auth/login`, `/auth/register`)

---

## 3) Arquitetura recomendada

### Ferramentas base do boilerplate

- **Runtime/Package manager:** Bun
- **Framework HTTP e DI:** NestJS
- **ORM SQL type-safe:** Drizzle ORM
- **Driver PostgreSQL:** `pg`
- **Cache e rate limit:** Redis + `ioredis`
- **Autenticação:** `@nestjs/jwt` + `passport-jwt`
- **Hash de senha:** `argon2`
- **Validação DTO:** `class-validator` + `class-transformer`
- **Documentação da API:** Swagger (`@nestjs/swagger`)
- **Testes:** Jest + Supertest
- **Qualidade:** ESLint + Prettier + Husky + lint-staged
- **Observabilidade (recomendado):** OpenTelemetry + Prometheus + Grafana

### Exemplos rápidos de uso das ferramentas

```bash
# Bun (instalar dependências)
bun install

# NestJS (rodar em desenvolvimento)
bun run start:dev

# Drizzle (gerar migration)
bunx drizzle-kit generate:pg

# PostgreSQL (subir local via Docker)
docker compose up -d postgres

# Redis (subir local via Docker)
docker compose up -d redis

# Jest (rodar testes)
bun run test

# ESLint (lint)
bun run lint
```

### Estrutura de pastas

```txt
src/
  app.module.ts
  main.ts

  modules/
    auth/
      application/
        use-cases/
          login.use-case.ts
          register.use-case.ts
          refresh-token.use-case.ts
          me.use-case.ts
      domain/
        entities/
          user.entity.ts
        services/
          token.domain-service.ts
        repositories/
          user.repository.ts
      infrastructure/
        controllers/
          auth.controller.ts
        persistence/
          drizzle-user.repository.ts
        crypto/
          bun-password-hasher.service.ts
        jwt/
          jwt-token.service.ts
      dto/
        register.dto.ts
        login.dto.ts
      auth.module.ts

    cache/
      cache.module.ts
      redis-cache.service.ts

    health/
      health.controller.ts

  shared/
    config/
      env.schema.ts
    exceptions/
    guards/
    interceptors/
    patterns/
      proxy/
      factory/
      builder/
```

### Princípios SOLID aplicados
- **S**: cada use case com responsabilidade única
- **O**: novas estratégias de token/cache sem alterar regras centrais
- **L**: interfaces de repositório substituíveis (Drizzle/mock)
- **I**: contratos pequenos (ex.: `TokenService`, `CacheService`)
- **D**: casos de uso dependem de abstrações, não de implementação concreta

---

## 4) Design Patterns sugeridos

### 4.1 Proxy Pattern
Use um `CacheProxy` para encapsular cache de leitura do perfil (`/me`).

Exemplo de ideia:
- `UserProfileService` (origem do dado)
- `CachedUserProfileProxy` (verifica Redis antes do banco)

Exemplo:
```ts
interface UserProfileReader {
  getById(userId: string): Promise<UserProfileDto>;
}

class UserProfileService implements UserProfileReader {
  constructor(private readonly userRepo: UserRepository) {}

  async getById(userId: string): Promise<UserProfileDto> {
    return this.userRepo.findProfileById(userId);
  }
}

class CachedUserProfileProxy implements UserProfileReader {
  constructor(
    private readonly target: UserProfileReader,
    private readonly cache: CacheService,
  ) {}

  async getById(userId: string): Promise<UserProfileDto> {
    const key = `user:profile:${userId}`;
    const cached = await this.cache.get<UserProfileDto>(key);
    if (cached) return cached;

    const profile = await this.target.getById(userId);
    await this.cache.set(key, profile, 60);
    return profile;
  }
}
```

### 4.2 Factory Pattern
Use `TokenPayloadFactory` para montar payload de JWT por contexto:
- login padrão
- refresh
- serviço interno (se surgir)

Exemplo:
```ts
type TokenContext = 'access' | 'refresh' | 'internal';

class TokenPayloadFactory {
  static create(context: TokenContext, user: { id: string; email: string }) {
    if (context === 'access') {
      return { sub: user.id, email: user.email, scope: ['me:read'] };
    }

    if (context === 'refresh') {
      return { sub: user.id, type: 'refresh' };
    }

    return { sub: user.id, service: 'internal-job' };
  }
}
```

### 4.3 Builder Pattern
Use `AuthSessionBuilder` para construir resposta de sessão de forma legível:
- `withAccessToken(...)`
- `withRefreshToken(...)`
- `withExpiresIn(...)`
- `build()`

Exemplo:
```ts
class AuthSessionBuilder {
  private data = {
    accessToken: '',
    refreshToken: '',
    expiresIn: 900,
    tokenType: 'Bearer',
  };

  withAccessToken(token: string) {
    this.data.accessToken = token;
    return this;
  }

  withRefreshToken(token: string) {
    this.data.refreshToken = token;
    return this;
  }

  withExpiresIn(seconds: number) {
    this.data.expiresIn = seconds;
    return this;
  }

  build() {
    return this.data;
  }
}
```

### 4.4 Outros padrões úteis
- **Strategy** para múltiplas estratégias de autenticação (JWT local, API key)
- **Adapter** para trocar Redis provider sem impacto no domínio
- **Repository** para isolar Drizzle ORM

Exemplos:

**Strategy**
```ts
interface AuthStrategy {
  validate(input: unknown): Promise<{ userId: string }>;
}

class JwtAuthStrategy implements AuthStrategy {
  async validate(token: string) {
    return { userId: 'from-jwt' };
  }
}

class ApiKeyAuthStrategy implements AuthStrategy {
  async validate(apiKey: string) {
    return { userId: 'from-api-key' };
  }
}
```

**Adapter**
```ts
interface CacheService {
  get<T>(key: string): Promise<T | null>;
  set<T>(key: string, value: T, ttlSec?: number): Promise<void>;
}

class RedisCacheAdapter implements CacheService {
  constructor(private readonly redis: RedisClient) {}

  async get<T>(key: string): Promise<T | null> {
    const raw = await this.redis.get(key);
    return raw ? (JSON.parse(raw) as T) : null;
  }

  async set<T>(key: string, value: T, ttlSec = 60): Promise<void> {
    await this.redis.set(key, JSON.stringify(value), 'EX', ttlSec);
  }
}
```

**Repository**
```ts
interface UserRepository {
  findByEmail(email: string): Promise<User | null>;
  create(data: CreateUserInput): Promise<User>;
}

class DrizzleUserRepository implements UserRepository {
  constructor(private readonly db: DrizzleDb) {}

  async findByEmail(email: string) {
    return this.db.query.users.findFirst({ where: (u, { eq }) => eq(u.email, email) });
  }

  async create(data: CreateUserInput) {
    const [user] = await this.db.insert(users).values(data).returning();
    return user;
  }
}
```

---

## 5) Contratos de API sugeridos

### `POST /auth/register`
Request:
```json
{
  "name": "Maria",
  "email": "maria@exemplo.com",
  "password": "Senha@123"
}
```
Response `201`:
```json
{
  "id": "uuid",
  "name": "Maria",
  "email": "maria@exemplo.com",
  "createdAt": "2026-01-01T12:00:00.000Z"
}
```

### `POST /auth/login`
Request:
```json
{
  "email": "maria@exemplo.com",
  "password": "Senha@123"
}
```
Response `200`:
```json
{
  "accessToken": "...",
  "refreshToken": "...",
  "expiresIn": 900,
  "tokenType": "Bearer"
}
```

### `GET /auth/me`
Header:
```txt
Authorization: Bearer <accessToken>
```
Response `200`:
```json
{
  "id": "uuid",
  "name": "Maria",
  "email": "maria@exemplo.com"
}
```

### `POST /auth/refresh`
Request:
```json
{
  "refreshToken": "..."
}
```
Response `200`:
```json
{
  "accessToken": "...",
  "refreshToken": "...",
  "expiresIn": 900,
  "tokenType": "Bearer"
}
```

---

## 6) Infraestrutura (Docker)

### Serviços sugeridos no `docker-compose`
- `api` (NestJS em Bun)
- `postgres`
- `redis`
- `pgadmin` (opcional)

### Variáveis essenciais
```env
NODE_ENV=development
PORT=3000
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/app
REDIS_URL=redis://localhost:6379
JWT_ACCESS_SECRET=...
JWT_REFRESH_SECRET=...
JWT_ACCESS_TTL=15m
JWT_REFRESH_TTL=7d
```

---

## 7) Qualidade e governança

- ESLint + Prettier + Husky + lint-staged
- Testes unitários (use cases) + e2e (auth flow)
- Conventional Commits
- Versionamento semântico
- CI com pipeline mínimo:
  - lint
  - test
  - build
  - migrate check

---

## 8) Roadmap incremental

1. Módulo Auth completo (register/login/me/refresh/logout)
2. Cache Redis e rate limit
3. Observabilidade (logs estruturados + tracing)
4. RBAC (roles/permissions)
5. Multi-tenant (se necessário)

---

## 9) Resumo executivo

Se seu objetivo é uma **base reutilizável** para novos produtos, com boa produtividade e arquitetura séria:

- mantenha **NestJS + TypeScript + Bun**
- use **Drizzle + Postgres + Redis**
- aplique **Proxy, Factory e Builder** onde agregam clareza
- estruture por módulos + camadas com SOLID

Isso te dá um boilerplate moderno, robusto e fácil de evoluir.
