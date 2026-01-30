# NestJS Infrastructure Specification Template

This document serves as a comprehensive specification for the infrastructure and architecture of NestJS applications. Use this as a starter template when setting up new projects.

## Table of Contents

- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Core Infrastructure](#core-infrastructure)
- [Configuration Management](#configuration-management)
- [Database Setup](#database-setup)
- [Caching Layer](#caching-layer)
- [Logging System](#logging-system)
- [Security & Validation](#security--validation)
- [API Documentation](#api-documentation)
- [Code Quality Tools](#code-quality-tools)
- [Environment Variables](#environment-variables)
- [Getting Started](#getting-started)

---

## Technology Stack

### Core Framework
- **NestJS**: ^11.0.1 (Node.js framework built on Express)
- **Node.js**: ES2022 target with NodeNext module resolution
- **TypeScript**: ^5.7.3 with strict configurations

### Database & ORM
- **MikroORM**: ^6.6.5 (TypeScript ORM for data management)
- **PostgreSQL Driver**: ^6.6.5 (@mikro-orm/postgresql)
- **Features**:
  - Auto-discovery of entities
  - Connection pooler support (PgBouncer, AWS RDS Proxy)
  - SSL configuration support
  - Migration system

### Caching
- **Redis**: IORedis ^5.9.2
- **Implementation**: Global module for distributed caching

### Logging
- **Winston**: ^3.19.0 (Production-grade logging)
- **Features**:
  - Multiple log levels (debug, info, warn, error)
  - Configurable output formats (JSON for production, pretty for development)
  - Sensitive data masking
  - Request/response logging with correlation IDs
  - Exception filtering

### Security & Validation
- **class-validator**: ^0.14.3 (DTO validation)
- **class-transformer**: ^0.5.1 (Object transformation)
- **JWT Authentication**: Custom JWT configuration
- **CORS**: Built-in NestJS CORS support

### Secret Management
- **HashiCorp Vault**: node-vault ^0.10.9 (Optional production secret management)
- **Features**:
  - KV v2 engine support
  - Fallback to .env files
  - Custom error handling

### API Documentation
- **Swagger/OpenAPI**: @nestjs/swagger ^11.2.5
- **Features**:
  - Auto-generated API documentation
  - Bearer token authentication (JWT)
  - Tag-based organization
  - Try-it-out functionality

### Code Quality
- **ESLint**: ^9.18.0 with TypeScript support
- **Prettier**: ^3.4.2 (Code formatting)
- **Husky**: ^9.1.7 (Git hooks)
- **Configuration**:
  - Pre-commit linting
  - Commit message validation
  - Automatic formatting

### Testing
- **Jest**: ^30.0.0
- **ts-jest**: ^29.2.5
- **Supertest**: ^7.0.0 (E2E testing)

---

## Project Structure

```
project-root/
├── .husky/                      # Git hooks
│   ├── commit-msg              # Commit message validation
│   └── pre-commit              # Pre-commit linting
├── src/
│   ├── main.ts                 # Application entry point
│   ├── app.module.ts           # Root application module
│   │
│   ├── config/                 # Configuration modules
│   │   ├── env.ts             # Environment variable accessor
│   │   ├── database.config.ts # Database configuration
│   │   ├── redis.config.ts    # Redis configuration
│   │   ├── logger.config.ts   # Logger configuration
│   │   └── jwt.config.ts      # JWT configuration
│   │
│   ├── database/              # Database base classes
│   │   ├── base.entity.ts    # Base entity with timestamps
│   │   └── soft-deletable.entity.ts # Soft delete support
│   │
│   ├── logger/                # Custom logging system
│   │   ├── logger.service.ts # Winston-based logger
│   │   ├── logger.module.ts  # Logger module setup
│   │   ├── logger.interceptor.ts # Request logging
│   │   └── logger.filter.ts  # Exception logging
│   │
│   ├── redis/                 # Redis caching
│   │   ├── redis.service.ts  # Redis client wrapper
│   │   └── redis.module.ts   # Redis module setup
│   │
│   ├── vault/                 # Secret management
│   │   └── vault.loader.ts   # Vault integration
│   │
│   ├── common/                # Shared utilities
│   │   ├── base-exception.dto.ts
│   │   ├── exception-type.enum.ts
│   │   └── [other shared utilities]
│   │
│   ├── core/                  # Core business modules
│   └── [feature-modules]/    # Feature-specific modules
│
├── test/                      # E2E tests
│   ├── app.e2e-spec.ts
│   └── jest-e2e.json
│
├── .env.example              # Environment variables template
├── .gitignore               # Git ignore rules
├── .prettierrc              # Prettier configuration
├── eslint.config.mjs        # ESLint configuration
├── nest-cli.json            # NestJS CLI configuration
├── package.json             # Dependencies and scripts
├── tsconfig.json            # TypeScript configuration
└── tsconfig.build.json      # Build-specific TS config
```

---

## Core Infrastructure

### 1. Application Bootstrap (`main.ts`)

```typescript
// Key features implemented:
- Custom Winston logger integration
- Global API prefix (/api)
- CORS configuration (environment-aware)
- API versioning (URI-based, default v1)
- Global validation pipes with transformations
- Swagger documentation at /docs
- Bearer token authentication (access & refresh)
- Graceful startup logging with service URLs
```

**Configuration Details:**
- **Port**: Configurable via `PORT` environment variable (default: 3000)
- **CORS**: Production uses whitelist, development allows all
- **Validation**: Whitelist enabled, non-whitelisted properties forbidden
- **Transform**: Auto-conversion of types enabled

### 2. Root Module (`app.module.ts`)

```typescript
// Module structure:
@Module({
  imports: [
    ConfigModule.forRoot({...}),        // Global configuration
    MikroOrmModule.forRootAsync({...}), // Database with PostgreSQL
    LoggerModule,                        // Global logging
    RedisModule,                         // Global caching
    [Feature Modules]                    // Business logic modules
  ]
})
```

**Features:**
- Global configuration module with Vault support
- Async database configuration with SSL and pooler support
- Auto-discovery of database entities
- Global logger and Redis modules

---

## Configuration Management

### TypeScript Configuration (`tsconfig.json`)

```json
{
  "compilerOptions": {
    "module": "nodenext",
    "moduleResolution": "nodenext",
    "resolvePackageJsonExports": true,
    "target": "ES2022",
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true,
    "strictNullChecks": true,
    "sourceMap": true,
    "declaration": true,
    "outDir": "./dist",
    "baseUrl": "./"
  }
}
```

### Configuration System

All configuration files follow this pattern:

```typescript
// Example: database.config.ts
import { registerAs } from '@nestjs/config';

export interface DatabaseConfig {
  name: string;
  host: string;
  port: number;
  username: string;
  password: string;
  useConnectionPooler: boolean;
}

export default registerAs('database', (): DatabaseConfig => ({
  name: process.env.DB_NAME || 'default_db',
  host: process.env.DB_HOST || 'localhost',
  port: parseInt(process.env.DB_PORT || '5432', 10),
  username: process.env.DB_USER || 'user',
  password: process.env.DB_PASSWORD || 'password',
  useConnectionPooler: process.env.DB_USE_CONNECTION_POOLER === 'true'
}));
```

**Configuration Modules:**
1. `database.config.ts` - Database connection settings
2. `redis.config.ts` - Redis connection settings
3. `logger.config.ts` - Logging configuration
4. `jwt.config.ts` - JWT token settings
5. `env.ts` - Environment variable accessor

---

## Database Setup

### Base Entity Classes

#### 1. BaseEntity (Timestamps)

```typescript
import { Property } from '@mikro-orm/core';

export abstract class BaseEntity {
  @Property()
  createdAt: Date = new Date();

  @Property({ onUpdate: () => new Date() })
  updatedAt: Date = new Date();
}
```

#### 2. SoftDeletableEntity (Soft Deletes)

```typescript
import { Property } from '@mikro-orm/core';
import { BaseEntity } from './base.entity';

export abstract class SoftDeletableEntity extends BaseEntity {
  @Property({ nullable: true })
  deletedAt?: Date;
}
```

### MikroORM Configuration

```typescript
// In app.module.ts
MikroOrmModule.forRootAsync({
  imports: [ConfigModule],
  useFactory: (configService: ConfigService) => {
    const dbConfig = configService.get<DatabaseConfig>('database')!;
    const useSSL = process.env.DB_SSL === 'true';

    return {
      driver: PostgreSqlDriver,
      host: dbConfig.host,
      password: dbConfig.password,
      dbName: dbConfig.name,
      user: dbConfig.username,
      port: dbConfig.port,
      discovery: { warnWhenNoEntities: false },
      autoLoadEntities: true,
      
      // Connection pooler support (PgBouncer, RDS Proxy)
      ...(dbConfig.useConnectionPooler && {
        ensureDatabase: false,
        allowGlobalContext: true,
      }),
      
      // SSL support
      ...(useSSL && {
        driverOptions: {
          connection: {
            ssl: { rejectUnauthorized: false }
          }
        }
      })
    };
  },
  inject: [ConfigService]
})
```

**Features:**
- Auto-discovery of entities
- Connection pooler compatibility
- SSL/TLS support
- Environment-based configuration

---

## Caching Layer

### Redis Module Setup

```typescript
// redis.module.ts
import { Module, Global } from '@nestjs/common';
import { RedisService } from './redis.service';

@Global()
@Module({
  providers: [RedisService],
  exports: [RedisService],
})
export class RedisModule {}
```

### Redis Service Implementation

The `RedisService` wraps IORedis and provides:
- Connection management
- Automatic reconnection
- Configuration from ConfigService
- Error handling
- Common caching operations

**Redis Configuration:**
```typescript
export interface RedisConfig {
  HOST: string;
  PORT: number;
  USER: string;
  PASSWORD: string;
}
```

---

## Logging System

### Logger Module Structure

```typescript
@Global()
@Module({
  providers: [
    CustomLoggerService,                    // Winston-based logger
    { provide: APP_INTERCEPTOR, useClass: LoggerInterceptor },  // Request logging
    { provide: APP_FILTER, useClass: LoggerExceptionFilter },   // Exception logging
  ],
  exports: [CustomLoggerService],
})
export class LoggerModule {}
```

### Logger Features

1. **CustomLoggerService** (Winston-based)
   - Multiple log levels (debug, info, warn, error)
   - Configurable formats (JSON for production, pretty for development)
   - Sensitive data masking (passwords, tokens, secrets)
   - Correlation ID support

2. **LoggerInterceptor**
   - Automatic request/response logging
   - Timing information
   - Path exclusion support (health checks)
   - Correlation ID injection

3. **LoggerExceptionFilter**
   - Automatic exception logging
   - Stack trace capture
   - Error context preservation

### Logger Configuration

```typescript
export interface LoggerConfig {
  level: string;                    // debug, info, warn, error
  format: 'json' | 'pretty';       // Output format
  sensitiveFields: string[];        // Fields to mask
  errorLogExchange: string;         // RabbitMQ exchange (optional)
  excludePaths: string[];           // Paths to skip logging
}
```

**Default Sensitive Fields:**
- password
- refreshToken
- accessToken
- apiKey
- secret
- token

---

## Exception Handling System

### Exception Architecture

The project implements a comprehensive, standardized exception handling system with consistent error responses, type classification, and Swagger documentation support.

### Exception Type Classification

```typescript
// exception-type.enum.ts
export enum ExceptionTypeEnum {
  BAD_REQUEST = 'BAD_REQUEST',
  NOT_FOUND = 'NOT_FOUND',
  VALIDATION = 'VALIDATION',
  INCORRECT_ID = 'INCORRECT_ID',
  FOREIGN_KEY_VIOLATION = 'FOREIGN_KEY_VIOLATION',
  UNIQUE_VIOLATION = 'UNIQUE_VIOLATION',
  NOT_NULL_VIOLATION = 'NOT_NULL_VIOLATION',
  INTERNAL_SERVER_ERROR = 'INTERNAL_SERVER_ERROR',
  UNAUTHORIZED = 'UNAUTHORIZED',
  FORBIDDEN = 'FORBIDDEN',
  CONFLICT = 'CONFLICT',
  UNPROCESSABLE_ENTITY = 'UNPROCESSABLE_ENTITY',
}
```

**Exception Types:**
- **BAD_REQUEST**: Invalid request data
- **NOT_FOUND**: Resource not found
- **VALIDATION**: DTO validation failures
- **INCORRECT_ID**: Invalid ID format (e.g., HashID)
- **FOREIGN_KEY_VIOLATION**: Database foreign key constraint violation
- **UNIQUE_VIOLATION**: Database unique constraint violation
- **NOT_NULL_VIOLATION**: Database not-null constraint violation
- **INTERNAL_SERVER_ERROR**: Server-side errors
- **UNAUTHORIZED**: Authentication required
- **FORBIDDEN**: Insufficient permissions
- **CONFLICT**: Resource conflict
- **UNPROCESSABLE_ENTITY**: Request understood but cannot be processed

### Base Exception DTO

```typescript
// base-exception.dto.ts
import { HttpStatus } from '@nestjs/common';
import { ExceptionTypeEnum } from './exception-type.enum';
import { GetEnumByValue } from './get-enum-by-value';

export class BaseExceptionDto {
  status: number;          // HTTP status code
  message: string;         // Human-readable error message
  code: string;           // HTTP status code name (e.g., 'BAD_REQUEST')
  target: string[];       // Fields/properties that caused the error
  timestamp: Date;        // Error occurrence timestamp
  type: ExceptionTypeEnum; // Exception type classification
  detail: string;         // Detailed error description

  private constructor(
    columns: string[],
    status: number,
    type: ExceptionTypeEnum,
    detail: string,
  ) {
    this.code = GetEnumByValue(status, HttpStatus) || 'UNKNOWN';
    this.status = status;
    this.target = columns.filter((col: string) => col.trim() !== '');
    this.timestamp = new Date();
    this.type = type;
    
    // Generate human-readable message
    const errorName: string =
      this.code?.replace(/_/g, ' ')?.toLowerCase() ?? 'unknown';
    this.message =
      this.target.length > 0
        ? `${errorName} error(s) in ${this.target.join(', ')}`
        : `${errorName} error(s)`;
    this.detail = detail;
  }

  static CreateBaseException(
    columns: string[],
    status: number,
    type: ExceptionTypeEnum,
    detail = '',
  ): BaseExceptionDto {
    return new BaseExceptionDto(columns, status, type, detail);
  }
}
```

**Response Structure:**
```json
{
  "status": 400,
  "message": "bad request error(s) in email, password",
  "code": "BAD_REQUEST",
  "target": ["email", "password"],
  "timestamp": "2026-01-30T10:30:00.000Z",
  "type": "VALIDATION",
  "detail": "Email must be valid format and password must be at least 8 characters"
}
```

### Base Exception Response DTO (Swagger)

```typescript
// base-exception-response.dto.ts
import { ApiProperty } from '@nestjs/swagger';
import { ExceptionTypeEnum } from './exception-type.enum';

export class BaseExceptionResponseDto {
  @ApiProperty({ name: 'status', type: Number })
  status: number;

  @ApiProperty({ name: 'message', type: String })
  message: string;

  @ApiProperty({ name: 'code', type: String })
  code: string;

  @ApiProperty({ name: 'target', type: [String] })
  target: string[];

  @ApiProperty({ name: 'timestamp', type: Date })
  timestamp: Date;

  @ApiProperty({
    name: 'type',
    enum: ExceptionTypeEnum,
    enumName: 'ExceptionTypeEnum',
  })
  type: ExceptionTypeEnum;

  @ApiProperty({ name: 'detail', type: String })
  detail: string;
}
```

### Custom Exception Classes

#### 1. CustomBadRequestException

```typescript
// custom-bad-request.exception.ts
import { HttpException, HttpStatus } from '@nestjs/common';
import { ExceptionTypeEnum } from './exception-type.enum';
import { BaseExceptionDto } from './base-exception.dto';

export class CustomBadRequestException extends HttpException {
  constructor(fields: string[], type: ExceptionTypeEnum, detail = '') {
    const baseExceptionDto: BaseExceptionDto =
      BaseExceptionDto.CreateBaseException(
        fields,
        HttpStatus.BAD_REQUEST,
        type,
        detail,
      );
    super(baseExceptionDto, HttpStatus.BAD_REQUEST);
  }
}
```

**Usage Example:**
```typescript
// In service or controller
throw new CustomBadRequestException(
  ['email'],
  ExceptionTypeEnum.VALIDATION,
  'Email format is invalid'
);

// Response:
{
  "status": 400,
  "message": "bad request error(s) in email",
  "code": "BAD_REQUEST",
  "target": ["email"],
  "timestamp": "2026-01-30T10:30:00.000Z",
  "type": "VALIDATION",
  "detail": "Email format is invalid"
}
```

#### 2. DatabaseOperationException

```typescript
// database-operation.exception.ts
import { HttpException, HttpStatus, Logger } from '@nestjs/common';
import { ExceptionTypeEnum } from './exception-type.enum';
import { BaseExceptionDto } from './base-exception.dto';

export class DatabaseOperationException extends HttpException {
  private readonly logger: Logger = new Logger(DatabaseOperationException.name);

  constructor(error: Error, methodName: string) {
    const baseExceptionDto: BaseExceptionDto =
      BaseExceptionDto.CreateBaseException(
        [],
        HttpStatus.INTERNAL_SERVER_ERROR,
        ExceptionTypeEnum.INTERNAL_SERVER_ERROR,
        error.message,
      );

    super(baseExceptionDto, HttpStatus.INTERNAL_SERVER_ERROR);

    this.logger.error(
      `Database operation ${methodName} failed: ${error.message}`,
      error.stack,
    );
  }
}
```

**Usage Example:**
```typescript
// In service with try-catch
try {
  await this.userRepository.persistAndFlush(user);
} catch (error) {
  throw new DatabaseOperationException(error, 'createUser');
}
```

### Swagger Exception Documentation Decorator

```typescript
// api-custom-exception-response.decorator.ts
import { applyDecorators, Type } from '@nestjs/common';
import { ApiExtraModels, ApiResponse, getSchemaPath } from '@nestjs/swagger';
import { BaseExceptionResponseDto } from './base-exception-response.dto';

/**
 * Swagger decorator for custom exception responses
 * @param statusCode HTTP status code
 * @param description Description of the error scenario
 * @param exampleDto Optional specific exception DTO for examples
 */
export const ApiCustomExceptionResponse = (
  statusCode: number,
  description: string,
  exampleDto?: Type<any>,
) => {
  const decorators = [
    ApiExtraModels(BaseExceptionResponseDto),
    ApiResponse({
      status: statusCode,
      description,
      schema: {
        $ref: getSchemaPath(BaseExceptionResponseDto),
      },
    }),
  ];

  if (exampleDto) {
    decorators.unshift(ApiExtraModels(exampleDto));
  }

  return applyDecorators(...decorators);
};
```

**Usage in Controllers:**
```typescript
@Controller('users')
export class UsersController {
  @Post()
  @ApiCustomExceptionResponse(400, 'Invalid user data')
  @ApiCustomExceptionResponse(409, 'Email already exists')
  @ApiCustomExceptionResponse(500, 'Database operation failed')
  async createUser(@Body() createUserDto: CreateUserDto) {
    // Implementation
  }
}
```

### Utility Function: GetEnumByValue

```typescript
// get-enum-by-value.ts
/**
 * Utility function to get enum key by its value
 */
export function GetEnumByValue<T extends Record<string, string | number>>(
  value: string | number,
  enumObj: T,
): string | undefined {
  const keys = Object.keys(enumObj) as Array<keyof T>;
  const key = keys.find((k) => enumObj[k] === value);
  return key as string | undefined;
}
```

### Exception Handling Patterns

#### 1. Validation Errors

```typescript
// Throw validation error
throw new CustomBadRequestException(
  ['email', 'password'],
  ExceptionTypeEnum.VALIDATION,
  'Email must be valid and password must be at least 8 characters'
);
```

#### 2. Not Found Errors

```typescript
// Create a NotFoundExeption class
export class NotFoundException extends HttpException {
  constructor(resource: string, identifier: string | number) {
    const baseExceptionDto = BaseExceptionDto.CreateBaseException(
      [identifier.toString()],
      HttpStatus.NOT_FOUND,
      ExceptionTypeEnum.NOT_FOUND,
      `${resource} with identifier ${identifier} not found`
    );
    super(baseExceptionDto, HttpStatus.NOT_FOUND);
  }
}

// Usage
throw new NotFoundException('User', userId);
```

#### 3. Database Constraint Violations

```typescript
// Catch database errors and classify them
try {
  await this.userRepository.persistAndFlush(user);
} catch (error) {
  if (error.code === '23505') { // PostgreSQL unique violation
    throw new CustomBadRequestException(
      ['email'],
      ExceptionTypeEnum.UNIQUE_VIOLATION,
      'Email already exists'
    );
  }
  
  if (error.code === '23503') { // Foreign key violation
    throw new CustomBadRequestException(
      ['userId'],
      ExceptionTypeEnum.FOREIGN_KEY_VIOLATION,
      'Referenced user does not exist'
    );
  }
  
  if (error.code === '23502') { // Not null violation
    throw new CustomBadRequestException(
      [error.column],
      ExceptionTypeEnum.NOT_NULL_VIOLATION,
      `${error.column} cannot be null`
    );
  }
  
  throw new DatabaseOperationException(error, 'createUser');
}
```

#### 4. Unauthorized/Forbidden

```typescript
// Unauthorized - no authentication
export class UnauthorizedException extends HttpException {
  constructor(detail = 'Authentication required') {
    const baseExceptionDto = BaseExceptionDto.CreateBaseException(
      [],
      HttpStatus.UNAUTHORIZED,
      ExceptionTypeEnum.UNAUTHORIZED,
      detail
    );
    super(baseExceptionDto, HttpStatus.UNAUTHORIZED);
  }
}

// Forbidden - insufficient permissions
export class ForbiddenException extends HttpException {
  constructor(resource: string) {
    const baseExceptionDto = BaseExceptionDto.CreateBaseException(
      [],
      HttpStatus.FORBIDDEN,
      ExceptionTypeEnum.FORBIDDEN,
      `You do not have permission to access ${resource}`
    );
    super(baseExceptionDto, HttpStatus.FORBIDDEN);
  }
}
```

### Exception Filter Integration

The exception handling system integrates with the Logger module's `LoggerExceptionFilter`:

```typescript
// logger.filter.ts (simplified)
@Catch()
export class LoggerExceptionFilter implements ExceptionFilter {
  constructor(private readonly logger: CustomLoggerService) {}

  catch(exception: unknown, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse();
    const request = ctx.getRequest();

    let status = HttpStatus.INTERNAL_SERVER_ERROR;
    let exceptionResponse: any;

    if (exception instanceof HttpException) {
      status = exception.getStatus();
      exceptionResponse = exception.getResponse();
    }

    // Log the exception
    this.logger.error(
      `Exception caught: ${exception}`,
      exception instanceof Error ? exception.stack : undefined,
      {
        path: request.url,
        method: request.method,
        statusCode: status,
        correlationId: request.correlationId,
      }
    );

    // Return standardized response
    response.status(status).json(exceptionResponse);
  }
}
```

### Best Practices for Exception Handling

1. **Always Use Typed Exceptions**
   - Use specific ExceptionTypeEnum values
   - Provide meaningful detail messages
   - Specify target fields when applicable

2. **Database Error Mapping**
   - Catch database errors and map to appropriate exception types
   - Never expose raw database errors to clients
   - Log original error details for debugging

3. **Swagger Documentation**
   - Document all possible exception responses
   - Use `@ApiCustomExceptionResponse` decorator
   - Provide clear descriptions

4. **Consistent Error Structure**
   - Always use BaseExceptionDto factory method
   - Include timestamp for debugging
   - Specify target fields for validation errors

5. **Logging**
   - Log all exceptions with context
   - Include correlation IDs for tracing
   - Log stack traces for server errors

6. **Client-Friendly Messages**
   - Provide actionable error messages
   - Don't expose sensitive information
   - Use human-readable language

### Example: Complete CRUD Error Handling

```typescript
@Injectable()
export class UsersService {
  constructor(
    @InjectRepository(User)
    private readonly userRepository: EntityRepository<User>,
    private readonly logger: CustomLoggerService,
  ) {}

  async create(createUserDto: CreateUserDto): Promise<User> {
    try {
      const user = this.userRepository.create(createUserDto);
      await this.userRepository.persistAndFlush(user);
      return user;
    } catch (error) {
      // Handle unique constraint violation
      if (error.code === '23505') {
        throw new CustomBadRequestException(
          ['email'],
          ExceptionTypeEnum.UNIQUE_VIOLATION,
          'Email already registered'
        );
      }
      
      // Handle any other database errors
      throw new DatabaseOperationException(error, 'createUser');
    }
  }

  async findOne(id: number): Promise<User> {
    const user = await this.userRepository.findOne({ id });
    
    if (!user) {
      throw new NotFoundException('User', id);
    }
    
    return user;
  }

  async update(id: number, updateUserDto: UpdateUserDto): Promise<User> {
    const user = await this.findOne(id); // Throws NotFoundException if not found
    
    try {
      this.userRepository.assign(user, updateUserDto);
      await this.userRepository.flush();
      return user;
    } catch (error) {
      if (error.code === '23505') {
        throw new CustomBadRequestException(
          ['email'],
          ExceptionTypeEnum.UNIQUE_VIOLATION,
          'Email already in use'
        );
      }
      
      throw new DatabaseOperationException(error, 'updateUser');
    }
  }

  async remove(id: number): Promise<void> {
    const user = await this.findOne(id);
    
    try {
      await this.userRepository.removeAndFlush(user);
    } catch (error) {
      if (error.code === '23503') {
        throw new CustomBadRequestException(
          ['userId'],
          ExceptionTypeEnum.FOREIGN_KEY_VIOLATION,
          'Cannot delete user with associated records'
        );
      }
      
      throw new DatabaseOperationException(error, 'removeUser');
    }
  }
}
```

---

## Security & Validation

### Global Validation Pipeline

```typescript
// In main.ts
app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true,                    // Strip non-decorated properties
    forbidNonWhitelisted: true,         // Throw error on unknown properties
    transform: true,                     // Auto-transform to DTO instances
    transformOptions: {
      enableImplicitConversion: true,   // Auto-convert types
    },
  })
);
```

### DTO Pattern

```typescript
import { IsString, IsEmail, MinLength, MaxLength } from 'class-validator';
import { ApiProperty } from '@nestjs/swagger';

export class CreateUserDto {
  @ApiProperty({ example: 'john@example.com' })
  @IsEmail()
  email: string;

  @ApiProperty({ minLength: 8, maxLength: 128 })
  @IsString()
  @MinLength(8)
  @MaxLength(128)
  password: string;
}
```

### JWT Configuration

```typescript
export interface JwtConfig {
  accessTokenSecret: string;
  accessTokenExpiresIn: string;     // e.g., '15m', '1h'
  refreshTokenSecret: string;
  refreshTokenExpiresIn: string;    // e.g., '7d', '30d'
}
```

### CORS Configuration

```typescript
app.enableCors({
  origin: process.env.NODE_ENV === 'production'
    ? process.env.CORS_ORIGINS?.split(',') || []
    : true,
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE', 'OPTIONS'],
  allowedHeaders: ['Content-Type', 'Authorization', 'x-correlation-id'],
});
```

---

## API Documentation

### Swagger Setup

```typescript
const config = new DocumentBuilder()
  .setTitle('API Title')
  .setDescription('API Description')
  .setVersion('1.0')
  .addTag('feature', 'Feature operations')
  .addBearerAuth(
    {
      type: 'http',
      scheme: 'bearer',
      bearerFormat: 'JWT',
      name: 'JWT',
      description: 'Enter JWT access token',
      in: 'header',
    },
    'access-token',
  )
  .addBearerAuth(
    {
      type: 'http',
      scheme: 'bearer',
      bearerFormat: 'JWT',
      name: 'JWT',
      description: 'Enter JWT refresh token',
      in: 'header',
    },
    'refresh-token',
  )
  .build();

const document = SwaggerModule.createDocument(app, config);
SwaggerModule.setup('docs', app, document, {
  swaggerOptions: {
    persistAuthorization: true,
    docExpansion: 'none',
  },
});
```

**Access Documentation:**
- URL: `http://localhost:PORT/docs`
- Features: Auto-generated, interactive, supports authentication

---

## Code Quality Tools

### ESLint Configuration (`eslint.config.mjs`)

```javascript
export default tseslint.config(
  { ignores: ['dist/**', 'node_modules/**', 'coverage/**'] },
  eslint.configs.recommended,
  ...tseslint.configs.recommendedTypeChecked,
  eslintPluginPrettierRecommended,
  {
    rules: {
      '@typescript-eslint/no-unused-vars': ['error', {
        argsIgnorePattern: '^_',
        varsIgnorePattern: '^_',
        caughtErrorsIgnorePattern: '^_',
      }],
      '@typescript-eslint/no-floating-promises': 'warn',
      'no-console': ['warn', { allow: ['warn', 'error'] }],
      'prefer-const': 'error',
      'no-var': 'error',
      'eqeqeq': ['error', 'always'],
      'curly': ['error', 'all'],
    }
  }
);
```

### Prettier Configuration (`.prettierrc`)

```json
{
  "singleQuote": true,
  "trailingComma": "all",
  "semi": true,
  "tabWidth": 2,
  "printWidth": 80,
  "useTabs": false,
  "endOfLine": "lf",
  "arrowParens": "always",
  "bracketSpacing": true,
  "proseWrap": "preserve"
}
```

### Git Hooks (Husky)

**Pre-commit Hook:**
```bash
#!/usr/bin/env sh
npm run lint
```

**Commit Message Hook:**
- Validates commit message format
- Enforces conventional commits (optional)

### NPM Scripts

```json
{
  "scripts": {
    "build": "nest build",
    "format": "prettier --write \"src/**/*.ts\" \"test/**/*.ts\"",
    "start": "nest start",
    "start:dev": "nest start --watch",
    "start:debug": "nest start --debug --watch",
    "start:prod": "node dist/main",
    "lint": "eslint \"{src,apps,libs,test}/**/*.ts\" --fix",
    "test": "jest",
    "test:watch": "jest --watch",
    "test:cov": "jest --coverage",
    "test:e2e": "jest --config ./test/jest-e2e.json",
    "prepare": "husky"
  }
}
```

---

## Environment Variables

### Complete `.env` Template

```bash
# ==============================================================================
# Application Configuration
# ==============================================================================
NODE_ENV=development
PORT=3000
CORS_ORIGINS=https://app.example.com,https://admin.example.com

# ==============================================================================
# Vault Configuration (Optional - for production)
# ==============================================================================
USE_VAULT=false
VAULT_ADDR=http://127.0.0.1:8200
VAULT_TOKEN=root
SECRET_PATH=project-name
MOUNT_PATH=secret

# ==============================================================================
# Database Configuration (PostgreSQL)
# ==============================================================================
DB_NAME=project_db
DB_HOST=localhost
DB_PORT=5432
DB_USER=project_user
DB_PASSWORD=superpassword
DB_USE_CONNECTION_POOLER=false
DB_SSL=false

# ==============================================================================
# Redis Configuration
# ==============================================================================
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_USER=
REDIS_PASSWORD=

# ==============================================================================
# JWT Configuration
# ==============================================================================
JWT_ACCESS_TOKEN_SECRET=your-access-token-secret-change-me
JWT_ACCESS_TOKEN_EXPIRES_IN=15m
JWT_REFRESH_TOKEN_SECRET=your-refresh-token-secret-change-me
JWT_REFRESH_TOKEN_EXPIRES_IN=7d

# ==============================================================================
# Logger Configuration
# ==============================================================================
LOG_LEVEL=debug
LOG_FORMAT=pretty
LOG_SENSITIVE_FIELDS=password,refreshToken,accessToken,apiKey,secret,token
ERROR_LOG_EXCHANGE=error-logs
LOG_EXCLUDE_PATHS=/api/v1/health,/health

# ==============================================================================
# HashID Configuration
# ==============================================================================
HASHID_SALT=your-hashid-salt-change-me
HASHID_MIN_LENGTH=10

# ==============================================================================
# File Storage Configuration (Optional)
# ==============================================================================
FILE_STORAGE_URL=https://media.example.com/storage

# Azure Blob Storage (if using)
# AZURE_STORAGE_ACCOUNT_NAME=your-account-name
# AZURE_STORAGE_ACCOUNT_KEY=your-account-key
# AZURE_STORAGE_CONTAINER_NAME=your-container-name

# ==============================================================================
# External Services (Optional)
# ==============================================================================
# SMS_API_KEY=your-sms-api-key
# SMTP_HOST=smtp.example.com
# SMTP_PORT=587
# SMTP_USER=your-email@example.com
# SMTP_PASSWORD=your-password
```

---

## Secret Management with Vault

### Vault Loader Implementation

```typescript
// vault.loader.ts
import nodeVault from 'node-vault';

export const vaultLoader = async (): Promise<Record<string, unknown>> => {
  try {
    const vaultClient = nodeVault({
      endpoint: process.env.VAULT_ADDR,
      token: process.env.VAULT_TOKEN,
      apiVersion: 'v1',
    });

    const response = await vaultClient.read(
      `${process.env.MOUNT_PATH}/data/${process.env.SECRET_PATH}`
    );

    if (!response?.data?.data) {
      throw new Error('Secret not found');
    }

    return response.data.data;
  } catch (error) {
    throw new Error('Failed to fetch secret from Vault');
  }
};
```

### Vault Integration

```typescript
// In app.module.ts ConfigModule
ConfigModule.forRoot({
  isGlobal: true,
  envFilePath: !env.USE_VAULT ? '.env' : undefined,
  load: env.USE_VAULT
    ? [vaultLoader, databaseConfig, redisConfig, loggerConfig, jwtConfig]
    : [databaseConfig, redisConfig, loggerConfig, jwtConfig],
})
```

**Benefits:**
- Centralized secret management
- Automatic rotation support
- Audit logging
- Access control
- Fallback to .env files

---

## Getting Started

### Prerequisites

- Node.js (v18 or higher)
- PostgreSQL (v14 or higher)
- Redis (v6 or higher)
- npm or yarn

### Installation Steps

1. **Clone and Install Dependencies**
   ```bash
   git clone <repository-url>
   cd project-name
   npm install
   ```

2. **Setup Environment Variables**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

3. **Start Required Services**
   ```bash
   # Start PostgreSQL
   docker run -d --name postgres \
     -e POSTGRES_DB=project_db \
     -e POSTGRES_USER=project_user \
     -e POSTGRES_PASSWORD=superpassword \
     -p 5432:5432 postgres:14

   # Start Redis
   docker run -d --name redis -p 6379:6379 redis:6
   ```

4. **Run Database Migrations** (if applicable)
   ```bash
   npm run migration:run
   ```

5. **Start Application**
   ```bash
   # Development mode with hot-reload
   npm run start:dev

   # Production mode
   npm run build
   npm run start:prod
   ```

6. **Access Services**
   - API: `http://localhost:3000/api`
   - Swagger Docs: `http://localhost:3000/docs`

### Development Workflow

1. **Create Feature Module**
   ```bash
   nest g module features/feature-name
   nest g controller features/feature-name
   nest g service features/feature-name
   ```

2. **Create Entity**
   ```typescript
   // features/feature-name/entities/feature.entity.ts
   import { Entity, PrimaryKey, Property } from '@mikro-orm/core';
   import { BaseEntity } from 'src/database/base.entity';

   @Entity()
   export class Feature extends BaseEntity {
     @PrimaryKey()
     id!: number;

     @Property()
     name!: string;
   }
   ```

3. **Create DTOs**
   ```typescript
   // features/feature-name/dto/create-feature.dto.ts
   import { IsString, MinLength } from 'class-validator';
   import { ApiProperty } from '@nestjs/swagger';

   export class CreateFeatureDto {
     @ApiProperty()
     @IsString()
     @MinLength(3)
     name: string;
   }
   ```

4. **Run Tests**
   ```bash
   npm run test          # Unit tests
   npm run test:e2e      # E2E tests
   npm run test:cov      # Coverage report
   ```

5. **Format and Lint**
   ```bash
   npm run format        # Format code
   npm run lint          # Lint and fix
   ```

---

## Best Practices

### 1. Module Organization
- Keep modules focused and cohesive
- Use barrel exports (`index.ts`)
- Follow feature-based structure
- Make infrastructure modules global (`@Global()`)

### 2. Configuration
- Never hardcode credentials
- Use typed configuration interfaces
- Leverage ConfigService for all configs
- Support both .env and Vault

### 3. Exception Handling
- Use standardized exception DTOs
- Create custom exception classes extending HttpException
- Implement consistent error response format
- Document exceptions with Swagger decorators
- Log all exceptions with context
- Support multiple exception types (validation, database, etc.)

### 4. Database
- Always use migrations in production
- Extend BaseEntity for timestamps
- Use SoftDeletableEntity when appropriate
- Index frequently queried fields

### 5. Security
- Validate all inputs with class-validator
- Use DTOs for all endpoints
- Implement proper CORS policies
- Rotate secrets regularly
- Use helmet middleware
- Implement rate limiting

### 6. Performance
- Use Redis for caching
- Implement database connection pooling
- Enable compression middleware
- Use pagination for large datasets
- Optimize database queries

### 7. Testing
- Write unit tests for services
- Create E2E tests for endpoints
- Mock external dependencies
- Aim for >80% code coverage

### 8. Documentation
- Document all endpoints with Swagger
- Add JSDoc comments for complex logic
- Keep README up to date
- Document environment variables

---

## Deployment Checklist

### Pre-deployment

- [ ] All tests passing
- [ ] Environment variables configured
- [ ] Database migrations applied
- [ ] Secrets stored in Vault (production)
- [ ] CORS origins whitelisted
- [ ] Logging level set to `info` or `warn`
- [ ] SSL/TLS enabled for database
- [ ] Redis connection secured
- [ ] Health check endpoint implemented

### Production Settings

```bash
NODE_ENV=production
LOG_LEVEL=info
LOG_FORMAT=json
USE_VAULT=true
DB_SSL=true
DB_USE_CONNECTION_POOLER=true
```

### Monitoring

- Setup application performance monitoring (APM)
- Configure error tracking (Sentry, etc.)
- Monitor Redis memory usage
- Monitor database connection pool
- Track API response times
- Setup alerts for critical errors

---

## Troubleshooting

### Common Issues

1. **Database Connection Failed**
   - Check PostgreSQL is running
   - Verify DB credentials in .env
   - Check network/firewall rules
   - Verify SSL settings

2. **Redis Connection Failed**
   - Check Redis is running
   - Verify Redis credentials
   - Check network connectivity

3. **Vault Connection Failed**
   - Verify VAULT_ADDR is accessible
   - Check VAULT_TOKEN is valid
   - Verify secret path exists

4. **Module Not Found Errors**
   - Run `npm install`
   - Check TypeScript paths in tsconfig.json
   - Clear node_modules and reinstall

5. **Validation Errors**
   - Check DTO decorators
   - Verify class-validator is installed
   - Enable `transform: true` in ValidationPipe

---

## Additional Resources

### Documentation
- [NestJS Official Docs](https://docs.nestjs.com)
- [MikroORM Documentation](https://mikro-orm.io)
- [Winston Logger](https://github.com/winstonjs/winston)
- [class-validator](https://github.com/typestack/class-validator)
- [HashiCorp Vault](https://www.vaultproject.io/docs)

### Tools
- [NestJS CLI](https://docs.nestjs.com/cli/overview)
- [Postman](https://www.postman.com) - API testing
- [DBeaver](https://dbeaver.io) - Database management
- [RedisInsight](https://redis.com/redis-enterprise/redis-insight/) - Redis GUI

---

## Version History

- **v1.0.0** - Initial infrastructure specification
  - NestJS 11.x
  - MikroORM 6.x
  - PostgreSQL support
  - Redis caching
  - Winston logging
  - Vault integration
  - Swagger documentation
  - Complete validation pipeline

---

## License

This specification is provided as-is for project infrastructure setup.

---

## Contributing

When updating this specification:
1. Document all infrastructure changes
2. Update version numbers
3. Add migration guides if breaking changes
4. Keep examples up to date
5. Test all code snippets

---

**Last Updated:** 2026-01-30
**Specification Version:** 1.0.0
