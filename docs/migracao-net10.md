# Migração do Equinox de .NET 9 para .NET 10

Branch: `net10`. Escopo: só a migração. Nenhuma biblioteca foi trocada e nenhuma melhoria foi feita. Ajustes que não eram obrigatórios para compilar ou rodar ficaram de fora.

## Fontes oficiais
- https://learn.microsoft.com/aspnet/core/migration/90-to-100
- https://learn.microsoft.com/dotnet/core/compatibility/10
- https://learn.microsoft.com/aspnet/core/breaking-changes/10/overview
- https://learn.microsoft.com/ef/core/what-is-new/ef-core-10.0/breaking-changes

O guia pede três coisas:
1. Atualizar o `global.json`, se ele existir. Aqui não existe e não foi criado.
2. Trocar o TFM para `net10.0`.
3. Subir os pacotes `Microsoft.AspNetCore.*`, `Microsoft.EntityFrameworkCore.*` e `Microsoft.Extensions.*` para 10.0.x.

## O que mudou

### TFM
`net9.0` → `net10.0` nos 10 `.csproj` (`src/*` e `tests/Equinox.Tests.Architecture`).

### Pacotes
| Pacote | Antes | Depois | Motivo |
|---|---|---|---|
| `Microsoft.AspNetCore.*` (JwtBearer, Facebook, Google, Identity.EntityFrameworkCore, Identity.UI, Diagnostics.EntityFrameworkCore, Mvc.Razor.RuntimeCompilation) | 9.0.3 | 10.0.16 | Guia oficial |
| `Microsoft.EntityFrameworkCore`, `.SqlServer`, `.Sqlite`, `.Tools`, `.Design` | 9.0.3 | 10.0.16 | Guia oficial |
| `System.Formats.Asn1`, `System.Security.Cryptography.Pkcs`, `System.Security.Cryptography.Xml` | 9.0.3 | 10.0.16 | Pins da família do runtime, mesma regra |
| `Microsoft.VisualStudio.Web.CodeGeneration.Design` | 9.0.0 | 10.0.3 | Versão acompanha a do SDK |
| `Azure.Identity` | 1.13.2 | 1.17.1 | **Obrigatório.** O EF Core SqlServer 10 depende de `Microsoft.Data.SqlClient` 6.1.8, que exige `Azure.Identity >= 1.17.1`. Sem isso o restore falha com NU1605 (downgrade). Usei a versão mínima exigida. A licença continua MIT (conferida no nuspec). Aprovado pelo dono do projeto. |

### Pacotes que não mudaram
| Pacote | Versão |
|---|---|
| NetDevPack | 8.0.2 (FluentValidation 11.11.0 + NetDevPack.SimpleMediator 1.1.0) |
| FluentValidation | 11.11.0 |
| Swashbuckle.AspNetCore.* | 8.1.0 |
| Newtonsoft.Json | 13.0.3 |
| xunit, xunit.runner.visualstudio, coverlet.collector, Microsoft.NET.Test.Sdk, NetArchTest.Rules | atuais |
| Microsoft.VisualStudio.Azure.Containers.Tools.Targets | 1.21.2 |
| System.ComponentModel, System.ComponentModel.Annotations, System.Security.Claims | 4.3.0 / 5.0.0 / 4.3.0 |

Nenhum pacote de terceiro foi atualizado, então nenhuma licença mudou. O único pacote fora da família Microsoft.AspNetCore/EF que mudou foi o Azure.Identity, que também é da Microsoft e continua MIT.

### CI e documentação
- `.github/workflows/dotnet-core.yml`: `dotnet-version: 10.0.x`. As versões das actions não mudaram.
- `CLAUDE.md`, `docs/arquitetura.md` e `README.md` agora citam `net10.0` / ASP.NET 10.0.
- Os Dockerfiles foram migrados para .NET 10 depois, junto com o `docker-compose.yml` (item 13 do `docs/melhorias.md`).

## Breaking changes avaliados (nenhum exigiu mudança de código)
| Item da doc | Situação no Equinox |
|---|---|
| Razor runtime compilation obsoleta (ASPDEPR003) | O pacote é referenciado, mas `AddRazorRuntimeCompilation` não é chamado. Não gera aviso. |
| WebHostBuilder/IWebHost obsoletos (ASPDEPR004/008) | Os dois `Program.cs` usam `WebApplication.CreateBuilder`. `IdentityHostingStartup` usa `IWebHostBuilder`, que não está obsoleto. |
| Login por cookie não redireciona mais em endpoints de API | A API usa JwtBearer como esquema padrão (`AspNetIdentityConfig.cs:87`), então já respondia 401. Confirmado: `POST /customer` sem token → 401. |
| WithOpenApi, IActionContextAccessor, KnownNetworks, IExceptionHandler | Não são usados. |
| EF 10: tipo `json` / compat level 170 | Não usa `UseAzureSql` nem compat level. |
| EF 10: collections parametrizadas, nomes de parâmetro SQL | Só muda o SQL gerado. |
| Microsoft.Data.Sqlite: DateTimeOffset/DateTime e UTC | `LockoutEnd` é gravado com offset, e os `DateTime` são gravados sem offset. Login e histórico do event store testados sem diferença. |
| Restore audita pacotes transitivos | Gera os avisos NU1901 descritos abaixo, que não quebram o build. |

## Resultado da verificação
- `dotnet build --configuration Release`: **ok**, sem avisos de compilação (CS, ASPDEPR, SYSLIB).
- `dotnet test`: **7/7 passaram** (net10.0).
- Site (`dotnet watch`, SQLite fora do repo):
  - As migrations foram aplicadas sem `PendingModelChangesWarning`, ou seja, o EF 10 não vê diferença entre o modelo e as migrations.
  - `/` e `/sobre` responderam 200.
  - Login com `teste@teste.com` funcionou (302 para `/`).
  - Funcionaram também a listagem, o cadastro, os detalhes e a edição de cliente, além do histórico (event store).
- API (`--no-launch-profile`, Development): `/swagger` abre e o `swagger.json` é gerado (OpenAPI 3.0.4) com o Swashbuckle 8.1.0. `/manage/info` e `POST /customer` sem token → 401. Os endpoints que usam o banco não foram testados, porque a API usa LocalDB e fora do Windows continua dando 500, como antes.

## Pendência (resolvida em 10/12/2026)
O caminho SQL Server da API (EF Core SqlServer 10.0.16 + `Microsoft.Data.SqlClient` 6.1.8, que subiu de major) foi validado com o `docker-compose.yml`. A API rodou em Staging contra o SQL Server 2022 em container, num Mac arm64. Resultados:
- `GET /customer` → 200.
- `POST /account/enter` → JWT.
- `POST`, `PUT` e `DELETE /customer` → 204.
- `GET /customer/history/{id}` → eventos gravados no SQL Server.
- Usuário sem claims → 403.
- Log sem `fail:`.

Detalhes no item 13 do `docs/melhorias.md`.

## Avisos que restaram (não corrigidos de propósito, por não serem migração)
- **NU1510** em `System.ComponentModel`, `System.Security.Claims` (Domain) e `System.Formats.Asn1` (Infra.Data): os pacotes já vêm no framework e podem ser removidos.
- **NU1901** (baixa severidade, GHSA-g4vj-cjjj-v7hg) em `NuGet.Packaging`/`NuGet.Protocol` 6.12.1. Eles chegam de forma transitiva pelo `Microsoft.VisualStudio.Web.CodeGeneration.Design` 10.0.3, o pacote de scaffolding que só é usado em tempo de design.
