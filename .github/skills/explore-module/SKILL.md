---
name: explore-module
description: "Habilidade de mapear e explorar estrutura de código. Localiza classes, interfaces, serviços, dependências e fluxos principais."
---

# Skill: explore-module

## Quando Usar

- Mapear estrutura de um módulo/componente
- Entender fluxos principais
- Localizar pontos de entrada (Main, constructors, controllers)
- Preparação para análises mais profundas

## Entradas

```yaml
caminho: string         # Arquivo, pasta ou módulo (obrigatório)
profundidade: string    # shallow | medium | deep
foco: string[]          # ["structure", "flows", "entry-points", "patterns"]
incluir: string[]       # Tipos a incluir: ["classes", "interfaces", "enums"]
excluir: string[]       # Patterns a excluir: ["*.Tests", "*.Generated"]
```

## Processo

### 1. Localizar Componentes
- Encontrar arquivo(s) no caminho
- Identificar linguagem
- Mapear estrutura de diretórios

### 2. Extrair Entidades
- Classes
- Interfaces
- Enums
- Records
- Structs

### 3. Mapear Relacionamentos
- Herança
- Interfaces implementadas
- Campos e propriedades
- Métodos principais

### 4. Identificar Padrões
- Design patterns (Strategy, Factory, Singleton, etc)
- Architectural patterns (MVC, Service, Repository, etc)
- Anti-patterns

### 5. Documento Fluxos
- Entrada de dados
- Processamento
- Saída

## Saída Esperada

```markdown
# EXPLORAÇÃO: [Módulo]

## 📦 Estrutura

```
[Módulo]/
  ├── Models/
  │   ├── User.cs
  │   └── UserRole.cs
  ├── Services/
  │   ├── UserService.cs
  │   └── AuthenticationService.cs
  ├── Repositories/
  │   └── UserRepository.cs
  ├── Controllers/
  │   └── UserController.cs
  └── ...
```

## 🏗️ Componentes Principais

### Classes
- [ClassName]: [Descrição breve] (XX linhas, Y métodos)
- [ClassName]: [Descrição breve]

### Interfaces
- [IInterfaceName]: [Responsabilidade]
- [IInterfaceName]: [Responsabilidade]

### Enums
- [EnumName]: [Valores]

## 🔗 Relacionamentos

```
UserController
    ├── → UserService
    │   ├── → IUserRepository
    │   └── → IAuthenticationService
    ├── → AuthenticationService
    └── → User (Model)

User
    ├── ↑ AdminUser
    └── ↑ GuestUser
```

## 📍 Pontos de Entrada

### 1. UserController.Authenticate()
- **Caminho**: [Arquivo]:[Linha]
- **Assinatura**: public async Task<Token> Authenticate(string email, string password)
- **Fluxo**: 
  1. Valida entrada
  2. Consulta usuário
  3. Verifica password
  4. Gera token

### 2. UserService.GetUser()
- **Caminho**: [Arquivo]:[Linha]
- **Assinatura**: public async Task<User> GetUser(int id)
- **Fluxo**:
  1. Checa cache
  2. Consulta DB
  3. Valida

## 🎯 Padrões Identificados

### Design Patterns
- ✓ Repository Pattern (UserRepository)
- ✓ Service Pattern (UserService)
- ✓ Factory Pattern (UserFactory)
- ✗ Strategy Pattern (não encontrado)

### Architectural Patterns
- ✓ Layered Architecture
- ✓ Dependency Injection
- ✗ Event-Driven (não usado)

### Anti-patterns
- ⚠️ God Class: UserManager (850 linhas, 23 métodos)
- ⚠️ Feature Envy: AuthenticationService usa UserRepository diretamente

## 💭 Observações

- Módulo bem estruturado em camadas
- Precisa introduzir interfaces para UserRepository
- AuthenticationService tightly coupled
- Cache não implementado (oportunidade)
```

## Exemplos

### Exemplo 1: Exploração Completa
```
@skill-explore-module
Caminho: DNN.Platform/UserManagement
Profundidade: deep
Foco: structure, flows, entry-points, patterns
```

### Exemplo 2: Exploração Focada
```
@skill-explore-module
Caminho: DotNetNuke.Web/Mvc
Profundidade: shallow
Foco: structure, patterns
Excluir: *.Tests, *.Generated
```

## Garantias

✔ Localiza todos os componentes  
✔ Mapeia relacionamentos  
✔ Identifica padrões  
✔ Documenta fluxos principais  
✔ Fornece contexto para análises posteriores  

---

**Status**: ✅ Production Ready
