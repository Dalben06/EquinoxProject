# Melhorias: triagem

Revisão do repositório inteiro feita em 08/12/2026, na branch `feature/pagina-sobre`, só com leitura de código (sem build, testes ou execução). Os caminhos são relativos à raiz, e `arquivo:N` indica a linha naquela data.

A coluna **Padrão** marca o que toca uma convenção do `CLAUDE.md` (fluxo comando → evento → banco, permissões por claims, NetDevPack, textos em português). Os itens estão numerados do menos para o mais arriscado.

## Resumo

| Situação | Itens |
|---|---|
| Aplicadas | 1, 2, 3, 13 |
| Adiadas para depois da migração do .NET | 4, 5, 6 |
| Adiadas sem prazo | 7, 8, 9, 14 |
| Recusadas | 10, 11, 12 |

## Aplicadas

Aplicadas em 08/12/2026, uma por vez. Depois de cada uma, o build passou sem erros e os 7 testes passaram.

| # | Arquivo:linha | Problema | O que fazer | Risco | Ganho | Padrão |
|---|---|---|---|---|---|---|
| 1 | `src/Equinox.UI.Web/Views/Customer/Index.cshtml:117-128` | **XSS armazenado.** O modal de histórico concatena `change.name`, `change.email` etc. em HTML e injeta com `.html()`. Um cliente com o nome `<img src=x onerror=...>` (cabe nos 100 caracteres) executa script em quem abrir o histórico. | Montar as células com `$("<td>").text(...)`, ou escapar cada campo antes de concatenar. | **Baixo**: só muda o JS da view. | **Alto**: fecha uma falha explorável. Somada ao item 9, qualquer visitante pode se cadastrar e plantar o script. | — |
| 2 | `src/Equinox.Application/EventSourcedNormalizers/CustomerHistory.cs:11,15` | **Estado estático compartilhado entre requisições.** `HistoryData` é `static` e é recriado a cada chamada. Requisições simultâneas misturam listas, e o histórico de um cliente pode sair na resposta de outro. | Trocar por uma lista local passada ao `CustomerHistoryDeserializer` (ou devolvida por ele) e remover a propriedade estática. | **Baixo**: refatoração local, sem mudança de contrato. | **Alto**: elimina condição de corrida e vazamento de dados pessoais entre usuários. | — |
| 3 | `src/Equinox.UI.Web/Areas/Identity/Pages/Account/Login.cshtml.cs:84` | `lockoutOnFailure: false`: o login do site não bloqueia após senhas erradas, o que permite força bruta. A API já usa `true` (`src/Equinox.Services.Api/Controllers/AccountController.cs:61`). | Passar `true`, deixar as opções de lockout explícitas e traduzir a mensagem. | **Baixo**: um usuário legítimo pode ficar bloqueado por alguns minutos. | **Médio**: proteção básica contra adivinhação de senha. | — |

No item 3, as opções de lockout não ficaram explícitas, porque isso exigiria mexer no `AspNetIdentityConfig.cs`, um arquivo fora do item. Valem os padrões do Identity: 5 tentativas e 5 minutos de bloqueio. O usuário semeado tem `LockoutEnabled = false` e nunca é bloqueado.

### 13. API contra SQL Server em Docker (aplicado em 10/12/2026)

Antes, no Mac, `GET /customer` dava 500 (`LocalDB is not supported`), e os Dockerfiles estavam em .NET 6 com caminhos de `COPY` errados. O que foi feito, sem mudar código C# nem pacotes:

| Arquivo | Mudança |
|---|---|
| `src/Equinox.Services.Api/Dockerfile`, `src/Equinox.UI.Web/Dockerfile` | `sdk:10.0` com `--platform=$BUILDPLATFORM` e `-a $TARGETARCH` (multi-arch, nativo em arm64); copia todos os csproj antes do `restore`; final `aspnet:10.0`, porta 8080, usuário não-root. O do site cria `/data` para o SQLite. |
| `docker-compose.yml` (novo) | `sqlserver` (2022, `linux/amd64`, emulado no Mac via Rosetta), `db-init` (roda o script e termina), `api` (Staging, porta 5080) e `web` (Development + SQLite em volume, porta 5081). |
| `sql/GenerateDataBase.sql` | Regerado com `dotnet ef dbcontext script` (EF 10) para os 3 contextos. UTF-8/LF, idempotente, `QUOTED_IDENTIFIER ON` (exigido pelos índices filtrados do Identity) e seed de `teste@teste.com` com `Customers: Write,Remove`. |
| `.env.example`, `.gitignore`, `.dockerignore` | A senha do `sa` fica só no `.env` local; `*.db`, `.env*`, `docs`, `sql` e `tests` saem do contexto de build. |

**Verificação (Mac arm64, Docker 27.3.1):**
- Imagens `api` e `web` com `Architecture: arm64`.
- `db-init` sai com exit 0, e de novo na 2ª execução.
- API:
  - `GET /customer` → 200.
  - `POST /account/enter` (`teste@teste.com` / `Teste@123`) → JWT.
  - `POST`, `PUT` e `DELETE /customer` → 204, e `GET /customer/history/{id}` mostra os eventos.
  - Usuário de `/account/new` → 403 ao gravar.
  - `/swagger` → 200.
  - Log sem `fail:`.
- Site: `/` e `/sobre` → 200, login → 302, cadastro ok, e os dados persistem após `docker compose restart web`.
- `dotnet build -c Release` sem erros e `dotnet test` 7/7.

| Risco | Ganho | Padrão |
|---|---|---|
| **Baixo/Médio**. O compose é só de desenvolvimento. O SQL Server roda emulado no Apple Silicon e exige o Rosetta ligado no Docker Desktop. | **Alto**. A migração .NET 10 está validada no caminho SQL Server, e a API inteira roda no Mac. | **Padrão** (fluxo comando → evento → banco, permissões por claims) |

## Adiadas para depois da migração do .NET

| # | Arquivo:linha | Problema | O que fazer | Risco | Ganho | Padrão |
|---|---|---|---|---|---|---|
| 4 | `src/Equinox.Domain/Commands/CustomerCommandHandler.cs:43-57` | O Update não confere se o cliente existe. Com um Id inexistente, o `SaveChanges` lança `DbUpdateConcurrencyException` e a resposta é 500. O `!existingCustomer.Equals(customer)` da linha 48 é redundante, porque `Entity.Equals` compara Ids e eles já são diferentes nesse ponto. | Buscar por `GetById` e, se vier nulo, chamar `AddError("O cliente não existe.")`, como o Remove já faz. Remover o `Equals` redundante e traduzir as mensagens. | **Baixo**: muda só o caso de erro. | **Médio**: troca um 500 por um 400 com mensagem clara. | **Padrão** (CommandHandler do NetDevPack + textos em português) |
| 5 | `src/Equinox.Infra.CrossCutting.Identity/API/JwtBuilder.cs:38,61,69` | **Bloqueio síncrono sobre código assíncrono**: `.Result` em `FindByEmailAsync`, `GetClaimsAsync` e `GetRolesAsync`. Sob carga, isso esgota o pool de threads. Se o usuário vier nulo, ocorre `NullReferenceException` na linha 48. | Tornar o builder assíncrono (`WithEmailAsync`/`BuildTokenAsync`) e validar o usuário nulo. O único consumidor é `AccountController.cs:79-89`. | **Baixo/Médio**: muda a assinatura de uma classe com um único consumidor. | **Médio**: login escalável e sem 500 inesperado. | — |
| 6 | `tests/Equinox.Tests.Architecture/` | **Não há teste de comportamento.** Os 7 testes são de arquitetura (NetArchTest), e nenhum cobre handlers, validações ou o histórico. | Criar `Equinox.Tests.Unit` com xUnit e fakes escritos à mão (sem Moq), cobrindo `CustomerCommandHandler`, as validações e `CustomerHistory`. | **Baixo** em produção, mas exige autorização: o projeto novo leva referências NuGet (as mesmas versões já usadas). | **Alto**: rede de segurança para os demais itens. | — |

## Adiadas sem prazo

| # | Arquivo:linha | Problema | O que fazer | Risco | Ganho | Padrão |
|---|---|---|---|---|---|---|
| 7 | `src/Equinox.Services.Api/appsettings.Staging.json:15` (também `appsettings.Testing.json:15` e `appsettings.Development.json:15`); `src/Equinox.Infra.CrossCutting.Identity/Configuration/AspNetIdentityConfig.cs:84-85` | **Segredo JWT versionado no Git**, e a mesma chave serve Dev, Testing e Staging. Quem tem o repositório forja tokens com qualquer claim. Sem `AppSettings`, o startup quebra com `NullReferenceException`, sem mensagem útil. | Tirar a chave dos JSON e usar `dotnet user-secrets` em dev e variável de ambiente nos outros ambientes. Na inicialização, validar e falhar com uma mensagem clara. Gerar uma chave nova para Staging. | **Médio**: quem roda ou implanta precisa configurar o segredo, senão a API não sobe. | **Alto**: hoje dá para forjar token de Staging. | — |
| 8 | `src/Equinox.Services.Api/Program.cs:18-23` e `:30` | CORS com `AllowAnyOrigin`, `AllowAnyHeader` e `AllowAnyMethod`, e Swagger publicado em todos os ambientes. | Criar uma política nomeada com as origens lidas da configuração e expor o Swagger só em `IsDevelopment()`, ou atrás de configuração. | **Médio**: um front legítimo que não estiver na lista quebra. | **Médio**: reduz a superfície exposta da API. | — |
| 9 | `src/Equinox.UI.Web/Areas/Identity/Pages/Account/Register.cshtml.cs:75` | **Todo auto-cadastro ganha `Customers: Write`.** Qualquer anônimo se registra e passa a criar e editar clientes. | Remover a concessão automática e dar o claim por um fluxo administrativo ou pelo seed. | **Médio**: muda o comportamento para quem usa o site como demo (decisão de produto). | **Alto**: fecha uma escalada de privilégio e corta o vetor do item 1. | **Padrão** (permissões por claims) |

Enquanto o item 9 estiver adiado, o `CLAUDE.md` e o `docs/arquitetura.md` seguem errados: os dois dizem que usuários criados pelo Register não recebem claims, mas a linha 75 concede `Customers: Write`.

Item 14, registrado em 10/12/2026 e fora do item 13 por decisão: na API em Development, o Identity usa SQLite (`src/Equinox.Infra.CrossCutting.Identity/Configuration/AspNetIdentityConfig.cs:42-46`) e os outros contextos usam SQL Server (`src/Equinox.Services.Api/Configurations/DatabaseConfig.cs:12-16`). No Docker, a API contorna isso rodando em Staging. Corrigir muda o comportamento do Identity e precisa de decisão do dono. **Risco:** médio. **Ganho:** médio.

## Recusadas

| # | Arquivo:linha | Problema | O que fazer | Risco | Ganho | Padrão |
|---|---|---|---|---|---|---|
| 10 | API `src/Equinox.Services.Api/Controllers/CustomerController.cs:20,27,55`; Web `src/Equinox.UI.Web/Controllers/CustomerController.cs:14,21,108` | Listagem, detalhe e histórico de clientes (nome, e-mail, nascimento, e-mail de quem alterou) são `[AllowAnonymous]`. | Exigir autenticação e um claim de leitura, por exemplo `[CustomAuthorize("Customers", "Read")]`, e incluí-lo no seed. | **Médio/Alto**: quebra consumidores anônimos e muda a home do site. | **Alto**: hoje qualquer pessoa extrai a base inteira. | **Padrão** (claims com valores separados por vírgula) |
| 11 | `src/Equinox.Infra.Data/Mappings/CustomerMap.cs:19-22` (+ `CustomerCommandHandler.cs:26`) | A unicidade do e-mail só é checada na aplicação, por "consulta e depois insere". Requisições concorrentes podem gravar e-mails duplicados. | Criar `HasIndex(c => c.Email).IsUnique()` + migration (`--context EquinoxContext`) e tratar a violação no handler. | **Alto**: a migration falha se já houver duplicados, e as migrations existentes foram geradas para SQLite. | **Médio**: integridade garantida pelo banco. | — |
| 12 | `src/Equinox.Infra.Data/Context/EquinoxContext.cs:49-53` e `:74-79`; `src/Equinox.Infra.Data/Repository/EventSourcing/EventStoreSQLRepository.cs:28` | Evento e cliente são gravados em transações separadas, com o evento antes: se o `SaveChangesAsync` falhar, o `StoredEvent` fica órfão. O `Task.WhenAll` publica eventos em paralelo sobre o mesmo `EventStoreSqlContext` com escopo de requisição, o que quebra quando um comando gerar mais de um evento. | Publicar em sequência (`foreach` + `await`) e gravar evento e entidade numa transação única ou via outbox. | **Alto**: mexe no coração do fluxo e em todos os comandos. | **Alto**: consistência do event store (histórico de auditoria). | **Padrão** (fluxo comando → evento → banco, `InMemoryBus`) |

## Observações fora da triagem

Achados menores, ainda não triados:

- `src/Equinox.Infra.CrossCutting.Identity/Extensions/ClaimsPrincipalExtensions.cs:29,55`: `GetUserEmail` procura primeiro o claim `sub` (o Id do usuário). Hoje funciona por acaso, porque o JwtBearer converte `sub` em `NameIdentifier`. Se essa conversão for desligada, a auditoria passa a gravar um GUID no lugar do e-mail.
- `src/Equinox.Domain/Commands/Validations/CustomerValidation.cs:12` aceita nomes de 2 a 150 caracteres, mas a coluna é `varchar(100)` (`CustomerMap.cs:15`). Hoje a ViewModel segura o limite.
- `src/Equinox.UI.Web/Configurations/DbMigrationHelpers.cs:17` cria um escopo que nunca é descartado e, em seguida, abre um segundo.
- Quase todas as mensagens ainda estão em inglês (handlers, validações, `HomeController.Errors`, views). Pelo padrão do projeto, traduzir ao tocar.
- O restore (também no build da imagem Docker) avisa NU1903, vulnerabilidade **alta** (GHSA-jhxf-6qff-p2jg), no `Microsoft.Bcl.Cryptography` 10.0.2, que chega de forma transitiva. Corrigir exige mexer em pacote, então depende de autorização.
