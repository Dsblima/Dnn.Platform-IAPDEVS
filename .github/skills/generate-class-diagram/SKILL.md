---
name: generate-class-diagram
description: "★ CRÍTICA ★ Habilidade de gerar diagrama UML de classes. Mapeia classes, interfaces, herança, composição, dependências e acoplamentos. Entrada visual para entender arquitetura ANTES de análises."
---

# Skill: generate-class-diagram

## ★ CRÍTICO ★

Esta skill é **OBRIGATÓRIA no Stage 2** do pipeline. Gera diagrama visual antes de análises profundas.

## Quando Usar

- **OBRIGATÓRIO**: Stage 2 do pipeline legacy-orchestrator
- Revisar arquitetura de um módulo
- Validar design patterns
- Identificar alto acoplamento
- Documentar estrutura do sistema

## Entradas

```yaml
modulo: string          # Módulo/componente (obrigatório)
formato: string         # ascii | mermaid | plantuml
profundidade: string    # 1 | 2 | 3 (níveis de hierarquia)
incluir: string[]       # ["interfaces", "inheritance", "composition", "dependencies"]
excluir: string[]       # Patterns a excluir
mostrar_metodos: bool   # true | false (default: false para diagramas grandes)
mostrar_atributos: bool # true | false (default: false)
```

## Processo

### 1. Mapear Tipos
- Classes
- Interfaces
- Enums
- Records
- Abstract classes

### 2. Extrair Relacionamentos
- **Herança** (↑) - Class A extends Class B
- **Implementação** (↑) - Class implements Interface
- **Composição** (◇) - Class A possui Class B (forte)
- **Agregação** (◈) - Class A referencia Class B (fraca)
- **Dependência** (- - →) - Class A usa Class B

### 3. Detectar Acoplamentos
- Dependências diretas
- Dependências transitivas
- Ciclos de dependência
- Classes altamente acopladas

### 4. Classificar Classes
- **Centrais** - Hub com múltiplas dependências
- **Periféricas** - Folhas, poucas dependências
- **Isoladas** - Sem dependências significativas

### 5. Gerar Diagrama

## Saída Esperada

### Formato ASCII (Default)

```
┌──────────────────────────────────────────────────────────────────┐
│                    DIAGRAMA UML: UserManagement                   │
└──────────────────────────────────────────────────────────────────┘

┌─────────────────────────┐         ┌──────────────────────┐
│  IUserRepository        │◄- - - - -│  UserService         │
├─────────────────────────┤         ├──────────────────────┤
│ + GetUser(id): User     │         │ - _repo:             │
│ + SaveUser(user): void  │         │   IUserRepository    │
│ + DeleteUser(id): void  │         │ - _validator:        │
└─────────────────────────┘         │   IUserValidator     │
            ▲                        │ + Authenticate():    │
            │ implements             │   Token              │
            │                        │ + GetUser(id): User  │
            │                        └──────────────────────┘
┌───────────────────────────┐                 ▲
│  UserRepository           │                 │ uses
├───────────────────────────┤                 │
│ - _db: DbContext          │          ┌──────────────────┐
│ - _cache: IMemoryCache    │- - - - →│  IUserValidator  │
│ + GetUser(id): User       │          └──────────────────┘
│ + SaveUser(user): void    │                 ▲
│ + DeleteUser(id): void    │                 │ implements
│ - BuildUserFromDb()       │                 │
└───────────────────────────┘        ┌────────────────────┐
            ▼                         │ UserValidator      │
         uses                         ├────────────────────┤
         (DB)                         │ + ValidateUser()   │
                                      │ + ValidateEmail()  │
                                      └────────────────────┘

┌──────────────┐
│  User        │
├──────────────┤
│ + Id: int    │
│ + Email: str │
│ + Name: str  │
│ + Password   │
│ + Created    │
└──────────────┘
        ▲
        │ inherits
        │
    ┌───┴────────┬──────────────┐
    │            │              │
┌───────────┐ ┌──────────┐ ┌──────────┐
│AdminUser  │ │PowerUser │ │GuestUser │
└───────────┘ └──────────┘ └──────────┘
```

### Formato Mermaid (Alternativo)

```mermaid
classDiagram
    class IUserRepository {
        +GetUser(id) User
        +SaveUser(user) void
        +DeleteUser(id) void
    }
    
    class UserService {
        -_repo: IUserRepository
        -_validator: IUserValidator
        +Authenticate(): Token
        +GetUser(id): User
    }
    
    class UserRepository {
        -_db: DbContext
        -_cache: IMemoryCache
        +GetUser(id): User
        +SaveUser(user): void
        +DeleteUser(id): void
        -BuildUserFromDb()
    }
    
    class User {
        +Id: int
        +Email: string
        +Name: string
        +Password: string
        +Created: DateTime
    }
    
    class AdminUser {
        +Permissions: Permission[]
    }
    
    class IUserValidator {
        +ValidateUser() bool
        +ValidateEmail() bool
    }
    
    class UserValidator {
        +ValidateUser() bool
        +ValidateEmail() bool
    }
    
    UserService --|> IUserRepository: uses
    UserRepository --|> IUserRepository: implements
    UserService --|> IUserValidator: uses
    UserValidator --|> IUserValidator: implements
    User <|-- AdminUser: inherits
    UserRepository --> User: returns
```

## Relatório com Insights

```markdown
# DIAGRAMA UML: UserManagement Module

## 📊 Visualização
[Diagrama ASCII acima]

## 📈 Métricas

| Métrica | Valor | Avaliação |
|---------|-------|-----------|
| Total de Classes | 7 | Pequeno módulo |
| Interfaces | 2 | Bom design |
| Profundidade Herança | 1 | ✓ OK |
| **Acoplamento Máximo** | 4 | ⚠️ MÉDIO |
| Classes Isoladas | 2 | ✓ OK |

## 🔴 Classes Altamente Acopladas

1. **UserService** - Depende de 2 interfaces
   - Risco: Difícil testar sem mocks
   - Solução: Já usando interfaces ✓

2. **UserRepository** - Acoplado a DbContext
   - Risco: Testabilidade reduzida
   - Solução: Mockar DbContext

## 🟢 Classes Bem Estruturadas

1. **IUserRepository** - Interface bem definida
   - ✓ Responsabilidade clara
   - ✓ Métodos coesivos

2. **User** - Modelo simples
   - ✓ Sem lógica
   - ✓ Fácil testar

## ⚠️ Problemas Identificados

### Nenhum problema crítico encontrado

- ✓ Sem ciclos de dependência
- ✓ Sem god classes
- ✓ Sem feature envy
- ✓ Interfaces bem usadas
- ✓ Separação de concerns clara

## ✅ Pontos Fortes

1. **Dependency Injection Pattern** - Bem implementado
2. **Repository Pattern** - Corretamente usado
3. **Service Layer** - Separação clara
4. **Validation** - Delegado para validator

## 💡 Oportunidades

1. **Caching** - UserRepository poderia usar cache mais efetivamente
2. **Async** - Todos os métodos já async ✓
3. **Error Handling** - Adicionar tratamento específico de exceptions

## 🎯 Conclusão

Módulo bem arquitetado com bom design. Recomendação: Usar como padrão para outros módulos.

---

**Gerado em**: 2025-05-21
**Linguagem**: C# / .NET
**Ferramenta**: GitHub Copilot Architecture Skill
```

## Legendas do Diagrama

```
Símbolos de Relacionamento:

────────► Associação simples (A usa B)
- - - - ► Dependência (A depende de B)
─────╱► Herança (A estende B)
◄──────│ Implementação (A implementa interface)
◇────── Composição (A possui B forte)
◈────── Agregação (A referencia B fraca)

Notação:

+ Público
- Privado
# Protegido
~ Package

Exemplo:
+ GetUser(id): User   // público, retorna User
- _cache: Cache       // privado
# Initialize()        // protegido
```

## Exemplos de Uso

### Exemplo 1: Diagrama ASCII Completo
```
@skill-generate-class-diagram
Módulo: UserManagement
Formato: ascii
Profundidade: 3
Incluir: interfaces, inheritance, composition, dependencies
Mostrar métodos: false
Mostrar atributos: false
```

### Exemplo 2: Diagrama Mermaid com Métodos
```
@skill-generate-class-diagram
Módulo: AuthenticationService
Formato: mermaid
Profundidade: 2
Incluir: interfaces, inheritance, dependencies
Mostrar métodos: true
```

### Exemplo 3: Foco em Dependências
```
@skill-generate-class-diagram
Módulo: Admin Module
Formato: ascii
Profundidade: 1
Incluir: dependencies
```

## Garantias

✔ Mostra todas as classes/interfaces  
✔ Mapeia herança e implementação  
✔ Identifica acoplamentos  
✔ Detecta ciclos  
✔ Fornece insights estruturais  
✔ Múltiplos formatos (ASCII, Mermaid, PlantUML)  

## Importante

- Diagrama é **visual** - Não aprova design
- Apenas **documenta estado atual**
- Decisão de refatoração vem depois
- Use junto com review-architecture

---

**Status**: ✅ Production Ready  
**Crítico**: SIM - Required in Stage 2  
**Formatos**: ASCII, Mermaid, PlantUML  
