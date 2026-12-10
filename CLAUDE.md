# CLAUDE.md

Este arquivo orienta o Claude Code (claude.ai/code) ao trabalhar neste repositório.

## Comandos

```bash
dotnet build                                            # CI: dotnet build --configuration Release
dotnet test                                             # único projeto: tests/Equinox.Tests.Architecture
dotnet test --filter "FullyQualifiedName~DomainTests"   # uma classe (ou ~Classe.Metodo para um teste)
```

Os projetos são `net10.0`: é preciso ter o SDK e o runtime .NET 10.

**Site** (sempre com `dotnet watch`, em segundo plano):
```bash
DOTNET_WATCH_SUPPRESS_LAUNCH_BROWSER=1 dotnet watch --project src/Equinox.UI.Web
```
Rode com `run_in_background` e monitore a saída até aparecer `Now listening on` (https://localhost:61666). Se aparecer `Unhandled exception` ou erro de build, pare. Em Development, o site usa SQLite (`src/Equinox.UI.Web/EquinoxProject.db`), aplica as migrations e semeia o banco sozinho. Para não sujar o repositório, aponte o banco para fora com `ConnectionStrings__DefaultConnection="Data Source=/caminho/fora/equinox.db"`.

**API**:
```bash
ASPNETCORE_ENVIRONMENT=Development ASPNETCORE_URLS="https://localhost:5001" \
  dotnet run --project src/Equinox.Services.Api --no-launch-profile
```
Use `--no-launch-profile` porque o perfil "Self Hosted" é inválido (`dotnetRunMessages` é string). Sem ele, a API cai em Production e quebra em `AddJwtSupport` (sem `AppSettings`). O Swagger fica em `/swagger`. A API sempre usa SQL Server. Com o LocalDB do appsettings, só funciona no Windows; fora dele, use o Docker abaixo.

**Docker** (desenvolvimento; funciona no Mac arm64):
```bash
cp .env.example .env     # preencha SA_PASSWORD (senha forte; o .env não é versionado)
docker compose up -d --build
```
- `sqlserver` (porta 1433): roda emulado em amd64. No Docker Desktop, ligue "Use Rosetta for x86_64/amd64 emulation".
- `db-init`: roda `sql/GenerateDataBase.sql` (idempotente, com o usuário semeado) e termina.
- `api` em http://localhost:5080: ambiente Staging, SQL Server nos 3 contextos.
- `web` em http://localhost:5081: ambiente Development, SQLite no volume `web-data`.
- Os containers só têm HTTP (porta 8080). O aviso "Failed to determine the https port" no log é esperado.

Usuário semeado: `teste@teste.com` (senha `Teste@123`), com o claim `Customers: Write,Remove`. Usuários criados pelo Register ou por `/account/new` não recebem claims e levam 403 ao gravar clientes.

## Convenções

- Textos da interface (views, mensagens de validação, títulos) sempre em português. Ainda há textos antigos em inglês: traduza o que você tocar.
- Mensagens de commit em português.
- As permissões são claims com valores separados por vírgula (`[CustomAuthorize("Customers", "Write")]`), não roles.
- Os tipos base (`Entity`, `Command`, `CommandHandler`, `IMediatorHandler`) vêm do pacote NetDevPack. O mediator é o `NetDevPack.SimpleMediator`, e o mapeamento ViewModel ↔ entidade é manual (`Application/Extensions`).
- Cada novo comando ou evento precisa ser registrado à mão em `NativeInjectorBootStrapper.cs`, porque não há varredura de assembly.
- O `.editorconfig` transforma em erro de build: `using` não usado, atribuição não usada e valor de expressão descartado.

## Antes de alterar

- **Não adicione nem atualize pacotes NuGet sem minha autorização.** Isso inclui trocar NetDevPack/SimpleMediator por MediatR, AutoMapper etc.
- **Não faça commits sem que eu peça.**
- Ao mudar camadas, referências entre projetos, o fluxo comando → evento → banco ou o Identity, consulte antes o `docs/arquitetura.md`.
- Rode `dotnet test` depois de mudar dependências ou criar tipos. Os testes NetArchTest barram, por exemplo, Domain referenciando outros projetos `Equinox.*`, interfaces sem `I` e classes `Base*` não abstratas.
- Migrations: são três contextos (`EquinoxContext`, `EventStoreSqlContext`, `EquinoxIdentityContext`), e as existentes foram geradas para SQLite. Use `--startup-project src/Equinox.UI.Web --context <Contexto>`.
- Ignore o `src/Equinox.UI.Web/Data/ApplicationDbContext.cs` (scaffolding sem uso).
- Ao adicionar um projeto referenciado pela API ou pelo site, inclua o `.csproj` dele nas linhas `COPY` do Dockerfile correspondente (o `restore` roda antes do `COPY src/`).
- Nenhum pacote novo, nem troca de versão major, sem me perguntar antes. Veja "Dependências".
- Com o site rodando em `dotnet watch`, pare o watch antes de `dotnet build` ou `dotnet test` e suba de novo depois: o site no ar trava arquivo (erro MSB3027).

## Arquitetura

Consulte o `docs/arquitetura.md` (camadas, dependências entre projetos, fluxos do site e da API, Identity e pontos em aberto) quando a tarefa envolver mais de uma camada ou autenticação/autorização.
