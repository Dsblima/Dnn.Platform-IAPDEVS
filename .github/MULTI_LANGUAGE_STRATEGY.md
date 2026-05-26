# ESTRATÉGIA MULTI-LINGUAGEM

## Suporte Linguístico

Este sistema foi projetado para suportar múltiplas linguagens de programação. Cada skill adapta-se automaticamente.

## Linguagens Suportadas

### Tier 1: Suporte Completo ✅

#### C# / .NET (Production Ready)
```
Foco: DNN Platform
Análises: Todas as 12 skills
  ✓ detect-bugs: null checks, async/await
  ✓ detect-vulnerabilities: SQL, XSS patterns
  ✓ analyze-performance: LINQ N+1, Entity Framework
  ✓ detect-code-smells: God classes, feature envy
Padrões: MVC, WebAPI, Entity Framework
```

#### Java (Production Ready)
```
Análises: Todas as 12 skills
  ✓ detect-bugs: null checks, synchronized issues
  ✓ detect-vulnerabilities: SQL injection, XXE
  ✓ analyze-performance: JPA N+1, memory leaks
  ✓ detect-code-smells: God objects, feature envy
Padrões: Spring, Hibernate, MVC
```

#### Python (Production Ready)
```
Análises: Todas as 12 skills
  ✓ detect-bugs: NoneType, asyncio issues
  ✓ detect-vulnerabilities: SQL injection, deserialization
  ✓ analyze-performance: O(n²) loops, memory
  ✓ detect-code-smells: God classes, circular imports
Padrões: Django, Flask, FastAPI
```

### Tier 2: Suporte Parcial ⚠️

#### JavaScript/TypeScript (90% Ready)
```
Análises: 10 de 12 skills
  ✓ Bugs, segurança, performance
  ✗ Algumas análises de tipos limitadas (sem type hints)
Padrões: React, Angular, Node.js
```

#### Go (80% Ready)
```
Análises: 9 de 12 skills
  ✓ Bugs, segurança, alguns smells
  ✗ Análise de concorrência limitada
Padrões: Goroutines, microservices
```

#### Rust (75% Ready)
```
Análises: 9 de 12 skills
  ✓ Security, memory safety
  ✗ Lifetime analysis manual
Padrões: Systems programming, ownership
```

### Tier 3: Suporte Básico 🟡

#### PHP
```
Análises: 8 de 12 skills
Padrões: Laravel, Symfony
Limitações: Análise de tipos fraca
```

#### Ruby
```
Análises: 8 de 12 skills
Padrões: Rails, Sinatra
Limitações: Dynamic typing challenges
```

#### SQL/PL-SQL
```
Análises: 6 de 12 skills
  ✓ Detect-bugs, detect-vulnerabilities
  ✗ Refactoring sugestões limitadas
Foco: Query optimization, security
```

## Adaptação por Linguagem

### Detecção de Bugs

#### C# / .NET
```csharp
// Null Reference Pattern
if (user != null)
    email = user.Email.ToLower();  // ← DETECTS: Could still be null

// Race Condition Pattern
static private object obj;
```

#### Java
```java
// Null Reference Pattern
if (user != null)
    email = user.getEmail().toLowerCase();  // ← DETECTS

// Race Condition Pattern
static private Object obj;  // ← DETECTS: Unsynchronized access
```

#### Python
```python
# None Check Pattern
if user is not None:
    email = user.email.lower()  # ← DETECTS: Could still be None

# Thread Safety Pattern
obj = None  # ← DETECTS: Missing lock
```

#### JavaScript/TypeScript
```typescript
// Null Check Pattern
if (user != null)
    email = user.email?.toLowerCase();  // ← DETECTS: Optional chaining bypass

// Async Pattern
await Promise.all(promises);  // ← DETECTS: No error handling
```

### Detecção de Vulnerabilidades

#### SQL Injection Detection

**C# / .NET** (Entity Framework)
```csharp
// VULNERABLE
var sql = $"SELECT * FROM Users WHERE email = '{input}'";

// SAFE
context.Users.Where(u => u.Email == input);
```

**Java** (JDBC)
```java
// VULNERABLE
Statement stmt = conn.createStatement();
stmt.execute("SELECT * FROM users WHERE email = '" + input + "'");

// SAFE
PreparedStatement pstmt = conn.prepareStatement("SELECT * FROM users WHERE email = ?");
pstmt.setString(1, input);
```

**Python** (SQLAlchemy)
```python
# VULNERABLE
sql = f"SELECT * FROM users WHERE email = '{input}'"

# SAFE
session.query(User).filter(User.email == input)
```

#### XSS Detection

**JavaScript/React**
```jsx
// VULNERABLE
<div dangerouslySetInnerHTML={{__html: userInput}} />

// SAFE
<div>{userInput}</div>  // Auto-escaped
```

**Python/Django**
```python
# VULNERABLE
html = f"<h1>{user_input}</h1>"

# SAFE
from django.utils.html import escape
html = f"<h1>{escape(user_input)}</h1>"
```

### Performance Analysis

#### N+1 Query Patterns

**Entity Framework (C#)**
```csharp
// VULNERABLE: N+1
var users = context.Users.ToList();
foreach (var user in users)
    var roles = context.Roles.Where(r => r.UserId == user.Id).ToList();

// FIXED: Eager loading
var users = context.Users.Include(u => u.Roles).ToList();
```

**Hibernate (Java)**
```java
// VULNERABLE: N+1
List<User> users = session.createQuery("FROM User").list();
for (User user : users)
    List<Role> roles = session.createQuery("FROM Role WHERE userId = " + user.getId()).list();

// FIXED: Eager loading
List<User> users = session.createQuery("FROM User u JOIN FETCH u.roles").list();
```

**SQLAlchemy (Python)**
```python
# VULNERABLE: N+1
users = session.query(User).all()
for user in users:
    roles = session.query(Role).filter(Role.user_id == user.id).all()

# FIXED: Eager loading
users = session.query(User).options(joinedload(User.roles)).all()
```

### Code Smell Detection

#### God Class Patterns

**Métrica: Linhas/Métodos**

```
C# / .NET:     > 300 linhas, > 10 métodos → God Class
Java:          > 400 linhas, > 12 métodos → God Class
Python:        > 250 linhas, > 8 métodos  → God Class
JavaScript:    > 200 linhas, > 6 métodos  → God Class
```

### SOLID Assessment

#### Single Responsibility Principle

**C# Example**
```csharp
// VIOLATED: UserManager faz demais
class UserManager
{
    public void Authenticate() { }
    public void GetUser() { }
    public void SaveUser() { }
    public void SendEmail() { }
    public void LogActivity() { }
}

// FIXED: Separated concerns
class UserService { }
class EmailService { }
class LoggerService { }
```

**Python Example**
```python
# VIOLATED
class UserManager:
    def authenticate(self): pass
    def get_user(self): pass
    def save_user(self): pass
    def send_email(self): pass

# FIXED
class UserService: pass
class EmailService: pass
```

## Detecção de Linguagem Automática

```
Entrada: Arquivo ou caminho

Heurísticas de Detecção:

1. Extensão do arquivo (.cs → C#, .java → Java, etc)
2. Padrões de código específicos
3. Imports/requires
4. Keywords reservadas
5. Estrutura de projeto

Exemplo:
  Arquivo: UserManager.cs
    ├─ Extensão: .cs → C#
    ├─ Padrão: "async Task" → C# async
    ├─ Import: "using System.Data" → .NET
    ├─ Keyword: "class" → Orientado a objeto
    └─ Framework detectado: Entity Framework

Confiança: 99% (Language = C# .NET)
```

## Estratégia de Cobertura

### Fase 1: Production Ready (Now)
```
✅ C# / .NET (DNN Platform)
✅ Java
✅ Python
```

### Fase 2: Strong Support (Q3 2025)
```
⚠️ JavaScript/TypeScript → ✅
⚠️ Go → ✅
⚠️ Rust → ✅
```

### Fase 3: Extended Support (Q4 2025)
```
🟡 PHP → ⚠️
🟡 Ruby → ⚠️
🟡 SQL → ⚠️
```

### Fase 4: Community Support
```
🟡 Kotlin
🟡 Swift
🟡 C++
(Community contribuirá patterns)
```

## Customização por Linguagem

Se você deseja adicionar uma linguagem:

1. **Criar arquivo de patterns**
   ```
   .github/skills/patterns/[LANGUAGE].patterns.json
   ```

2. **Definir detecção**
   ```json
   {
     "language": "Go",
     "fileExtensions": [".go"],
     "keywords": ["package", "import", "func"],
     "bugPatterns": [...]
   }
   ```

3. **Validar com analyzer**
   ```
   Subagent: language-analyzer
   Tarefa: Validar patterns para Go
   ```

## Limitações Conhecidas

### Por Linguagem

**C# / .NET**
- [ ] Reflection análises limitadas
- [ ] LINQ complexo pode ser impreciso
- [ ] Async/await patterns ainda em evolução

**Java**
- [ ] Annotations podem ser ignoradas
- [ ] Reflection analysis é manual

**Python**
- [ ] Duck typing dificulta análise de tipos
- [ ] Decorators podem confundir
- [ ] Dynamic imports não capturados

**JavaScript/TypeScript**
- [ ] Type hints opcionais
- [ ] Prototype chain complexa
- [ ] Async/await promises

**Go**
- [ ] Concorrência (goroutines) é complexa
- [ ] Interface{} genéricas
- [ ] Error handling manual

**Rust**
- [ ] Lifetime analysis requer compilador
- [ ] Macro expansion é custom
- [ ] Unsafe blocks manual

## Roadmap

```
2025-05-21: C# / Java / Python (Production)
2025-06-30: TypeScript / Go / Rust (+90% coverage)
2025-09-30: PHP / Ruby / SQL (+80% coverage)
2025-12-31: Community expansion (Kotlin, Swift, C++)
```

## Como Contribuir Pattern

Se sua linguagem não está suportada:

1. **Abra issue** com exemplos
2. **Forneça patterns** de bugs/vulnerabilidades
3. **Forneça testes** (antes/depois)
4. **Criar PR** com patterns
5. **Code review** de especialista

---

**Última atualização**: 2025-05-21  
**Versão**: 1.0  
**Status**: ✅ Production Ready (Tier 1 languages)  
**Roadmap**: Expandir para 10+ languages em 2025
