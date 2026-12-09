# Arquitetura do Equinox

Guia de uma página para quem chega hoje no projeto. Os caminhos são relativos à raiz do repositório; `arquivo:N` indica a linha. Tudo aqui foi conferido no código em 07/12/2026 (branch `feature/pagina-sobre`).

## Projetos da solution

Todos os projetos têm `<TargetFramework>net9.0</TargetFramework>` (ex.: `src/Equinox.UI.Web/Equinox.UI.Web.csproj:3`). As pastas de camada vêm de `Equinox.sln` (`NestedProjects`).

- **Equinox.UI.Web** (1 - Presentation): site MVC + Razor Pages do Identity; CRUD de clientes em `src/Equinox.UI.Web/Controllers/CustomerController.cs`.
- **Equinox.Services.Api** (2 - Services): Web API REST com Swagger e login JWT; `src/Equinox.Services.Api/Controllers/CustomerController.cs` e `AccountController.cs`.
- **Equinox.Application** (3 - Application): `CustomerAppService` converte ViewModel em comando e lê o histórico de eventos (`src/Equinox.Application/Services/CustomerAppService.cs`).
- **Equinox.Domain** (4 - Domain): entidade `Customer`, comandos, validações FluentValidation, eventos e `ICustomerRepository`.
- **Equinox.Domain.Core** (4 - Domain): só `StoredEvent` e `IEventStore` (`src/Equinox.Domain.Core/Events/`).
- **Equinox.Infra.Data** (5.1 - Data): EF Core (`EquinoxContext`, `EventStoreSqlContext`), repositórios, `SqlEventStore` e migrations.
- **Equinox.Infra.CrossCutting.Bus** (5.2 - CrossCutting): `InMemoryBus`, que envia comandos e publica eventos pelo mediator.
- **Equinox.Infra.CrossCutting.Identity** (5.2 - CrossCutting): configuração do ASP.NET Identity, JWT, `IdentityDbContext` e o filtro `CustomAuthorize`.
- **Equinox.Infra.CrossCutting.IoC** (5.2 - CrossCutting): registra as dependências (`src/Equinox.Infra.CrossCutting.IoC/NativeInjectorBootStrapper.cs`).
- **Equinox.Tests.Architecture** (6 - Tests): 7 testes NetArchTest. Todos passam: rodei `dotnet test` em 07/12/2026.

`Entity`, `Event`, `Command`, `CommandHandler`, `IMediatorHandler` e o mediator não estão neste repositório. Eles vêm do pacote **NetDevPack** (`src/Equinox.Domain.Core/Equinox.Domain.Core.csproj`).

## Quem depende de quem

As setas são `ProjectReference` diretas. O projeto de testes referencia os 9 projetos (`tests/Equinox.Tests.Architecture/Equinox.Tests.Architecture.csproj:27-35`) e ficou fora do diagrama.

```mermaid
graph TD
    Web["Equinox.UI.Web"] --> App["Equinox.Application"]
    Web --> Identity["Infra.CrossCutting.Identity"]
    Web --> IoC["Infra.CrossCutting.IoC"]
    Api["Equinox.Services.Api"] --> App
    Api --> Bus["Infra.CrossCutting.Bus"]
    Api --> Identity
    Api --> IoC
    IoC --> App
    IoC --> Domain["Equinox.Domain"]
    IoC --> Data["Infra.Data"]
    App --> Domain
    App --> Data
    Data --> Domain
    Data --> Identity
    Identity --> Domain
    Domain --> Core["Equinox.Domain.Core"]
    Domain --> Bus
    Bus --> Core
```

Arquivos de onde saem as setas: `Equinox.UI.Web.csproj:25-27`, `Equinox.Services.Api.csproj:23-26`, `Equinox.Infra.CrossCutting.IoC.csproj:9-11`, `Equinox.Application.csproj:7-8`, `Equinox.Infra.Data.csproj:7-8`, `Equinox.Infra.CrossCutting.Identity.csproj:7`, `Equinox.Domain.csproj:7-8`, `Equinox.Infra.CrossCutting.Bus.csproj:7`.

Três setas fogem do desenho "limpo" esperado:
- **Application → Infra.Data** tem uso real no código. `IEventStoreRepository` mora em Infra.Data, e `CustomerAppService.cs:10,18` o usa.
- **Infra.Data → Identity** também tem uso real. `SqlEventStore` grava o usuário logado via `IAspNetUser` (`src/Equinox.Infra.Data/EventSourcing/SqlEventStore.cs:2,12`).
- **Domain → Domain.Core** e **Domain → Bus** existem só no csproj (`Equinox.Domain.csproj:7-8`). Nenhum `.cs` de `src/Equinox.Domain` usa tipos `Equinox.*` fora do próprio Domain, e por isso `DomainTests.cs` passa. Mesmo assim, a referência a Domain.Core é necessária. O Domain usa tipos do NetDevPack (`Customer : Entity` em `src/Equinox.Domain/Models/Customer.cs:2,6`, `CommandHandler` em `CustomerCommandHandler.cs:8`, `IUnitOfWork` em `ICustomerRepository.cs:5`), mas não declara o pacote. O NetDevPack chega de forma transitiva por `Equinox.Domain.Core.csproj:7`. Se você remover essa referência, o Domain para de compilar.

## Pontos de entrada

As portas não aparecem em nenhum dos `Program.cs`. Elas vêm só de `Properties/launchSettings.json`.

| | Site (`src/Equinox.UI.Web/Program.cs`) | API (`src/Equinox.Services.Api/Program.cs`) |
|---|---|---|
| Configuração de serviços | `AddMvcConfiguration` → `AddDatabaseConfiguration` → `AddWebIdentityConfiguration` → `AddDependencyInjectionConfiguration` (`Program.cs:7-10`) | `AddApiConfiguration` → `AddDatabaseConfiguration` → `AddApiIdentityConfiguration` → `AddSwaggerConfiguration` → `AddDependencyInjectionConfiguration` (`Program.cs:8-12`) |
| Pipeline | HTTPS, arquivos estáticos, autenticação/autorização; rota MVC padrão + Razor Pages (`Program.cs:27-34`) | HTTPS, CORS liberado para qualquer origem, autenticação/autorização, controllers + `MapIdentityApi<IdentityUser>()`, Swagger (`Program.cs:17-30`) |
| Banco | SQLite em Development, SQL Server nos demais (`Configurations/DatabaseConfig.cs:12-28`) | Sempre SQL Server (`Configurations/DatabaseConfig.cs:12-16`) |
| Migrations/seed | `app.UseDbSeed()` (`Program.cs:37`): migra os 3 contextos e semeia dados só em Development ou no ambiente "Docker" (`Configurations/DbMigrationHelpers.cs:30-36`) | Não roda migrations |
| Porta "Self Hosted" (`dotnet run`) | https 61666 / http 61093 (`launchSettings.json:43`) | https 5001 / http 5000, abre `/swagger` (`launchSettings.json:44`) |
| Porta IIS Express | http 10262 / ssl 44314 (`launchSettings.json:6-7`) | http 59223 / ssl 44389 (`launchSettings.json:6-7`) |
| Docker | `EXPOSE 80/443`, mas imagem `dotnet/aspnet:6.0` (`Dockerfile:3-6`) | Mesmo caso (`Dockerfile:3-6`) |

Pontos de atenção:
- Os Dockerfiles usam .NET 6 e os projetos usam `net9.0`, então devem estar desatualizados.
- O último commit trocou os textos do site para ".NET 10", mas o alvo de compilação continua `net9.0`. O `AGENTS.md` manda instalar o SDK 9.0, o que bate com os csproj. Fora isso, o arquivo só trata de setup e não diz nada sobre arquitetura.
- O `appsettings.json` base dos dois apps não tem `DefaultConnection`, e o da API não tem `AppSettings`. Em Production, `AddJwtSupport` leria `SecretKey` nulo (`AspNetIdentityConfig.cs:84-85`).
- A API em Development deve falhar no banco do Identity. Nesse ambiente o Identity usa SQLite (`AspNetIdentityConfig.cs:42-46`), mas a connection string da API é de SQL Server LocalDB (`src/Equinox.Services.Api/appsettings.Development.json:3`). LocalDB só existe no Windows, então no macOS só o site sobe "de primeira", com SQLite (`src/Equinox.UI.Web/appsettings.Development.json:3`).

## Fluxo do site (cadastro de um cliente até o banco)

1. `POST customer-management/register-new` exige o claim `Customers` com o valor `Write` (`src/Equinox.UI.Web/Controllers/CustomerController.cs:41-43`). O antiforgery é global (`Configurations/MvcConfig.cs:19`).
2. O controller valida o `ModelState` e chama `ICustomerAppService.Register` (`CustomerController.cs:45-47`).
3. `CustomerAppService.Register` converte a ViewModel em `RegisterNewCustomerCommand` e chama `IMediatorHandler.SendCommand` (`CustomerAppService.cs:34-38`).
4. A implementação de `IMediatorHandler` é o `InMemoryBus` (`NativeInjectorBootStrapper.cs:27`). Ele repassa o comando ao mediator (`InMemoryBus.cs:23-26`), que entrega a `CustomerCommandHandler` (`NativeInjectorBootStrapper.cs:38`).
5. O handler valida o comando com FluentValidation (`RegisterNewCustomerCommand.cs:15-19`) e confere se o e-mail já existe. Depois anexa `CustomerRegisteredEvent`, faz `_customerRepository.Add` e chama `Commit(UnitOfWork)` (`src/Equinox.Domain/Commands/CustomerCommandHandler.cs:20-37`).
6. `EquinoxContext.Commit` **primeiro** publica os eventos de domínio e **depois** chama `SaveChangesAsync` (`src/Equinox.Infra.Data/Context/EquinoxContext.cs:41-56`).
7. Cada evento passa por `InMemoryBus.PublishEvent`. O `SqlEventStore` serializa o evento com Newtonsoft e grava `StoredEvent` por um contexto separado, com `SaveChanges` próprio (`InMemoryBus.cs:15-21`, `SqlEventStore.cs:20-37`, `src/Equinox.Infra.Data/Repository/EventSourcing/EventStoreSQLRepository.cs:25-29`). Em seguida chama `CustomerEventHandler`, que hoje não faz nada (`src/Equinox.Domain/Events/CustomerEventHandler.cs`).
8. Só então o `Customer` é salvo (`DbSet Customers`, `EquinoxContext.cs:25`).

Os três contextos usam a mesma `DefaultConnection`, mas o evento e o cliente são gravados em transações diferentes. Se o `SaveChangesAsync` final falhar, o `StoredEvent` já estará gravado.

## Fluxo da API (requisição até o banco, com autenticação)

1. **Obter token.** `POST /account/new` cria o usuário, e `POST /account/enter` faz login com `PasswordSignInAsync`. As duas rotas devolvem um JWT montado por `JwtBuilder` (`src/Equinox.Services.Api/Controllers/AccountController.cs:27-89`). O token é assinado com HMAC-SHA256 usando `AppSettings:SecretKey` e leva os claims e roles do usuário (`src/Equinox.Infra.CrossCutting.Identity/API/JwtBuilder.cs:46-90`).
2. **Validar token.** `AddJwtSupport` define JwtBearer como esquema padrão e valida chave, issuer e audience (`AspNetIdentityConfig.cs:79-104`). O Swagger aceita `Authorization: Bearer {token}` (`Configurations/SwaggerConfig.cs:24-47`).
3. **Autorizar.** `POST /customer` exige o claim `Customers` contendo `Write` (`src/Equinox.Services.Api/Controllers/CustomerController.cs:34-39`). Sem autenticação o retorno é 401, e sem o claim é 403 (`src/Equinox.Infra.CrossCutting.Identity/Authorization/RequerimentClaimFilter.cs:16-28`). Os GETs são anônimos.
4. **Até o banco.** Daqui em diante o caminho é o mesmo do site: `CustomerAppService.Register` → `InMemoryBus` → `CustomerCommandHandler` → `EquinoxContext.Commit` (passos 3–8 acima). O resultado volta por `CustomResponse`: 200, ou 400 com as mensagens de validação (`Controllers/ApiController.cs:12-23`).

Existe uma segunda superfície de autenticação. `MapIdentityApi<IdentityUser>()` (`Program.cs:28`) expõe `/register`, `/login`, `/refresh` e outras rotas, que o Swagger esconde de propósito (`SwaggerConfig.cs:50-77`).

## Identity

- **Onde é configurado:** `src/Equinox.Infra.CrossCutting.Identity/Configuration/AspNetIdentityConfig.cs`.
  - O site usa `AddWebIdentityConfiguration`: `AddIdentity` com cookies e a UI padrão, mais login com Facebook e Google lido de `Authentication:*` (`:30-38`, `:69-77`, `:114-131`).
  - A API usa `AddApiIdentityConfiguration`: `AddIdentityApiEndpoints`, roles e JWT (`:20-28`, `:57-67`, `:79-104`).
  - As páginas Login, Register e Logout do site foram sobrescritas em `src/Equinox.UI.Web/Areas/Identity/Pages/Account/`.
- **Onde ficam os usuários:** em `EquinoxIdentityContext : IdentityDbContext` (`src/Equinox.Infra.CrossCutting.Identity/Data/EquinoxIdentityContext.cs:10-13`), nas tabelas `AspNetUsers`, `AspNetUserClaims` e demais (`Migrations/20250408033115_SQLite.cs:29,75`). Esse contexto usa a mesma `DefaultConnection` dos dados de negócio.
  - `src/Equinox.UI.Web/Data/ApplicationDbContext.cs` e suas migrations são restos de scaffolding e não são registrados em lugar nenhum.
  - `Areas/Identity/IdentityHostingStartup.cs` está vazio.
- **Onde ficam as permissões:** são **claims**, não roles. Ficam em `AspNetUserClaims` no formato `Customers = "Write,Remove"`, e o valor é separado por vírgula (`Authorization/CustomAuthorizationValidation.cs:8-14`).
  - O único lugar que concede esse claim é o seed do site: usuário `teste@teste.com` com `Customers: Write,Remove` (`src/Equinox.UI.Web/Configurations/DbMigrationHelpers.cs:49-70`).
  - Um usuário criado por `/account/new` ou pela tela Register não recebe claim nenhum. Ele faz login, mas recebe 403 ao cadastrar clientes.
  - Roles são registradas (`AddRoles`) e entram no JWT, mas nenhum código cria ou exige uma role.

## O que eu ainda não sei

- **Se os tokens de `MapIdentityApi` funcionam nos controllers.** `AddJwtSupport` roda depois de `AddIdentityApiSupport` e redefine o esquema padrão para JwtBearer. Pela leitura do código, `[Authorize]` provavelmente aceita só o JWT de `/account/enter`. Não testei.
- **O que `CommandHandler.Commit` faz por dentro.** A classe vem do NetDevPack. Presumo que chame `IUnitOfWork.Commit()` e converta falha em erro, mas o código não está neste repositório.
- **A senha do usuário semeado.** O código só tem o hash (`DbMigrationHelpers.cs:58`).
- **Quando o ambiente "Docker" é usado.** `DbMigrationHelpers.cs:30` o testa, mas nenhum perfil de `launchSettings.json` nem Dockerfile define `ASPNETCORE_ENVIRONMENT=Docker`.
- **Se as migrations servem para SQL Server.** As migrations versionadas foram geradas para SQLite (`*_SQLite.cs`), e não sei se rodam sem ajuste nos ambientes que usam SQL Server. Também não sei para que serve hoje `sql/GenerateDataBase.sql`, de 2016.
- **Como staging e produção são configurados.** O repositório não tem pipeline nem infraestrutura, e os `appsettings` de Staging e Testing apontam para LocalDB.
- **Se a API sobe em Development.** Não executei a API nem o site. A divergência SQLite/LocalDB vem da leitura do código.
