# Roteiro de Dinâmicas: Compartilhamento de Conhecimento em Desenvolvimento

## 1. Lightning Talks Rotativas

### Objetivo
Promover troca rápida e eficiente de conhecimento técnico entre os membros do time, incentivando protagonismo e diversidade de temas.

### Tempo estimado
30 a 60 minutos (varia conforme o tamanho do time)

### Materiais necessários
- Computador com projetor (presencial) ou ferramenta de reunião online (remoto)
- Timer
- Ferramenta de votação (ex: Mentimeter, Kahoot, Google Forms)
- Lista de temas (opcional)

### Passo a passo

#### 1. Preparação (prévia)
- Comunique a dinâmica com antecedência e sugira os temas possíveis: `.NET C#, Angular, arquitetura de software, padrões de projeto, arquitetura limpa, single-spa, APIs REST`.
- Cada participante deve preparar uma apresentação curta (3 a 5 minutos) sobre um tema de sua escolha.
- Dê exemplos do que apresentar: dica rápida, problema solucionado, demonstração de código, experiência real, etc.

#### 2. Execução (durante a reunião)
1. Apresente o objetivo da dinâmica e regras:
   - Tempo máximo por apresentação: 5 minutos.
   - 2 minutos para perguntas rápidas após cada apresentação.
   - Incentivo à objetividade e exemplos práticos.

2. Sorteie ou defina a ordem das apresentações.

3. Cada participante faz sua Lightning Talk.

4. Após cada apresentação, abra para perguntas rápidas (máximo 2 minutos por talk).

5. Ao final, todos votam na talk mais útil, mais criativa e/ou mais divertida.

6. Parabenize todos e premie (simbolicamente) os destaques.

### Exemplos práticos de temas

#### Exemplo 1: .NET C# – "Async/Await na prática"
- Demonstre um caso real de uso de métodos assíncronos para melhorar a performance de uma chamada de API externa.
- Mostre um trecho de código antes e depois do uso de `async/await`.

#### Exemplo 2: Angular – "O que é e como usar Guards"
- Explique a função dos Guards em rotas.
- Exemplifique criando um AuthGuard simples para proteger rotas de usuários não autenticados.

#### Exemplo 3: Arquitetura de Software – "O que são e para que servem camadas"
- Explique o conceito de camadas (apresentação, domínio, infraestrutura).
- Mostre um diagrama básico e relacione com um projeto do time.

#### Exemplo 4: Padrões de Projeto – "Implementando Singleton em C#"
- Explique o padrão Singleton e por que usá-lo.
- Mostre um exemplo prático em código.

#### Exemplo 5: Arquitetura Limpa – "Separando regras de negócio"
- Mostre como aplicar o conceito de Use Cases e Entities separados das camadas externas.
- Dê exemplos de classes de domínio puras.

#### Exemplo 6: Single-spa – "Microfrontends na prática"
- Explique o conceito de microfrontends.
- Mostre como registrar dois apps Angular diferentes em um projeto single-spa.

#### Exemplo 7: APIs REST – "Boas práticas de versionamento"
- Fale sobre a importância do versionamento de APIs.
- Exemplifique URLs versionadas (`/api/v1/resource`) e uso de headers.

---

## 2. Corrida dos Patterns

### Objetivo
Aprofundar o entendimento de padrões de projeto/arquitetura de forma dinâmica, prática e colaborativa.

### Tempo estimado
40 a 60 minutos (ajuste conforme o número de duplas/trios).

### Materiais necessários
- Cartões impressos ou lista digital de padrões de projeto/arquitetura
- Quadro branco, papel ou ferramenta de diagramação (Miro, Jamboard, etc)
- Timer

### Passo a passo

#### 1. Preparação (prévia)
- Liste padrões de projeto e arquitetura relevantes: Singleton, Factory, Repository, Observer, Adapter, Clean Architecture, CQRS, etc.
- Separe o time em duplas ou trios.
- Explique o objetivo: cada grupo vai sortear um padrão e tem poucos minutos para explicar e exemplificar, de forma didática.

#### 2. Execução
1. Cada grupo sorteia um cartão/padrão.

2. Todos têm 10 minutos para:
   - Explicar o padrão de forma simples.
   - Exemplificar com código, diagrama ou analogia, preferencialmente relacionado ao stack do time (.NET, Angular, etc).

3. Cada grupo apresenta sua explicação e exemplo em até 5 minutos.

4. Após cada apresentação, time faz perguntas ou sugere outros contextos de uso.

5. No final, todos votam na apresentação mais didática e no exemplo mais criativo.

6. Registre as explicações e exemplos em um mural digital.

### Exemplos práticos de padrões

#### Exemplo 1: **Singleton (.NET C#)**
- **Explicação:** Garante uma única instância de uma classe durante a execução do app.
- **Exemplo prático:** Gerenciador de configuração da aplicação (exibe trecho de código em C#).

```csharp
public class ConfigManager
{
    private static ConfigManager instance;
    private static readonly object _lock = new object();

    private ConfigManager() {}

    public static ConfigManager Instance
    {
        get
        {
            lock (_lock)
            {
                if (instance == null)
                    instance = new ConfigManager();
                return instance;
            }
        }
    }
}
```

#### Exemplo 2: **Repository Pattern (.NET C#)**
- **Explicação:** Isola a lógica de acesso a dados do restante da aplicação.
- **Exemplo prático:** Interface `IUserRepository` e implementação concreta usando Entity Framework.

```csharp
public interface IUserRepository
{
    User GetById(int id);
    void Add(User user);
}

public class UserRepository : IUserRepository
{
    private readonly AppDbContext _context;
    public UserRepository(AppDbContext context) { _context = context; }

    public User GetById(int id) => _context.Users.Find(id);
    public void Add(User user) => _context.Users.Add(user);
}
```

#### Exemplo 3: **Observer (Angular)**
- **Explicação:** Permite que múltiplos componentes sejam notificados automaticamente quando um dado muda.
- **Exemplo prático:** Uso de `Subject` em um serviço Angular para notificar componentes sobre login/logout.

```typescript
@Injectable({providedIn: 'root'})
export class AuthService {
  private loginStatus = new Subject<boolean>();
  loginStatus$ = this.loginStatus.asObservable();

  login() { /* ... */ this.loginStatus.next(true); }
  logout() { /* ... */ this.loginStatus.next(false); }
}
```

#### Exemplo 4: **Clean Architecture**
- **Explicação:** Separação rigorosa das regras de negócio das dependências externas (UI, banco, frameworks).
- **Exemplo prático:** Diagrama mostrando camadas (Entities, Use Cases, Interface Adapters, Frameworks & Drivers).

#### Exemplo 5: **Factory Pattern**
- **Explicação:** Centraliza a criação de objetos, permitindo variação sem alterar quem consome.
- **Exemplo prático:** Um serviço Angular que decide qual instância de API usar conforme o ambiente.

```typescript
@Injectable({providedIn: 'root'})
export class ApiFactory {
  createApiClient(): ApiClient {
    if (environment.production) {
      return new ProductionApiClient();
    } else {
      return new MockApiClient();
    }
  }
}
```

#### Exemplo 6: **Adapter Pattern**
- **Explicação:** Permite que interfaces incompatíveis trabalhem juntas.
- **Exemplo prático:** Um adapter que converte o formato de resposta de uma API para o padrão esperado pela aplicação.

---

## Dicas Finais

- Incentive perguntas, curiosidade e respeito ao tempo de fala.
- Registre os melhores exemplos e explicações em um local acessível (wiki, mural digital).
- Repita as dinâmicas periodicamente para fortalecer a cultura de compartilhamento.

---
