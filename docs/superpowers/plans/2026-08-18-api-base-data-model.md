# API Base + Modelo de Datos — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Stand up the `social-connect-api` NestJS service with a Postgres schema (via Prisma) and CRUD endpoints for networks, X/Twitter IDs, and floating-widget config — no external social APIs yet, no embed.js yet. This is the foundation later plans build on.

**Architecture:** NestJS (Express adapter) REST API, Prisma ORM against Postgres, one module per resource (`networks`, `tweet-ids`, `widget-config`), each with controller + service + DTOs + Jest tests. A `health` endpoint for OpenShift readiness/liveness probes.

**Tech Stack:** Node.js 20, NestJS 10, Prisma 5, Postgres 16, Jest + Supertest, TypeScript.

**Spec:** `docs/superpowers/specs/2026-08-18-social-connect-central-design.md`

## Global Constraints

- One feed institucional compartido — no hay config por sitio (spec §4).
- `network_credentials` debe poder cifrarse/mapear a secrets de OpenShift más adelante — en este plan solo se modela la tabla, no se implementa cifrado (spec §8, riesgo pendiente, fuera de alcance de este plan).
- Redes soportadas: `whatsapp`, `facebook`, `instagram`, `youtube`, `x`, `linkedin` (spec §5.3).
- Todo endpoint devuelve JSON; no hay autenticación en este plan (se añade en el plan del panel admin) — pero las rutas deben vivir bajo `/api` para que sea fácil añadir un guard global después.

---

## File Structure

```
social-connect-api/
  package.json
  tsconfig.json
  nest-cli.json
  jest.config.js
  .env.example
  prisma/
    schema.prisma
  src/
    main.ts
    app.module.ts
    prisma/
      prisma.service.ts
    health/
      health.controller.ts
      health.controller.spec.ts
    networks/
      networks.module.ts
      networks.controller.ts
      networks.service.ts
      dto/
        update-network.dto.ts
      networks.service.spec.ts
      networks.controller.spec.ts
    tweet-ids/
      tweet-ids.module.ts
      tweet-ids.controller.ts
      tweet-ids.service.ts
      dto/
        create-tweet-id.dto.ts
        update-tweet-id.dto.ts
      tweet-ids.service.spec.ts
      tweet-ids.controller.spec.ts
    widget-config/
      widget-config.module.ts
      widget-config.controller.ts
      widget-config.service.ts
      dto/
        update-widget-config.dto.ts
      widget-config.service.spec.ts
      widget-config.controller.spec.ts
```

---

### Task 1: Project scaffold

**Files:**
- Create: `social-connect-api/package.json`
- Create: `social-connect-api/tsconfig.json`
- Create: `social-connect-api/nest-cli.json`
- Create: `social-connect-api/jest.config.js`
- Create: `social-connect-api/.env.example`
- Create: `social-connect-api/src/main.ts`
- Create: `social-connect-api/src/app.module.ts`

**Interfaces:**
- Produces: a running Nest app on `PORT` env var (default 3000), `AppModule` importable by later tasks.

- [ ] **Step 1: Create `package.json`**

```json
{
  "name": "social-connect-api",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "build": "nest build",
    "start": "node dist/main.js",
    "start:dev": "nest start --watch",
    "test": "jest",
    "test:watch": "jest --watch",
    "prisma:generate": "prisma generate",
    "prisma:migrate": "prisma migrate dev"
  },
  "dependencies": {
    "@nestjs/common": "^10.4.0",
    "@nestjs/core": "^10.4.0",
    "@nestjs/platform-express": "^10.4.0",
    "@prisma/client": "^5.19.0",
    "class-transformer": "^0.5.1",
    "class-validator": "^0.14.1",
    "reflect-metadata": "^0.2.2",
    "rxjs": "^7.8.1"
  },
  "devDependencies": {
    "@nestjs/cli": "^10.4.0",
    "@nestjs/testing": "^10.4.0",
    "@types/jest": "^29.5.12",
    "@types/node": "^20.14.0",
    "@types/supertest": "^6.0.2",
    "jest": "^29.7.0",
    "prisma": "^5.19.0",
    "supertest": "^7.0.0",
    "ts-jest": "^29.2.4",
    "ts-node": "^10.9.2",
    "typescript": "^5.5.4"
  }
}
```

- [ ] **Step 2: Create `tsconfig.json`**

```json
{
  "compilerOptions": {
    "module": "commonjs",
    "declaration": false,
    "removeComments": true,
    "emitDecoratorMetadata": true,
    "experimentalDecorators": true,
    "allowSyntheticDefaultImports": true,
    "target": "ES2021",
    "sourceMap": true,
    "outDir": "./dist",
    "baseUrl": "./",
    "incremental": true,
    "skipLibCheck": true,
    "strictNullChecks": true,
    "noImplicitAny": true,
    "strictBindCallApply": true,
    "forceConsistentCasingInFileNames": true
  }
}
```

- [ ] **Step 3: Create `nest-cli.json`**

```json
{
  "collection": "@nestjs/schematics",
  "sourceRoot": "src"
}
```

- [ ] **Step 4: Create `jest.config.js`**

```js
module.exports = {
  moduleFileExtensions: ['js', 'json', 'ts'],
  rootDir: 'src',
  testRegex: '.*\\.spec\\.ts$',
  transform: { '^.+\\.(t|j)s$': 'ts-jest' },
  collectCoverageFrom: ['**/*.(t|j)s'],
  coverageDirectory: '../coverage',
  testEnvironment: 'node',
};
```

- [ ] **Step 5: Create `.env.example`**

```
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/social_connect?schema=public"
PORT=3000
```

- [ ] **Step 6: Create `src/app.module.ts`**

```ts
import { Module } from '@nestjs/common';
import { HealthController } from './health/health.controller';

@Module({
  imports: [],
  controllers: [HealthController],
})
export class AppModule {}
```

- [ ] **Step 7: Create `src/main.ts`**

```ts
import { NestFactory } from '@nestjs/core';
import { ValidationPipe } from '@nestjs/common';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.setGlobalPrefix('api');
  app.useGlobalPipes(new ValidationPipe({ whitelist: true, transform: true }));
  await app.listen(process.env.PORT ?? 3000);
}
bootstrap();
```

- [ ] **Step 8: Install dependencies**

Run (inside `social-connect-api/`): `npm install`
Expected: installs without error, creates `package-lock.json`.

- [ ] **Step 9: Commit**

```bash
git add social-connect-api/package.json social-connect-api/tsconfig.json social-connect-api/nest-cli.json social-connect-api/jest.config.js social-connect-api/.env.example social-connect-api/src/main.ts social-connect-api/src/app.module.ts social-connect-api/package-lock.json
git commit -m "chore: scaffold social-connect-api NestJS project"
```

---

### Task 2: Health endpoint (first test, proves the scaffold works)

**Files:**
- Create: `social-connect-api/src/health/health.controller.ts`
- Test: `social-connect-api/src/health/health.controller.spec.ts`
- Modify: `social-connect-api/src/app.module.ts` (already wired in Task 1, no change needed here)

**Interfaces:**
- Consumes: nothing.
- Produces: `GET /api/health` → `{ status: 'ok' }`, reusable pattern for later controllers.

- [ ] **Step 1: Write the failing test**

```ts
// social-connect-api/src/health/health.controller.spec.ts
import { Test } from '@nestjs/testing';
import { HealthController } from './health.controller';

describe('HealthController', () => {
  let controller: HealthController;

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      controllers: [HealthController],
    }).compile();
    controller = module.get(HealthController);
  });

  it('returns status ok', () => {
    expect(controller.check()).toEqual({ status: 'ok' });
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd social-connect-api && npx jest health.controller.spec.ts`
Expected: FAIL — `Cannot find module './health.controller'`.

- [ ] **Step 3: Write minimal implementation**

```ts
// social-connect-api/src/health/health.controller.ts
import { Controller, Get } from '@nestjs/common';

@Controller('health')
export class HealthController {
  check() {
    return { status: 'ok' };
  }
}
```

Add the `@Get()` decorator on the method used by the route:

```ts
import { Controller, Get } from '@nestjs/common';

@Controller('health')
export class HealthController {
  @Get()
  check() {
    return { status: 'ok' };
  }
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `cd social-connect-api && npx jest health.controller.spec.ts`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add social-connect-api/src/health
git commit -m "feat: add health endpoint"
```

---

### Task 3: Prisma schema + Postgres models

**Files:**
- Create: `social-connect-api/prisma/schema.prisma`
- Create: `social-connect-api/src/prisma/prisma.service.ts`

**Interfaces:**
- Produces: Prisma models `Network`, `NetworkCredential`, `TweetId`, `CachedPost`, `FloatingWidgetConfig`, `AdminUser`; `PrismaService` injectable in any module via `PrismaModule`/direct import.

- [ ] **Step 1: Create `prisma/schema.prisma`**

```prisma
// social-connect-api/prisma/schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

enum NetworkName {
  whatsapp
  facebook
  instagram
  youtube
  x
  linkedin
}

model Network {
  id            String   @id @default(uuid())
  name          NetworkName @unique
  enabled       Boolean  @default(false)
  lastSyncedAt  DateTime? @map("last_synced_at")
  createdAt     DateTime @default(now()) @map("created_at")
  updatedAt     DateTime @updatedAt @map("updated_at")

  @@map("networks")
}

model NetworkCredential {
  id          String   @id @default(uuid())
  network     NetworkName @unique
  data        Json
  createdAt   DateTime @default(now()) @map("created_at")
  updatedAt   DateTime @updatedAt @map("updated_at")

  @@map("network_credentials")
}

model TweetId {
  id        String   @id @default(uuid())
  tweetId   String   @map("tweet_id")
  active    Boolean  @default(true)
  position  Int      @default(0)
  createdAt DateTime @default(now()) @map("created_at")

  @@map("tweet_ids")
}

model CachedPost {
  id         String   @id @default(uuid())
  network    NetworkName
  postId     String   @map("post_id")
  html       String
  active     Boolean  @default(true)
  fetchedAt  DateTime @default(now()) @map("fetched_at")

  @@unique([network, postId])
  @@map("cached_posts")
}

model FloatingWidgetConfig {
  id            String   @id @default(uuid())
  activeNetworks NetworkName[] @map("active_networks")
  position      String   @default("bottom-right")
  buttonColor   String   @default("#C9A227") @map("button_color")
  links         Json
  updatedAt     DateTime @updatedAt @map("updated_at")

  @@map("floating_widget_config")
}

model AdminUser {
  id           String   @id @default(uuid())
  email        String   @unique
  passwordHash String   @map("password_hash")
  createdAt    DateTime @default(now()) @map("created_at")

  @@map("admin_users")
}
```

- [ ] **Step 2: Create `src/prisma/prisma.service.ts`**

```ts
import { Injectable, OnModuleInit, OnModuleDestroy } from '@nestjs/common';
import { PrismaClient } from '@prisma/client';

@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit, OnModuleDestroy {
  async onModuleInit() {
    await this.$connect();
  }

  async onModuleDestroy() {
    await this.$disconnect();
  }
}
```

- [ ] **Step 3: Generate Prisma client**

Run: `cd social-connect-api && npx prisma generate`
Expected: "Generated Prisma Client" success message, no errors.

- [ ] **Step 4: Commit**

```bash
git add social-connect-api/prisma social-connect-api/src/prisma
git commit -m "feat: add Prisma schema and PrismaService"
```

---

### Task 4: Networks module (list + toggle enabled)

**Files:**
- Create: `social-connect-api/src/networks/networks.module.ts`
- Create: `social-connect-api/src/networks/networks.service.ts`
- Create: `social-connect-api/src/networks/networks.controller.ts`
- Create: `social-connect-api/src/networks/dto/update-network.dto.ts`
- Test: `social-connect-api/src/networks/networks.service.spec.ts`
- Test: `social-connect-api/src/networks/networks.controller.spec.ts`
- Modify: `social-connect-api/src/app.module.ts`

**Interfaces:**
- Consumes: `PrismaService` (Task 3).
- Produces: `NetworksService.findAll(): Promise<Network[]>`, `NetworksService.update(name: NetworkName, dto: UpdateNetworkDto): Promise<Network>`. Routes: `GET /api/networks`, `PATCH /api/networks/:name`.

- [ ] **Step 1: Write the failing service test**

```ts
// social-connect-api/src/networks/networks.service.spec.ts
import { Test } from '@nestjs/testing';
import { NetworksService } from './networks.service';
import { PrismaService } from '../prisma/prisma.service';

describe('NetworksService', () => {
  let service: NetworksService;
  const prismaMock = {
    network: {
      findMany: jest.fn(),
      update: jest.fn(),
    },
  };

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      providers: [
        NetworksService,
        { provide: PrismaService, useValue: prismaMock },
      ],
    }).compile();
    service = module.get(NetworksService);
    jest.clearAllMocks();
  });

  it('findAll returns all networks from prisma', async () => {
    prismaMock.network.findMany.mockResolvedValue([{ name: 'x', enabled: true }]);
    const result = await service.findAll();
    expect(result).toEqual([{ name: 'x', enabled: true }]);
    expect(prismaMock.network.findMany).toHaveBeenCalled();
  });

  it('update toggles enabled for a network', async () => {
    prismaMock.network.update.mockResolvedValue({ name: 'facebook', enabled: true });
    const result = await service.update('facebook' as any, { enabled: true });
    expect(prismaMock.network.update).toHaveBeenCalledWith({
      where: { name: 'facebook' },
      data: { enabled: true },
    });
    expect(result).toEqual({ name: 'facebook', enabled: true });
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd social-connect-api && npx jest networks.service.spec.ts`
Expected: FAIL — `Cannot find module './networks.service'`.

- [ ] **Step 3: Write `dto/update-network.dto.ts`**

```ts
import { IsBoolean } from 'class-validator';

export class UpdateNetworkDto {
  @IsBoolean()
  enabled!: boolean;
}
```

- [ ] **Step 4: Write `networks.service.ts`**

```ts
import { Injectable } from '@nestjs/common';
import { NetworkName } from '@prisma/client';
import { PrismaService } from '../prisma/prisma.service';
import { UpdateNetworkDto } from './dto/update-network.dto';

@Injectable()
export class NetworksService {
  constructor(private readonly prisma: PrismaService) {}

  findAll() {
    return this.prisma.network.findMany();
  }

  update(name: NetworkName, dto: UpdateNetworkDto) {
    return this.prisma.network.update({
      where: { name },
      data: { enabled: dto.enabled },
    });
  }
}
```

- [ ] **Step 5: Run test to verify it passes**

Run: `cd social-connect-api && npx jest networks.service.spec.ts`
Expected: PASS

- [ ] **Step 6: Write the failing controller test**

```ts
// social-connect-api/src/networks/networks.controller.spec.ts
import { Test } from '@nestjs/testing';
import { NetworksController } from './networks.controller';
import { NetworksService } from './networks.service';

describe('NetworksController', () => {
  let controller: NetworksController;
  const serviceMock = { findAll: jest.fn(), update: jest.fn() };

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      controllers: [NetworksController],
      providers: [{ provide: NetworksService, useValue: serviceMock }],
    }).compile();
    controller = module.get(NetworksController);
    jest.clearAllMocks();
  });

  it('GET / delegates to service.findAll', async () => {
    serviceMock.findAll.mockResolvedValue([{ name: 'x' }]);
    expect(await controller.findAll()).toEqual([{ name: 'x' }]);
  });

  it('PATCH /:name delegates to service.update', async () => {
    serviceMock.update.mockResolvedValue({ name: 'facebook', enabled: true });
    const result = await controller.update('facebook', { enabled: true });
    expect(serviceMock.update).toHaveBeenCalledWith('facebook', { enabled: true });
    expect(result).toEqual({ name: 'facebook', enabled: true });
  });
});
```

- [ ] **Step 7: Run test to verify it fails**

Run: `cd social-connect-api && npx jest networks.controller.spec.ts`
Expected: FAIL — `Cannot find module './networks.controller'`.

- [ ] **Step 8: Write `networks.controller.ts`**

```ts
import { Body, Controller, Get, Param, Patch } from '@nestjs/common';
import { NetworkName } from '@prisma/client';
import { NetworksService } from './networks.service';
import { UpdateNetworkDto } from './dto/update-network.dto';

@Controller('networks')
export class NetworksController {
  constructor(private readonly networksService: NetworksService) {}

  @Get()
  findAll() {
    return this.networksService.findAll();
  }

  @Patch(':name')
  update(@Param('name') name: NetworkName, @Body() dto: UpdateNetworkDto) {
    return this.networksService.update(name, dto);
  }
}
```

- [ ] **Step 9: Write `networks.module.ts`**

```ts
import { Module } from '@nestjs/common';
import { NetworksController } from './networks.controller';
import { NetworksService } from './networks.service';
import { PrismaService } from '../prisma/prisma.service';

@Module({
  controllers: [NetworksController],
  providers: [NetworksService, PrismaService],
})
export class NetworksModule {}
```

- [ ] **Step 10: Wire into `app.module.ts`**

```ts
import { Module } from '@nestjs/common';
import { HealthController } from './health/health.controller';
import { NetworksModule } from './networks/networks.module';

@Module({
  imports: [NetworksModule],
  controllers: [HealthController],
})
export class AppModule {}
```

- [ ] **Step 11: Run tests to verify everything passes**

Run: `cd social-connect-api && npx jest`
Expected: all suites PASS.

- [ ] **Step 12: Commit**

```bash
git add social-connect-api/src/networks social-connect-api/src/app.module.ts
git commit -m "feat: add networks module with list and toggle endpoints"
```

---

### Task 5: Tweet IDs module (CRUD)

**Files:**
- Create: `social-connect-api/src/tweet-ids/tweet-ids.module.ts`
- Create: `social-connect-api/src/tweet-ids/tweet-ids.service.ts`
- Create: `social-connect-api/src/tweet-ids/tweet-ids.controller.ts`
- Create: `social-connect-api/src/tweet-ids/dto/create-tweet-id.dto.ts`
- Create: `social-connect-api/src/tweet-ids/dto/update-tweet-id.dto.ts`
- Test: `social-connect-api/src/tweet-ids/tweet-ids.service.spec.ts`
- Test: `social-connect-api/src/tweet-ids/tweet-ids.controller.spec.ts`
- Modify: `social-connect-api/src/app.module.ts`

**Interfaces:**
- Consumes: `PrismaService` (Task 3).
- Produces: `TweetIdsService.findActive(): Promise<TweetId[]>`, `.create(dto): Promise<TweetId>`, `.update(id, dto): Promise<TweetId>`, `.remove(id): Promise<void>`. Routes: `GET /api/tweet-ids`, `POST /api/tweet-ids`, `PATCH /api/tweet-ids/:id`, `DELETE /api/tweet-ids/:id`.

- [ ] **Step 1: Write the failing service test**

```ts
// social-connect-api/src/tweet-ids/tweet-ids.service.spec.ts
import { Test } from '@nestjs/testing';
import { TweetIdsService } from './tweet-ids.service';
import { PrismaService } from '../prisma/prisma.service';

describe('TweetIdsService', () => {
  let service: TweetIdsService;
  const prismaMock = {
    tweetId: {
      findMany: jest.fn(),
      create: jest.fn(),
      update: jest.fn(),
      delete: jest.fn(),
    },
  };

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      providers: [TweetIdsService, { provide: PrismaService, useValue: prismaMock }],
    }).compile();
    service = module.get(TweetIdsService);
    jest.clearAllMocks();
  });

  it('findActive returns only active tweet ids, ordered by position', async () => {
    prismaMock.tweetId.findMany.mockResolvedValue([{ id: '1', tweetId: '123', active: true }]);
    const result = await service.findActive();
    expect(prismaMock.tweetId.findMany).toHaveBeenCalledWith({
      where: { active: true },
      orderBy: { position: 'asc' },
    });
    expect(result).toEqual([{ id: '1', tweetId: '123', active: true }]);
  });

  it('create extracts numeric id from a full tweet URL', async () => {
    prismaMock.tweetId.create.mockResolvedValue({ id: '1', tweetId: '2089789429019820491' });
    await service.create({ tweetId: 'https://x.com/MinfinGT/status/2089789429019820491', position: 0 });
    expect(prismaMock.tweetId.create).toHaveBeenCalledWith({
      data: { tweetId: '2089789429019820491', position: 0, active: true },
    });
  });

  it('remove deletes by id', async () => {
    await service.remove('1');
    expect(prismaMock.tweetId.delete).toHaveBeenCalledWith({ where: { id: '1' } });
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd social-connect-api && npx jest tweet-ids.service.spec.ts`
Expected: FAIL — `Cannot find module './tweet-ids.service'`.

- [ ] **Step 3: Write DTOs**

```ts
// social-connect-api/src/tweet-ids/dto/create-tweet-id.dto.ts
import { IsInt, IsString, Min } from 'class-validator';

export class CreateTweetIdDto {
  @IsString()
  tweetId!: string;

  @IsInt()
  @Min(0)
  position!: number;
}
```

```ts
// social-connect-api/src/tweet-ids/dto/update-tweet-id.dto.ts
import { IsBoolean, IsInt, IsOptional, Min } from 'class-validator';

export class UpdateTweetIdDto {
  @IsOptional()
  @IsBoolean()
  active?: boolean;

  @IsOptional()
  @IsInt()
  @Min(0)
  position?: number;
}
```

- [ ] **Step 4: Write `tweet-ids.service.ts`**

The plugin accepts either a full tweet URL or just the numeric ID (spec §5.3, matching current plugin behavior in the screenshot: "Pega la URL completa del tweet o solo el ID"). Extract the trailing digits.

```ts
import { Injectable } from '@nestjs/common';
import { PrismaService } from '../prisma/prisma.service';
import { CreateTweetIdDto } from './dto/create-tweet-id.dto';
import { UpdateTweetIdDto } from './dto/update-tweet-id.dto';

function extractTweetId(input: string): string {
  const match = input.match(/(\d+)\s*$/);
  return match ? match[1] : input;
}

@Injectable()
export class TweetIdsService {
  constructor(private readonly prisma: PrismaService) {}

  findActive() {
    return this.prisma.tweetId.findMany({
      where: { active: true },
      orderBy: { position: 'asc' },
    });
  }

  create(dto: CreateTweetIdDto) {
    return this.prisma.tweetId.create({
      data: {
        tweetId: extractTweetId(dto.tweetId),
        position: dto.position,
        active: true,
      },
    });
  }

  update(id: string, dto: UpdateTweetIdDto) {
    return this.prisma.tweetId.update({ where: { id }, data: dto });
  }

  async remove(id: string): Promise<void> {
    await this.prisma.tweetId.delete({ where: { id } });
  }
}
```

- [ ] **Step 5: Run test to verify it passes**

Run: `cd social-connect-api && npx jest tweet-ids.service.spec.ts`
Expected: PASS

- [ ] **Step 6: Write the failing controller test**

```ts
// social-connect-api/src/tweet-ids/tweet-ids.controller.spec.ts
import { Test } from '@nestjs/testing';
import { TweetIdsController } from './tweet-ids.controller';
import { TweetIdsService } from './tweet-ids.service';

describe('TweetIdsController', () => {
  let controller: TweetIdsController;
  const serviceMock = {
    findActive: jest.fn(),
    create: jest.fn(),
    update: jest.fn(),
    remove: jest.fn(),
  };

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      controllers: [TweetIdsController],
      providers: [{ provide: TweetIdsService, useValue: serviceMock }],
    }).compile();
    controller = module.get(TweetIdsController);
    jest.clearAllMocks();
  });

  it('GET / delegates to findActive', async () => {
    serviceMock.findActive.mockResolvedValue([]);
    expect(await controller.findAll()).toEqual([]);
  });

  it('POST / delegates to create', async () => {
    const dto = { tweetId: '123', position: 0 };
    serviceMock.create.mockResolvedValue({ id: '1', ...dto });
    expect(await controller.create(dto as any)).toEqual({ id: '1', ...dto });
    expect(serviceMock.create).toHaveBeenCalledWith(dto);
  });

  it('PATCH /:id delegates to update', async () => {
    serviceMock.update.mockResolvedValue({ id: '1', active: false });
    expect(await controller.update('1', { active: false })).toEqual({ id: '1', active: false });
    expect(serviceMock.update).toHaveBeenCalledWith('1', { active: false });
  });

  it('DELETE /:id delegates to remove', async () => {
    await controller.remove('1');
    expect(serviceMock.remove).toHaveBeenCalledWith('1');
  });
});
```

- [ ] **Step 7: Run test to verify it fails**

Run: `cd social-connect-api && npx jest tweet-ids.controller.spec.ts`
Expected: FAIL — `Cannot find module './tweet-ids.controller'`.

- [ ] **Step 8: Write `tweet-ids.controller.ts`**

```ts
import { Body, Controller, Delete, Get, Param, Patch, Post } from '@nestjs/common';
import { TweetIdsService } from './tweet-ids.service';
import { CreateTweetIdDto } from './dto/create-tweet-id.dto';
import { UpdateTweetIdDto } from './dto/update-tweet-id.dto';

@Controller('tweet-ids')
export class TweetIdsController {
  constructor(private readonly tweetIdsService: TweetIdsService) {}

  @Get()
  findAll() {
    return this.tweetIdsService.findActive();
  }

  @Post()
  create(@Body() dto: CreateTweetIdDto) {
    return this.tweetIdsService.create(dto);
  }

  @Patch(':id')
  update(@Param('id') id: string, @Body() dto: UpdateTweetIdDto) {
    return this.tweetIdsService.update(id, dto);
  }

  @Delete(':id')
  remove(@Param('id') id: string) {
    return this.tweetIdsService.remove(id);
  }
}
```

- [ ] **Step 9: Write `tweet-ids.module.ts`**

```ts
import { Module } from '@nestjs/common';
import { TweetIdsController } from './tweet-ids.controller';
import { TweetIdsService } from './tweet-ids.service';
import { PrismaService } from '../prisma/prisma.service';

@Module({
  controllers: [TweetIdsController],
  providers: [TweetIdsService, PrismaService],
})
export class TweetIdsModule {}
```

- [ ] **Step 10: Wire into `app.module.ts`**

```ts
import { Module } from '@nestjs/common';
import { HealthController } from './health/health.controller';
import { NetworksModule } from './networks/networks.module';
import { TweetIdsModule } from './tweet-ids/tweet-ids.module';

@Module({
  imports: [NetworksModule, TweetIdsModule],
  controllers: [HealthController],
})
export class AppModule {}
```

- [ ] **Step 11: Run all tests**

Run: `cd social-connect-api && npx jest`
Expected: all suites PASS.

- [ ] **Step 12: Commit**

```bash
git add social-connect-api/src/tweet-ids social-connect-api/src/app.module.ts
git commit -m "feat: add tweet-ids CRUD module"
```

---

### Task 6: Floating widget config module

**Files:**
- Create: `social-connect-api/src/widget-config/widget-config.module.ts`
- Create: `social-connect-api/src/widget-config/widget-config.service.ts`
- Create: `social-connect-api/src/widget-config/widget-config.controller.ts`
- Create: `social-connect-api/src/widget-config/dto/update-widget-config.dto.ts`
- Test: `social-connect-api/src/widget-config/widget-config.service.spec.ts`
- Test: `social-connect-api/src/widget-config/widget-config.controller.spec.ts`
- Modify: `social-connect-api/src/app.module.ts`

**Interfaces:**
- Consumes: `PrismaService` (Task 3).
- Produces: `WidgetConfigService.get(): Promise<FloatingWidgetConfig>` (creates a default row on first read if none exists), `.update(dto): Promise<FloatingWidgetConfig>`. Routes: `GET /api/widget-config`, `PUT /api/widget-config`.

- [ ] **Step 1: Write the failing service test**

```ts
// social-connect-api/src/widget-config/widget-config.service.spec.ts
import { Test } from '@nestjs/testing';
import { WidgetConfigService } from './widget-config.service';
import { PrismaService } from '../prisma/prisma.service';

describe('WidgetConfigService', () => {
  let service: WidgetConfigService;
  const prismaMock = {
    floatingWidgetConfig: {
      findFirst: jest.fn(),
      create: jest.fn(),
      update: jest.fn(),
    },
  };

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      providers: [WidgetConfigService, { provide: PrismaService, useValue: prismaMock }],
    }).compile();
    service = module.get(WidgetConfigService);
    jest.clearAllMocks();
  });

  it('get returns the existing config if present', async () => {
    prismaMock.floatingWidgetConfig.findFirst.mockResolvedValue({ id: '1', position: 'bottom-right' });
    const result = await service.get();
    expect(result).toEqual({ id: '1', position: 'bottom-right' });
    expect(prismaMock.floatingWidgetConfig.create).not.toHaveBeenCalled();
  });

  it('get creates a default config when none exists', async () => {
    prismaMock.floatingWidgetConfig.findFirst.mockResolvedValue(null);
    prismaMock.floatingWidgetConfig.create.mockResolvedValue({ id: '1', position: 'bottom-right' });
    const result = await service.get();
    expect(prismaMock.floatingWidgetConfig.create).toHaveBeenCalledWith({
      data: { activeNetworks: [], position: 'bottom-right', buttonColor: '#C9A227', links: {} },
    });
    expect(result).toEqual({ id: '1', position: 'bottom-right' });
  });

  it('update writes the given fields onto the single row', async () => {
    prismaMock.floatingWidgetConfig.findFirst.mockResolvedValue({ id: '1' });
    prismaMock.floatingWidgetConfig.update.mockResolvedValue({ id: '1', position: 'bottom-left' });
    const result = await service.update({ position: 'bottom-left' } as any);
    expect(prismaMock.floatingWidgetConfig.update).toHaveBeenCalledWith({
      where: { id: '1' },
      data: { position: 'bottom-left' },
    });
    expect(result).toEqual({ id: '1', position: 'bottom-left' });
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd social-connect-api && npx jest widget-config.service.spec.ts`
Expected: FAIL — `Cannot find module './widget-config.service'`.

- [ ] **Step 3: Write DTO**

```ts
// social-connect-api/src/widget-config/dto/update-widget-config.dto.ts
import { IsArray, IsHexColor, IsIn, IsObject, IsOptional } from 'class-validator';
import { NetworkName } from '@prisma/client';

export class UpdateWidgetConfigDto {
  @IsOptional()
  @IsArray()
  activeNetworks?: NetworkName[];

  @IsOptional()
  @IsIn(['bottom-right', 'bottom-left'])
  position?: string;

  @IsOptional()
  @IsHexColor()
  buttonColor?: string;

  @IsOptional()
  @IsObject()
  links?: Record<string, string>;
}
```

- [ ] **Step 4: Write `widget-config.service.ts`**

There is always exactly one config row (spec §5.3 models one `floating_widget_config`); `get()` lazily creates the default row so the API never 404s.

```ts
import { Injectable } from '@nestjs/common';
import { PrismaService } from '../prisma/prisma.service';
import { UpdateWidgetConfigDto } from './dto/update-widget-config.dto';

@Injectable()
export class WidgetConfigService {
  constructor(private readonly prisma: PrismaService) {}

  async get() {
    const existing = await this.prisma.floatingWidgetConfig.findFirst();
    if (existing) return existing;
    return this.prisma.floatingWidgetConfig.create({
      data: { activeNetworks: [], position: 'bottom-right', buttonColor: '#C9A227', links: {} },
    });
  }

  async update(dto: UpdateWidgetConfigDto) {
    const existing = await this.get();
    return this.prisma.floatingWidgetConfig.update({
      where: { id: existing.id },
      data: dto,
    });
  }
}
```

- [ ] **Step 5: Run test to verify it passes**

Run: `cd social-connect-api && npx jest widget-config.service.spec.ts`
Expected: PASS

- [ ] **Step 6: Write the failing controller test**

```ts
// social-connect-api/src/widget-config/widget-config.controller.spec.ts
import { Test } from '@nestjs/testing';
import { WidgetConfigController } from './widget-config.controller';
import { WidgetConfigService } from './widget-config.service';

describe('WidgetConfigController', () => {
  let controller: WidgetConfigController;
  const serviceMock = { get: jest.fn(), update: jest.fn() };

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      controllers: [WidgetConfigController],
      providers: [{ provide: WidgetConfigService, useValue: serviceMock }],
    }).compile();
    controller = module.get(WidgetConfigController);
    jest.clearAllMocks();
  });

  it('GET / delegates to service.get', async () => {
    serviceMock.get.mockResolvedValue({ position: 'bottom-right' });
    expect(await controller.get()).toEqual({ position: 'bottom-right' });
  });

  it('PUT / delegates to service.update', async () => {
    serviceMock.update.mockResolvedValue({ position: 'bottom-left' });
    expect(await controller.update({ position: 'bottom-left' } as any)).toEqual({ position: 'bottom-left' });
    expect(serviceMock.update).toHaveBeenCalledWith({ position: 'bottom-left' });
  });
});
```

- [ ] **Step 7: Run test to verify it fails**

Run: `cd social-connect-api && npx jest widget-config.controller.spec.ts`
Expected: FAIL — `Cannot find module './widget-config.controller'`.

- [ ] **Step 8: Write `widget-config.controller.ts`**

```ts
import { Body, Controller, Get, Put } from '@nestjs/common';
import { WidgetConfigService } from './widget-config.service';
import { UpdateWidgetConfigDto } from './dto/update-widget-config.dto';

@Controller('widget-config')
export class WidgetConfigController {
  constructor(private readonly widgetConfigService: WidgetConfigService) {}

  @Get()
  get() {
    return this.widgetConfigService.get();
  }

  @Put()
  update(@Body() dto: UpdateWidgetConfigDto) {
    return this.widgetConfigService.update(dto);
  }
}
```

- [ ] **Step 9: Write `widget-config.module.ts`**

```ts
import { Module } from '@nestjs/common';
import { WidgetConfigController } from './widget-config.controller';
import { WidgetConfigService } from './widget-config.service';
import { PrismaService } from '../prisma/prisma.service';

@Module({
  controllers: [WidgetConfigController],
  providers: [WidgetConfigService, PrismaService],
})
export class WidgetConfigModule {}
```

- [ ] **Step 10: Wire into `app.module.ts`**

```ts
import { Module } from '@nestjs/common';
import { HealthController } from './health/health.controller';
import { NetworksModule } from './networks/networks.module';
import { TweetIdsModule } from './tweet-ids/tweet-ids.module';
import { WidgetConfigModule } from './widget-config/widget-config.module';

@Module({
  imports: [NetworksModule, TweetIdsModule, WidgetConfigModule],
  controllers: [HealthController],
})
export class AppModule {}
```

- [ ] **Step 11: Run all tests**

Run: `cd social-connect-api && npx jest`
Expected: all suites PASS.

- [ ] **Step 12: Commit**

```bash
git add social-connect-api/src/widget-config social-connect-api/src/app.module.ts
git commit -m "feat: add floating widget config module"
```

---

### Task 7: Seed script for the 6 networks

**Files:**
- Create: `social-connect-api/prisma/seed.ts`
- Modify: `social-connect-api/package.json` (add `prisma.seed` config and `db:seed` script)

**Interfaces:**
- Consumes: Prisma models from Task 3.
- Produces: a `networks` table pre-populated with the 6 `NetworkName` values (all `enabled: false` by default) so `NetworksModule` (Task 4) has real rows to toggle.

- [ ] **Step 1: Write `prisma/seed.ts`**

```ts
import { PrismaClient, NetworkName } from '@prisma/client';

const prisma = new PrismaClient();

async function main() {
  const names = Object.values(NetworkName);
  for (const name of names) {
    await prisma.network.upsert({
      where: { name },
      update: {},
      create: { name, enabled: false },
    });
  }
}

main()
  .then(() => prisma.$disconnect())
  .catch(async (e) => {
    console.error(e);
    await prisma.$disconnect();
    process.exit(1);
  });
```

- [ ] **Step 2: Add seed config to `package.json`**

Add a top-level `"prisma"` key and a script:

```json
"prisma": {
  "seed": "ts-node prisma/seed.ts"
},
```

```json
"db:seed": "prisma db seed"
```

- [ ] **Step 3: Run migration + seed against a local Postgres**

Run: `cd social-connect-api && npx prisma migrate dev --name init && npm run db:seed`
Expected: migration applies, seed logs no errors, `networks` table has 6 rows.

- [ ] **Step 4: Commit**

```bash
git add social-connect-api/prisma/seed.ts social-connect-api/package.json social-connect-api/prisma/migrations
git commit -m "feat: seed the 6 supported networks"
```

---

## Self-Review Notes

- **Spec coverage:** `networks`, `network_credentials` (modeled, no CRUD yet — deliberately deferred to Plan 4 which owns credential handling), `tweet_ids`, `cached_posts` (modeled, populated by Plan 4's sync jobs), `floating_widget_config` all present per spec §5.3. `admin_users` modeled, auth deferred to the admin-panel plan per spec §8.
- **No placeholders:** every step has runnable code.
- **Type consistency:** `NetworkName` used consistently from `@prisma/client` across networks/tweet-ids/widget-config modules; `TweetIdsService`/`WidgetConfigService`/`NetworksService` method names match what their controllers call.
