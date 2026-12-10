# Melhorias: triagem

Revisão do repositório inteiro feita em 08/12/2026, na branch `feature/pagina-sobre`, só com leitura de código (sem build, testes ou execução). Os caminhos são relativos à raiz, e `arquivo:N` indica a linha naquela data.

A coluna **Padrão** marca o que toca uma convenção do `CLAUDE.md` (fluxo comando → evento → banco, permissões por claims, NetDevPack, textos em português). Os itens estão numerados do menos para o mais arriscado.

## Resumo

| Situação | Itens |
|---|---|
| **Prioridade máxima (próxima leva)** | **13** |
| Aplicadas | 1, 2, 3 |
| Adiadas para depois da migração do .NET | 4, 5, 6 |
| Adiadas sem prazo | 7, 8, 9 |
| Recusadas | 10, 11, 12 |

## Prioridade máxima: próxima leva de correções

Registrado em 08/12/2026, durante a migração para o .NET 10 (`docs/migracao-net10.md`). **Este item vem antes de todos os outros**, porque sem ele a API não pode ser testada com banco fora do Windows. Por isso a migração ainda não foi validada no caminho SQL Server: EF Core SqlServer 10.0.16 com `Microsoft.Data.SqlClient` 6.1.8 (era 5.1.6).

### 13. Rodar a API contra um SQL Server em Docker, com o `GenerateDataBase.sql` atualizado

**Problema.** No Mac, `GET https://localhost:5001/customer` retorna 500 com `PlatformNotSupportedException: LocalDB is not supported on this platform`. As causas, verificadas em 08/12/2026:

| Onde | O que acontece |
|---|---|
| `src/Equinox.Services.Api/Configurations/DatabaseConfig.cs:12-16` | A API usa `UseSqlServer` em todos os ambientes. |
| `src/Equinox.Services.Api/appsettings.{Development,Staging,Testing}.json:3` | A connection string é sempre `Server=(localdb)\mssqllocaldb`, e o LocalDB só existe no Windows. |
| `src/Equinox.Infra.CrossCutting.Identity/Configuration/AspNetIdentityConfig.cs:42-46` | Em Development, o contexto do Identity usa `UseSqlite` com essa mesma connection string do LocalDB. Na API, os contextos de clientes e de eventos ficam em SQL Server e o do Identity em SQLite: uma configuração inconsistente. |
| A API não aplica migrations | Só o site faz isso (`src/Equinox.UI.Web/Configurations/DbMigrationHelpers.cs:30-36`, em Development ou `Docker`). Além disso, as migrations foram geradas para SQLite e não servem para SQL Server. |
| `sql/GenerateDataBase.sql` | É o único caminho para criar o banco no SQL Server, mas tem problemas (ver abaixo). |

**Situação do `sql/GenerateDataBase.sql`.**
- Foi gerado pelo SSMS em 14/12/2016 (commit `deab1df`).
- As tabelas batem com o modelo atual. Conferi contra os três snapshots: `AspNet*`, `Customers` (`varchar(100)`, `datetime2`) e `StoredEvent` (`Action`, `CreationDate`, `User`).
- Problemas:
  - Está em **UTF-16 LE com CRLF**: o git trata o arquivo como binário, então não dá para ver diff nem revisar.
  - Tem configurações do SSMS de 2016 que não servem para container: `sp_fulltext_database` e cerca de 30 `ALTER DATABASE ... SET`.
  - Não é idempotente: `CREATE DATABASE` falha se o banco já existir.
  - **Não semeia nada**: não há usuário nem claim. Na API, só dá para criar usuário por `/account/new`, e o usuário criado assim não tem claims e leva 403 ao gravar clientes.
  - Não preenche `__EFMigrationsHistory`. Isso não atrapalha a API, mas qualquer `Migrate()` futuro contra esse banco tentaria recriar as tabelas.

**O que fazer** (em ordem, cada passo verificável):
1. **Container de SQL Server para desenvolvimento.** Criar um `docker-compose.dev.yml` (ou documentar um `docker run`) com `mcr.microsoft.com/mssql/server:2022-latest` na porta 1433. A senha do `sa` vem de variável de ambiente, nunca de arquivo versionado. Nos Macs M-series a imagem é amd64 e roda emulada (Rosetta no Docker Desktop). Os Dockerfiles .NET 6 continuam fora do escopo.
2. **Reescrever o `sql/GenerateDataBase.sql`:**
   - converter para UTF-8 com LF;
   - remover o bloco de fulltext e os `ALTER DATABASE` do SSMS;
   - envolver a criação em `IF DB_ID('Equinox') IS NULL` e cada tabela em `IF OBJECT_ID(...) IS NULL`;
   - acrescentar o seed igual ao do site: usuário `teste@teste.com` com o mesmo `PasswordHash` de `DbMigrationHelpers.cs:58` e o claim `Customers: Write,Remove` (`:65-69`).
3. **Gerar o script a partir do modelo, não à mão.** Com `dotnet ef dbcontext script --context <Contexto>` rodando em ambiente SQL Server, para os três contextos, o SQL sai do modelo atual e não das migrations SQLite. Para isso é preciso instalar a ferramenta `dotnet-ef`, que é uma ferramenta e não um pacote do projeto, **mas peça autorização antes**. Se não for autorizado, comparar o script com os snapshots à mão, como foi feito acima.
4. **Rodar a API contra o container sem mudar código:**
   - `ASPNETCORE_ENVIRONMENT=Staging`, porque em Staging os três contextos usam SQL Server e o `appsettings.Staging.json` tem `AppSettings`;
   - `ConnectionStrings__DefaultConnection="Server=localhost,1433;Database=Equinox;User Id=sa;Password=$SA_PASSWORD;TrustServerCertificate=True"`.

   O `TrustServerCertificate` é necessário porque, desde o SqlClient 4, a conexão é criptografada por padrão e o container usa certificado autoassinado.
5. **Decidir o caso do Identity em Development** (`AspNetIdentityConfig.cs:42-46`). Opções: a API passa a usar SQL Server também no Identity, ou a regra "SQLite em Development" vale só para o site. Isso muda o comportamento, então precisa de decisão do dono antes.
6. **Atualizar a documentação:** a seção API do `CLAUDE.md` (hoje diz que fora do Windows os endpoints retornam 500), o `docs/arquitetura.md` e o `docs/migracao-net10.md`.

**Verificação (fecha a pendência da migração .NET 10):**
- `GET /customer` → 200.
- `POST /account/enter` com `teste@teste.com` → token JWT.
- Com o token: `POST`, `PUT` e `DELETE /customer` → 2xx, e `GET /customer/history/{id}` mostra os eventos (event store no SQL Server).
- `POST /account/new` → usuário criado, mas `POST /customer` com o token dele → 403 (sem claims, como documentado).
- Log da API sem `fail:`. Além disso, `dotnet build` e `dotnet test` continuam passando.

| Risco | Ganho | Padrão |
|---|---|---|
| **Baixo**. Os passos 1 a 4 e 6 não mudam código de produção: só script, configuração por variável de ambiente e docs. Se o compose for um arquivo novo, ele entra como arquivo de desenvolvimento. O passo 5 muda comportamento e depende de decisão. Instalar o `dotnet-ef` depende de autorização. | **Alto**. Valida a migração .NET 10 no caminho SQL Server (EF 10 + SqlClient 6), que hoje não foi testado. Também permite testar a API inteira fora do Windows e deixa o script de banco revisável no git. | **Padrão** (fluxo comando → evento → banco, permissões por claims) |

## Aplicadas

Aplicadas em 08/12/2026, uma por vez. Depois de cada uma, o build passou sem erros e os 7 testes passaram.

| # | Arquivo:linha | Problema | O que fazer | Risco | Ganho | Padrão |
|---|---|---|---|---|---|---|
| 1 | `src/Equinox.UI.Web/Views/Customer/Index.cshtml:117-128` | **XSS armazenado.** O modal de histórico concatena `change.name`, `change.email` etc. em HTML e injeta com `.html()`. Um cliente com o nome `<img src=x onerror=...>` (cabe nos 100 caracteres) executa script em quem abrir o histórico. | Montar as células com `$("<td>").text(...)`, ou escapar cada campo antes de concatenar. | **Baixo**: só muda o JS da view. | **Alto**: fecha uma falha explorável. Somada ao item 9, qualquer visitante pode se cadastrar e plantar o script. | — |
| 2 | `src/Equinox.Application/EventSourcedNormalizers/CustomerHistory.cs:11,15` | **Estado estático compartilhado entre requisições.** `HistoryData` é `static` e é recriado a cada chamada. Requisições simultâneas misturam listas, e o histórico de um cliente pode sair na resposta de outro. | Trocar por uma lista local passada ao `CustomerHistoryDeserializer` (ou devolvida por ele) e remover a propriedade estática. | **Baixo**: refatoração local, sem mudança de contrato. | **Alto**: elimina condição de corrida e vazamento de dados pessoais entre usuários. | — |
| 3 | `src/Equinox.UI.Web/Areas/Identity/Pages/Account/Login.cshtml.cs:84` | `lockoutOnFailure: false`: o login do site não bloqueia após senhas erradas, o que permite força bruta. A API já usa `true` (`src/Equinox.Services.Api/Controllers/AccountController.cs:61`). | Passar `true`, deixar as opções de lockout explícitas e traduzir a mensagem. | **Baixo**: um usuário legítimo pode ficar bloqueado por alguns minutos. | **Médio**: proteção básica contra adivinhação de senha. | — |

No item 3, as opções de lockout não ficaram explícitas, porque isso exigiria mexer no `AspNetIdentityConfig.cs`, um arquivo fora do item. Valem os padrões do Identity: 5 tentativas e 5 minutos de bloqueio. O usuário semeado tem `LockoutEnabled = false` e nunca é bloqueado.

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
