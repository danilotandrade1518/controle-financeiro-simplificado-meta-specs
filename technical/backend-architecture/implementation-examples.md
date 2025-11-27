---
title: "Exemplos de Implementação - Arquitetura Backend"
version: "0.1.0"
status: "draft"
last_updated: "2025-01-27"
document_type: "backend_implementation_examples"
domain: "personal_finance"
tags:
  - "backend"
  - "architecture"
  - "examples"
  - "code_samples"
---

# Exemplos de Implementação - Arquitetura Backend

Este documento apresenta exemplos práticos de implementação dos principais recursos da arquitetura, baseados no código real do projeto.

---

## 📦 Agregado (Aggregate)

Agregados encapsulam regras de negócio e garantem invariantes do domínio. Eles são a unidade de consistência transacional.

### Exemplo: `Budget` (Orçamento)

```typescript
import { AggregateRoot } from '../../../shared/AggregateRoot';
import { DomainError } from '../../../shared/DomainError';
import { EntityId } from '../../../shared/value-objects/entity-id/EntityId';
import { EntityName } from '../../../shared/value-objects/entity-name/EntityName';
import { BudgetParticipants } from '../budget-participants-entity/BudgetParticipants';
import { BudgetType } from '../value-objects/budget-type/BudgetType';

export class Budget extends AggregateRoot implements IEntity {
  private readonly _id: EntityId;
  private readonly _createdAt: Date;
  private _updatedAt: Date;
  private _isDeleted: boolean = false;

  private constructor(
    private _name: EntityName,
    private readonly _ownerId: EntityId,
    private readonly _participants: BudgetParticipants,
    private readonly _type: BudgetType,
    existingId?: EntityId,
  ) {
    super();
    this._id = existingId || EntityId.create();
    this._createdAt = new Date();
    this._updatedAt = new Date();
  }

  get id(): string {
    return this._id.value?.id ?? '';
  }

  get name(): string {
    return this._name.value?.name ?? '';
  }

  get ownerId(): string {
    return this._ownerId.value?.id ?? '';
  }

  // Métodos de negócio
  addParticipant(userId: string): Either<DomainError, void> {
    if (!this._type.isShared()) {
      return Either.error<DomainError, void>(new BudgetNotSharedError());
    }

    if (this.isParticipant(userId)) {
      return Either.error<DomainError, void>(
        new ParticipantAlreadyExistsError(userId),
      );
    }

    const result = this._participants.addParticipant(userId);
    if (result.hasError) return Either.errors<DomainError, void>(result.errors);

    this._updatedAt = new Date();
    return Either.success<DomainError, void>();
  }

  update(data: { name?: string }): Either<DomainError, void> {
    const nameVo = EntityName.create(data.name ?? this.name);
    if (nameVo.hasError) return Either.errors<DomainError, void>(nameVo.errors);

    this._name = nameVo;
    this._updatedAt = new Date();
    return Either.success<DomainError, void>();
  }

  // Factory method
  static create(data: CreateBudgetDTO): Either<DomainError, Budget> {
    const nameVo = EntityName.create(data.name);
    const ownerIdVo = EntityId.fromString(data.ownerId);
    // ... validações e criação
    return Either.success<DomainError, Budget>(budget);
  }
}
```

**Características:**
- Encapsula regras de negócio (ex: só adiciona participante se SHARED)
- Usa Value Objects para garantir invariantes
- Retorna `Either<DomainError, T>` para tratamento de erros
- Métodos de negócio atualizam `updatedAt` automaticamente

---

## 💎 Value Object

Value Objects são objetos imutáveis que encapsulam validações e garantem consistência.

### Exemplo: `MoneyVo` (Valor Monetário)

```typescript
import { DomainError } from '../../DomainError';
import { InvalidMoneyError } from '../../errors/InvalidMoneyError';
import { IValueObject } from '../../IValueObject';

export type MoneyVoValue = {
  cents: number;
};

export class MoneyVo implements IValueObject<MoneyVoValue> {
  private either = new Either<DomainError, MoneyVoValue>();

  private constructor(private _cents: number) {
    this.validate();
  }

  get value(): MoneyVoValue | null {
    return this.either.data ?? null;
  }

  get hasError(): boolean {
    return this.either.hasError;
  }

  get errors(): DomainError[] {
    return this.either.errors;
  }

  equals(vo: this): boolean {
    return vo instanceof MoneyVo && vo.value?.cents === this.value?.cents;
  }

  static create(amount: number): MoneyVo {
    return new MoneyVo(amount);
  }

  get asMonetaryValue(): number {
    return (this.value?.cents ?? 0) / 100;
  }

  private validate() {
    if (typeof this._cents !== 'number' || isNaN(this._cents))
      this.either.addError(new InvalidMoneyError(this._cents));

    if (!isFinite(this._cents))
      this.either.addError(new InvalidMoneyError(this._cents));

    if (this._cents < 0)
      this.either.addError(new InvalidMoneyError(this._cents));

    this.either.setData({ cents: this._cents });
  }
}
```

**Características:**
- Imutável (não permite alteração após criação)
- Validação automática no construtor
- Retorna erros via `Either` pattern
- Armazena valores em centavos (inteiro) para precisão

### Exemplo: `EntityId` (Identificador de Entidade)

```typescript
export class EntityId implements IValueObject<EntityIdValue> {
  private either = new Either<DomainError, EntityIdValue>();

  private constructor(private _id: string) {
    this.validate();
  }

  static create(): EntityId {
    const uuid = crypto.randomUUID();
    return new EntityId(uuid);
  }

  static fromString(value: string): EntityId {
    return new EntityId(value);
  }

  private validate() {
    if (!this._id || !this.isValidUUID(this._id))
      this.either.addError(new InvalidEntityIdError(this._id));

    this.either.setData({ id: this._id });
  }

  private isValidUUID(uuid: string): boolean {
    const uuidRegex =
      /^[0-9a-f]{8}-[0-9a-f]{4}-[1-5][0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/i;
    return uuidRegex.test(uuid);
  }
}
```

**Características:**
- Valida formato UUID
- Factory methods para criação (`create()` gera novo, `fromString()` restaura)
- Garante que IDs sempre são válidos

---

## 🔄 Use Case (Command)

Use Cases orquestram operações de escrita (mutations) e coordenam entre domínio e infraestrutura.

### Exemplo: `CreateBudgetUseCase`

```typescript
import { Budget } from '@domain/aggregates/budget/budget-entity/Budget';
import { DomainError } from '@domain/shared/DomainError';
import { Either } from '@either';
import { IAddBudgetRepository } from '../../../contracts/repositories/budget/IAddBudgetRepository';
import { ApplicationError } from '../../../shared/errors/ApplicationError';
import { IUseCase, UseCaseResponse } from '../../../shared/IUseCase';

export class CreateBudgetUseCase implements IUseCase<CreateBudgetDto> {
  constructor(private readonly addBudgetRepository: IAddBudgetRepository) {}

  async execute(dto: CreateBudgetDto) {
    // 1. Cria agregado via factory method
    const budgetResult = Budget.create({
      name: dto.name,
      ownerId: dto.ownerId,
      participantIds: dto.participantIds,
      type: dto.type,
    });

    // 2. Valida erros de domínio
    if (budgetResult.hasError)
      return Either.errors<DomainError, UseCaseResponse>(budgetResult.errors);

    const budget = budgetResult.data!;

    // 3. Persiste via repository
    const persistResult = await this.addBudgetRepository.execute(budget);

    // 4. Valida erros de infraestrutura
    if (persistResult.hasError) {
      return Either.errors<ApplicationError, UseCaseResponse>(
        persistResult.errors,
      );
    }

    // 5. Retorna sucesso com ID
    return Either.success<ApplicationError, UseCaseResponse>({
      id: budget.id,
    });
  }
}
```

**Características:**
- Implementa interface `IUseCase<TRequest>`
- Recebe DTO de entrada
- Orquestra criação do agregado e persistência
- Retorna `Either<Error, UseCaseResponse>`
- Separa erros de domínio de erros de aplicação

---

## 📖 Query Handler

Query Handlers executam operações de leitura otimizadas, usando DAOs para acesso direto aos dados.

### Exemplo: `ListBudgetsQueryHandler`

```typescript
import { IQueryHandler } from '../../shared/IQueryHandler';
import { IListBudgetsDao } from '../../../contracts/daos/budget/IListBudgetsDao';

export interface ListBudgetsQuery {
  userId: string;
}

export interface ListBudgetsQueryResult {
  id: string;
  name: string;
  type: string;
  participantsCount: number;
}

export class ListBudgetsQueryHandler
  implements IQueryHandler<ListBudgetsQuery, ListBudgetsQueryResult[]>
{
  constructor(private readonly listBudgetsDao: IListBudgetsDao) {}

  async execute(query: ListBudgetsQuery): Promise<ListBudgetsQueryResult[]> {
    // 1. Busca dados via DAO (query otimizada)
    const items = await this.listBudgetsDao.findByUser({
      userId: query.userId,
    });

    // 2. Mapeia para DTO de resposta
    return items.map((item) => ({
      id: item.id,
      name: item.name,
      type: item.type,
      participantsCount: item.participantsCount,
    }));
  }
}
```

**Características:**
- Implementa interface `IQueryHandler<I, O>`
- Usa DAO para queries SQL otimizadas
- Retorna DTOs de leitura (não agregados completos)
- Não precisa carregar agregados completos (performance)

---

## 🗄️ Repository

Repositories abstraem persistência de agregados, convertendo entre domínio e banco de dados.

### Exemplo: `GetBudgetRepository`

```typescript
import { IGetBudgetRepository } from '@application/contracts/repositories/budget/IGetBudgetRepository';
import { RepositoryError } from '@application/shared/errors/RepositoryError';
import { Budget } from '@domain/aggregates/budget/budget-entity/Budget';
import { Either } from '@either';
import { IPostgresConnectionAdapter } from '@infrastructure/adapters/IPostgresConnectionAdapter';
import { BudgetMapper } from '../../../mappers/budget/BudgetMapper';

export class GetBudgetRepository implements IGetBudgetRepository {
  constructor(private readonly connection: IPostgresConnectionAdapter) {}

  async execute(id: string): Promise<Either<RepositoryError, Budget | null>> {
    try {
      // 1. Query SQL
      const query = `
        SELECT 
          id, name, owner_id, participant_ids, type,
          is_deleted, created_at, updated_at
        FROM budgets 
        WHERE id = $1 AND is_deleted = false
      `;

      const queryResultRow = await this.connection.query<BudgetRow>(query, [id]);
      const result = queryResultRow?.rows[0];

      if (!result) {
        return Either.success<RepositoryError, Budget | null>(null);
      }

      // 2. Mapeia para agregado via mapper
      const budgetResult = BudgetMapper.toDomain(result);
      if (budgetResult.hasError) {
        return Either.error<RepositoryError, Budget | null>(
          new RepositoryError(
            `Failed to map budget: ${budgetResult.errors.map((e) => e.message).join(', ')}`,
            new Error('Mapping error'),
          ),
        );
      }

      return Either.success<RepositoryError, Budget | null>(budgetResult.data!);
    } catch (error) {
      return Either.error<RepositoryError, Budget | null>(
        new RepositoryError(
          'Database error',
          error instanceof Error ? error : new Error('Unknown error'),
        ),
      );
    }
  }
}
```

**Características:**
- Implementa interface do contrato (`IGetBudgetRepository`)
- Usa adapter de conexão (abstração do PostgreSQL)
- Mapeia dados do banco para agregado via Mapper
- Retorna `Either<RepositoryError, T>` para tratamento de erros
- Trata casos de não encontrado (retorna `null`)

---

## 📊 DAO (Data Access Object)

DAOs executam queries SQL otimizadas para leitura, retornando DTOs simples.

### Exemplo: `ListBudgetsDao`

```typescript
import { IListBudgetsDao, BudgetListItem } from '@application/contracts/daos/budget/IListBudgetsDao';
import { IPostgresConnectionAdapter } from '@infrastructure/adapters/IPostgresConnectionAdapter';

export class ListBudgetsDao implements IListBudgetsDao {
  constructor(private readonly connection: IPostgresConnectionAdapter) {}

  async findByUser(params: { userId: string }): Promise<BudgetListItem[]> {
    const { userId } = params;

    // Query SQL otimizada com JOIN
    const result = await this.connection.query<
      BudgetListItem & { participantscount: string }
    >(
      `SELECT b.id, b.name, b.type, COUNT(bp.user_id) as participantsCount
       FROM budgets b
       LEFT JOIN budget_participants bp ON bp.budget_id = b.id
       WHERE bp.user_id = $1
       GROUP BY b.id, b.name, b.type`,
      [userId],
    );

    // Mapeia resultado para DTO
    return (
      result?.rows.map((row) => ({
        id: row.id,
        name: row.name,
        type: row.type,
        participantsCount: Number(row.participantscount),
      })) || []
    );
  }
}
```

**Características:**
- Implementa interface do contrato (`IListBudgetsDao`)
- Executa queries SQL complexas e otimizadas
- Retorna DTOs simples (não agregados completos)
- Usado apenas para leitura (queries)

---

## 🎮 Controller

Controllers adaptam requisições HTTP para DTOs e invocam Use Cases ou Query Handlers.

### Exemplo: `CreateBudgetController`

```typescript
import { CreateBudgetUseCase } from '@application/use-cases/budget/create-budget/CreateBudgetUseCase';
import { ApplicationError } from '@application/shared/errors/ApplicationError';
import { DomainError } from '@domain/shared/DomainError';
import { DefaultResponseBuilder } from '../../builders/DefaultResponseBuilder';
import { HttpController, HttpRequest, HttpResponse } from '../../http-types';

type CreateBudgetBody = {
  name: string;
  ownerId: string;
  participantIds: string[];
  type: string;
};

export class CreateBudgetController implements HttpController {
  constructor(private readonly useCase: CreateBudgetUseCase) {}

  async handle(request: HttpRequest<CreateBudgetBody>): Promise<HttpResponse> {
    const body = request.body;
    
    // 1. Normaliza dados da requisição
    const participantIds = Array.isArray(body.participantIds)
      ? body.participantIds
      : [];

    // 2. Invoca Use Case
    const result = await this.useCase.execute({
      name: body.name,
      ownerId: body.ownerId,
      participantIds,
      type: body.type as BudgetTypeEnum,
    });

    // 3. Trata erros
    if (result.hasError)
      return DefaultResponseBuilder.errors(
        request.requestId,
        result.errors as (DomainError | ApplicationError)[],
      );

    // 4. Retorna sucesso
    return DefaultResponseBuilder.created(request.requestId, {
      id: result.data?.id,
    });
  }
}
```

**Características:**
- Implementa interface `HttpController`
- Recebe `HttpRequest` e retorna `HttpResponse`
- Normaliza dados da requisição HTTP
- Invoca Use Case e trata erros
- Usa `DefaultResponseBuilder` para padronizar respostas

---

## 🏭 Composition Root

Composition Roots centralizam injeção de dependências por agregado, criando instâncias de Use Cases e Handlers.

### Exemplo: `BudgetCompositionRoot`

```typescript
import { CreateBudgetUseCase } from '@application/use-cases/budget/create-budget/CreateBudgetUseCase';
import { UpdateBudgetUseCase } from '@application/use-cases/budget/update-budget/UpdateBudgetUseCase';
import { IPostgresConnectionAdapter } from '@infrastructure/adapters/IPostgresConnectionAdapter';
import { AddBudgetRepository } from '@infrastructure/database/pg/repositories/budget/add-budget-repository/AddBudgetRepository';
import { GetBudgetRepository } from '@infrastructure/database/pg/repositories/budget/get-budget-repository/GetBudgetRepository';
import { SaveBudgetRepository } from '@infrastructure/database/pg/repositories/budget/save-budget-repository/SaveBudgetRepository';
import { IBudgetAuthorizationService } from '@application/services/authorization/IBudgetAuthorizationService';

export class BudgetCompositionRoot {
  constructor(
    private readonly connection: IPostgresConnectionAdapter,
    private readonly budgetAuthorizationService: IBudgetAuthorizationService,
  ) {}

  // Factory methods privados para repositórios
  private createAddBudgetRepository(): AddBudgetRepository {
    return new AddBudgetRepository(this.connection);
  }

  private createGetBudgetRepository(): GetBudgetRepository {
    return new GetBudgetRepository(this.connection);
  }

  private createSaveBudgetRepository(): SaveBudgetRepository {
    return new SaveBudgetRepository(this.connection);
  }

  // Factory methods públicos para Use Cases
  public createCreateBudgetUseCase(): CreateBudgetUseCase {
    const addBudgetRepository = this.createAddBudgetRepository();
    return makeCreateBudgetUseCase(addBudgetRepository);
  }

  public createUpdateBudgetUseCase(): UpdateBudgetUseCase {
    const getBudgetRepository = this.createGetBudgetRepository();
    const saveBudgetRepository = this.createSaveBudgetRepository();

    return makeUpdateBudgetUseCase(
      getBudgetRepository,
      saveBudgetRepository,
      this.budgetAuthorizationService,
    );
  }
}
```

**Características:**
- Centraliza criação de dependências por agregado
- Factory methods privados para repositórios
- Factory methods públicos para Use Cases
- Recebe dependências compartilhadas no construtor (connection, services)
- Facilita testes (pode mockar dependências)

---

## 🔌 Contrato (Interface)

Contratos definem interfaces que separam camadas, permitindo inversão de dependências.

### Exemplo: `IGetBudgetRepository`

```typescript
import { Either } from '@either';
import { Budget } from '@domain/aggregates/budget/budget-entity/Budget';
import { RepositoryError } from '../../../shared/errors/RepositoryError';

export interface IGetBudgetRepository {
  execute(id: string): Promise<Either<RepositoryError, Budget | null>>;
}
```

**Características:**
- Define contrato na camada de aplicação
- Implementação fica na camada de infraestrutura
- Permite inversão de dependências (Dependency Inversion Principle)
- Facilita testes (mock de repositórios)

---

## 📋 Padrões Utilizados

### Either Pattern

Usado para tratamento de erros funcional:

```typescript
const result = Budget.create(data);
if (result.hasError) {
  return Either.errors<DomainError, Budget>(result.errors);
}
return Either.success<DomainError, Budget>(result.data!);
```

**Vantagens:**
- Força tratamento explícito de erros
- Type-safe (TypeScript detecta erros não tratados)
- Permite múltiplos erros em uma única operação

### Factory Methods

Usados para criação de agregados e value objects:

```typescript
// Value Object
const money = MoneyVo.create(10000); // 100.00 em centavos

// Agregado
const budget = Budget.create({
  name: "Orçamento Casa",
  ownerId: "user-123"
});
```

**Vantagens:**
- Encapsula lógica de criação
- Validação automática
- Retorna `Either` para tratamento de erros

### Mappers

Convertem entre camadas (banco ↔ domínio):

```typescript
// Banco → Domínio
const budget = BudgetMapper.toDomain(row);

// Domínio → Banco
const row = BudgetMapper.toPersistence(budget);
```

**Vantagens:**
- Separação de responsabilidades
- Facilita mudanças no schema do banco
- Centraliza lógica de conversão

---

## 🧠 Metadados Estruturados para IA/RAG

```yaml
document_type: "backend_implementation_examples"
domain: "personal_finance"
audience: ["backend_developers", "software_architects"]
complexity: "intermediate"
tags:
  - "backend"
  - "architecture"
  - "examples"
  - "code_samples"
  - "aggregates"
  - "repositories"
  - "use_cases"
  - "value_objects"
ai_context: "Practical implementation examples of main architectural components: aggregates, value objects, use cases, repositories, DAOs, controllers, and composition roots"
related_docs:
  - "overview.md"
  - "domain-model.md"
  - "api-endpoints.md"
last_updated: "2025-01-27"
```

