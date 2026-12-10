# DECISIONS.md — Decisões técnicas do plugin `selective_trace`

Registro das decisões de design, com a justificativa e as referências no
código-fonte do MariaDB 11.4.4 que as embasam (ver também
[RESEARCH_NOTES.md](./RESEARCH_NOTES.md)).

---

## D1. Linguagem: C++ (arquivos `.cc`), estilo "C com classes"

**Contexto**: a Plugin ABI do MariaDB é C (`plugin.h` expõe structs C e a
declaração via macros `maria_declare_plugin`). Os dois plugins de auditoria de
referência lidos por completo (`plugin/server_audit/server_audit.c` e
`plugin/audit_null/audit_null.c`) são C puro. Por outro lado, boa parte dos
plugins mais novos da árvore é C++ (`plugin/type_uuid`, `plugin/versioning`,
`plugin/func_test`), e o core do servidor é C++.

**Decisão**: **C++**, pelos motivos:

1. O requisito de testes unitários standalone do `filter_engine`
   (CLAUDE.md §6, Etapa 2) fica trivial com `std::string`/`std::vector` e sem
   nenhuma dependência de headers do MariaDB — um `main()` simples compila com
   `g++` puro.
2. RAII para o estado por statement (containers de tabelas acumuladas) reduz
   risco de vazamento de memória (requisito §5 / Valgrind).
3. As macros da Plugin API (`maria_declare_plugin`, `MYSQL_SYSVAR_*`) são
   projetadas para funcionar em C++ — `plugin.h` faz `extern "C"` via
   `MYSQL_PLUGIN_EXPORT` (linhas 36–40 do header).
4. Custo zero de interop: o entrypoint continua sendo funções `static` com a
   assinatura C esperada pelos ponteiros da `st_mysql_audit`.

Restrições autoimpostas (para manter o binário simples e a ABI limpa):
sem exceções atravessando o callback de audit, sem RTTI, sem dependências além
da STL básica e dos services oficiais do MariaDB.

## D2. Declaração do plugin: somente `maria_declare_plugin`

O `server_audit` declara as duas structs (`mysql_declare_plugin` +
`maria_declare_plugin`) porque precisa carregar também em MySQL/Percona,
com gambiarras de detecção de versão em runtime (offsets hardcoded de THD em
`auditing_v8` etc.). Nosso escopo é **MariaDB 11.4** — declarar apenas
`maria_declare_plugin` (interface `0x010f`), como os plugins MariaDB-only da
árvore. Maturity inicial: `MariaDB_PLUGIN_MATURITY_EXPERIMENTAL`.

## D3. Eventos de audit: `TABLE_CLASS` para filtro, `GENERAL_STATUS` para escrita

Detalhado em RESEARCH_NOTES.md §2. Resumo:

- `TABLE_LOCK` (emitido por `handler::ha_external_lock` → `sql/handler.cc:7487`)
  entrega `database` + `table` por tabela afetada, já resolvidos pelo parser —
  filtro por tabela cross-schema sem parsing de SQL.
- `GENERAL_STATUS` (fim de `dispatch_command`, `sql/sql_parse.cc:1920/2446`)
  entrega error code + texto da query → momento único de escrita do registro.
- Statements que não tocam tabela (`SET`, `SHOW`) só casam pelo filtro de
  schema (schema corrente da sessão no `event->database`).

## D4. Variáveis de sistema

- Strings com `PLUGIN_VAR_MEMALLOC` (o servidor gerencia a cópia da string
  crua; diferente do server_audit, que usa buffers estáticos de 1024 bytes e
  herda o limite). As estruturas parseadas (listas de filtro) são nossas e
  protegidas por rwlock.
- `selective_trace_output` como `MYSQL_SYSVAR_ENUM` + `TYPELIB`
  (`FILE`/`TABLE`), padrão idêntico ao `output_type` do server_audit.
- `min_duration_ms` como `MYSQL_SYSVAR_UINT` (range 0..2^31-1). O nome fala em
  "INT" na spec; UINT evita valores negativos sem sentido.
- Parsing das listas acontece na callback `update` (Etapa 2), sob write-lock,
  seguindo o padrão `update_incl_users` do server_audit.

## D5. Build: `MYSQL_ADD_PLUGIN(selective_trace ... MODULE_ONLY)`

`MODULE_ONLY` = só build dinâmica (`.so`), atendendo o requisito de
`INSTALL PLUGIN ... SONAME`. A macro (cmake/plugin.cmake:215) linka
`mysqlservices` automaticamente para módulos dinâmicos → logger service e SQL
service disponíveis. O `build.sh` do projeto já passa
`-DPLUGIN_SELECTIVE_TRACE=DYNAMIC`, coerente com o nome do target.

## D6. Nome do plugin em minúsculas (`selective_trace`)

`INSTALL PLUGIN` e `SHOW PLUGINS` são case-insensitive; a spec e o README usam
`selective_trace` minúsculo. Mantido assim na struct para a saída de
`SHOW PLUGINS` ficar igual à documentação.

## D7. Link do módulo: `RECOMPILE_FOR_EMBEDDED` para escapar do `--no-undefined`

Primeira tentativa de usar `mysql_rwlock_t` falhou no link: no Linux,
`cmake/plugin.cmake:234-235` adiciona `-Wl,--no-undefined` a módulos
dinâmicos, e símbolos PSI/mysys (`PSI_server`, `psi_rwlock_*`) e funções
`thd_*` só existem dentro do executável `mariadbd` (resolvidos em runtime).
Verificado com `nm -D server_audit.so`: o plugin oficial também tem esses
símbolos indefinidos — ele escapa porque usa `RECOMPILE_FOR_EMBEDDED`, que
cai no branch da linha 228 do plugin.cmake e **não** aplica `--no-undefined`.
Adotado o mesmo flag. Custo zero com `-DWITH_EMBEDDED_SERVER=OFF`.

## D8. Matching case-insensitive (ASCII) nos filtros

`lower_case_table_names=0` (default Linux) torna identificadores
case-sensitive, mas para um filtro de auditoria um falso positivo (logar
`TestDB` quando o filtro diz `testdb`) é inofensivo, enquanto um falso
negativo é perda de auditoria. As listas são normalizadas para minúsculas no
parse e comparadas com fold ASCII no hot path (sem alocação). Backticks
opcionais são aceitos por parte do identificador (`` `a`.`b` ``).

## D9. Estado por conexão: THDVAR-blob (padrão server_audit), não thd_specifics

O estado por statement (query_id, clock de início, tabelas acumuladas, flag
de match) é um POD `StatementState` guardado numa `MYSQL_THDVAR_STR` oculta
(`PLUGIN_VAR_NOSYSVAR|PLUGIN_VAR_NOCMDOPT|PLUGIN_VAR_MEMALLOC`) cujo default
é um blob sem NULs — o servidor faz `strdup` por THD e **libera sozinho** no
fim da conexão (zero risco de leak). Armadilha encontrada na prática: o blob
precisa estar preenchido **antes** do registro das sysvars (que acontece
antes do `init()` do plugin), senão o `strdup` copia uma string vazia e o
primeiro acesso corrompe o heap (`free(): invalid pointer` no startup — foi
um crash real durante a Etapa 3). Por isso o preenchimento vive num
construtor da shared library (`__attribute__((constructor))`), como o
`so_init()` do server_audit. `thd_specifics` foi descartado por exigir
liberação manual por THD (não há callback confiável de destruição de
conexão sem assinar a classe CONNECTION só para isso).

## D10. Duração: clock monotônico próprio (ns) entre GENERAL_LOG e GENERAL_STATUS

A API entrega `general_time` apenas em segundos (RESEARCH_NOTES §2). O
plugin grava `clock_gettime(CLOCK_MONOTONIC)` no evento `GENERAL_LOG`
(início do dispatch) e calcula o delta no `GENERAL_STATUS`. Se o início não
foi visto (plugin habilitado no meio de um statement), `duration_ms` sai
`null`/`NULL` — e, com `min_duration_ms > 0`, o evento **não** é logado
(sem medição não há como afirmar que passou do limiar).

## D11. Formato JSON (modo FILE)

Uma linha por evento, chaves fixas:

```json
{"ts":"2026-07-04 03:33:44.401","conn_id":4,"query_id":7,
 "user":"root@localhost","db":"testdb","tables":["testdb.t1"],
 "command":"SELECT","duration_ms":0.391,"error_code":0,
 "query":"SELECT * FROM testdb.t1"}
```

- `tables` = tabelas realmente tocadas pelo statement (via eventos
  TABLE_LOCK). Desde a v0.4.0, tabelas internas de bookkeeping de
  estatísticas são excluídas, salvo filtro explícito — ver D13.
- `command` = primeira palavra-chave do SQL (uppercase), `OTHER` se não
  identificável. Escrita via logger service, sem rotação por tamanho
  (retenção fica com logrotate externo).

## D12. Modo TABLE: thread dedicada + fila, nunca SQL no THD do usuário

Leitura de `sql/sql_prepare.cc:mysql_real_connect_local` mostrou que a
conexão local **reusa a THD corrente** quando ela existe e não tem locks —
rodar INSERT de dentro do callback de audit executaria SQL dentro da sessão
do usuário. Em vez disso os eventos viram INSERTs prontos numa fila
(limite 10000; excedente é descartado e contado em
`Selective_trace_events_dropped`) consumida por uma thread própria do plugin.
Benefícios verificados no fonte: thread sem `current_thd` ganha THD interna
dedicada com `sql_log_bin=0` (não replica) e `skip_grants`; o loop de
auto-log é impossível porque o callback ignora eventos vindos da própria
thread (`table_writer_is_self()`). A tabela `mysql.selective_trace_events`
(ENGINE=Aria) é criada lazy pela thread e recriada se sumir (errno
1146/1049), atendendo à restrição de não rodar DDL no `init()` do plugin.

## D13. Precisão da coleta (v0.4.0) — correções pós-uso real

Ajustes motivados por um INSERT via DBeaver logado com `command=OTHER`:

1. **Classificação de comando comment-aware**: o DBeaver (e outros clients)
   envia o statement com o comentário de linha anexado
   (`-- comentário\nINSERT ...`) — SQL válido que o servidor executa como
   texto único. O extrator de comando (`extract_command`, movido para o
   `filter_engine` para ser testável standalone) agora pula comentários
   `-- `, `#`, `/* */` e os executáveis `/*! */` e `/*M! */` (nesses dois,
   o conteúdo É o statement). O campo `query` continua fiel ao texto
   recebido — auditoria não reescreve o que o cliente mandou.
2. **Acumulação por statement, não por query_id**: sub-statements de stored
   routines avançam o `query_id` da THD; o reset por mudança de id podia
   descartar tabelas/match no meio de um `CALL`. O estado agora abre no
   `GENERAL_LOG` (início do dispatch) e fecha no `GENERAL_STATUS`
   (`in_statement`), acumulando todos os eventos TABLE no intervalo.
   Verificado na prática: cada sub-statement de SP também emite seu próprio
   STATUS e vira evento individual com suas tabelas — cobertura dupla.
3. **Exclusão de bookkeeping**: `mysql.{table,column,index}_stats` e
   `mysql.innodb_{table,index}_stats` são lockadas como efeito colateral de
   DML (EITS/InnoDB persistent stats) e poluíam `tables_involved`. Agora só
   contam se listadas explicitamente em `tables`.
4. **Truncamento visível**: buffer de tabelas por conexão subiu para ~3,9 KB
   e o estouro é sinalizado (`"tables_truncated":true` no JSON, `,...` na
   tabela) em vez de silencioso.

## D14. Build multi-plataforma: ambiente dedicado EL8 (Oracle Linux 8+)

O `.so` é binário nativo: o build do container `dev` (Ubuntu 22.04) exige
glibc ≥ 2.35 e não carrega em EL8 (glibc 2.28). Em vez de tentar um binário
"universal", o projeto ganhou um segundo ambiente de build
(`docker/Dockerfile.ol8`, serviço `dev-ol8`, volumes de build/ccache
separados, mesmo volume de fonte): base `oraclelinux:8` com gcc-toolset-12
(o gcc 8.5 nativo do EL8 é antigo demais para o MariaDB 11.4). O binário
resultante exige apenas GLIBC_2.17 (verificado com `objdump -T`), cobrindo
EL8, EL9 e distros mais novas.

Validação real (`scripts/validate-ol8.sh`): container `oraclelinux:8` limpo,
MariaDB **11.4.12** instalado via RPM oficial (mariadb.org), plugin ACTIVE e
smoke test completo (FILE, TABLE, JOIN cross-schema, UNINSTALL/INSTALL) —
confirmando também compatibilidade dentro da série 11.4.x (build contra
11.4.4 rodando no 11.4.12).

Windows ficou fora do escopo desta versão: `log_writer_table` usa pthread,
os relógios são POSIX (`clock_gettime`/`gettimeofday`) e o blob da THDVAR é
preenchido em `__attribute__((constructor))`. Porte mapeado (std::thread/
std::chrono/DllMain, padrão do server_audit), mas exige toolchain MSVC para
compilar a árvore do MariaDB.

## D15. Filtro por tipo de comando (v0.5.0): qualificador por entrada

Requisito: coletar só INSERT (ou UPDATE, DELETE...) por schema **e/ou** por
tabela, com múltiplas entradas. Em vez de uma variável global de comandos
(que não daria granularidade por entrada), cada item das listas ganhou um
qualificador opcional `:cmd1|cmd2` (`vendas:insert|update`,
`app.pedidos:delete`, `logs.*:dml`), com grupos `dml`/`ddl`/`all` e merge de
máscaras em entradas duplicadas.

Mecânica: o match de tabela/schema não devolve mais booleano e sim a
**união das máscaras de comandos** das entradas que casaram (`CommandBits`,
16 bits). Como os eventos TABLE acontecem antes de o comando ser conhecido
com certeza, o estado por statement acumula a máscara permitida e a decisão
final acontece no `GENERAL_STATUS`: `extract_command()` → `command_bit()` →
loga se `(máscara_tabelas | máscara_schema_da_sessão) & bit`. Custo no hot
path inalterado (mesmos locks; a comparação vira um AND).

Limitação documentada: `WITH` (CTE) classifica como `select` — um
`WITH ... UPDATE` seria tratado como select para fins de filtro por comando.

## D16. Guards de exceção nas fronteiras C/C++ (v0.5.1)

O risco residual apontado na análise de riscos: o plugin usa `std::string`
na montagem do JSON/INSERT e no parse dos filtros; sob esgotamento de
memória, um `bad_alloc` atravessando a fronteira `extern "C"` viraria
`std::terminate` → abort do mariadbd inteiro. Todas as fronteiras ganharam
`try/catch (...)`:

1. `selective_trace_notify` (callback de eventos) — descarta o evento;
2. `check_*`/`update_*` das sysvars — o SET falha limpo / regras antigas
   permanecem ativas (o unlock do rwlock fica fora do try, sempre executa);
3. `table_writer_enqueue` — evento descartado e contado;
4. loop da thread do writer — a thread sobrevive a qualquer exceção de um
   INSERT individual.

Exceções engolidas são contadas em `Selective_trace_callback_errors`
(SHOW GLOBAL STATUS) — valor diferente de zero indica pressão de memória ou
bug a investigar, sem derrubar o servidor.

## D17. Segurança (v0.6.0): correções da bateria adversarial no OL9

Validação de segurança (scripts/security-test.sh) num oraclelinux:9 com
MariaDB 11.4.12 via RPM apontou 6/7 ok e um achado; corrigidos:

1. **Mascaramento de credenciais** (achado): o plugin loga o texto completo
   da query, expondo senhas de DCL (`IDENTIFIED BY`, `SET PASSWORD`,
   `PASSWORD()`, `IDENTIFIED WITH ... AS`). `mask_secrets()` (no
   filter_engine, testável) substitui esses literais por `***`, com
   fronteira de palavra (não afeta coluna `password_hash` nem
   `'my password'` em INSERT comum). Controlado por
   `selective_trace_mask_passwords` (default ON).
2. **sql_mode do writer** (defesa em profundidade): o escaping do INSERT no
   modo TABLE usa backslashes, inválido sob `NO_BACKSLASH_ESCAPES`. A
   conexão interna do writer passou a fixar `SET SESSION sql_mode=''` ao
   conectar, tornando o escaping independente do sql_mode global — fecha um
   vetor teórico de injeção de SQL na tabela de log.

Injeção de SQL (modo default), injeção de JSON/nova-linha e falha graciosa
de path já passavam. SELinux não é exercido no container de teste (kernel
sem SELinux); o procedimento de rótulo do .so e do path de log está em
docs/SECURITY.md para o host OL9 real com enforcing.

## D18. Suporte a MariaDB 12.3+ (OL9): duas mudanças de ABI

Investigação no fonte 12.3.2 (via build real, não suposição) revelou duas
quebras de ABI frente à 11.4, tratadas sem tocar na lógica do plugin:

1. **Audit interface 0x0302 → 0x0303**: as structs de evento ganharam
   campos (`port` em general/table/connection; `tls_version` em connection),
   inseridos **antes** de `database` em general/table — justamente os campos
   que o plugin lê. Como usamos o macro `MYSQL_AUDIT_INTERFACE_VERSION` (não
   o literal) e lemos os campos por nome, recompilar contra os headers 12.3
   resolve versão e offsets automaticamente. Consequência: o `.so` do 11.4
   (0x0302, struct menor) **não** é ABI-compatível com o servidor 12.3 — é
   preciso um build dedicado (novo serviço `dev-123-ol8`, fonte/volumes
   próprios, saída `build/plugin_output-123-ol9/`).

2. **Logger service**: `logger_open()` ganhou um 4º argumento `buffer_size`
   (o service passou a bufferizar internamente) e `logger_write` passou de
   `const char*` para `const void*`. Tratado com um wrapper
   `SELECTIVE_TRACEGER_OPEN` selecionado por `#if MYSQL_VERSION_ID >= 120000`
   (buffer_size=0 mantém o comportamento não-bufferizado); `line.data()`
   (`const char*`) converte implicitamente para `const void*`, então o
   `write` serve nas duas séries. O mesmo código-fonte compila em 11.4 e
   12.3 — confirmado recompilando ambos.

Matriz de artefatos: `plugin_output/` (Ubuntu/11.4), `plugin_output-ol8/`
(EL8+/11.4), `plugin_output-123-ol9/` (EL8+/12.3+). Cada série do servidor
precisa do binário compilado contra o fonte daquela série.

## D19. CI (GitHub Actions): unit rápido + integração matricial por série

Objetivo de comunidade: dar o selo "testado em CI" que faltava frente ao
server_audit. Estrutura em .github/workflows/ci.yml:

- **unit-tests** (gate rápido, todo push/PR): compila e roda os testes
  standalone do filter_engine com g++ — segundos, sem MariaDB.
- **integration** (matriz 11.4.4 × 12.3.2, gated a main/PR/schedule/manual):
  builda o servidor+plugin contra o fonte real de cada série (via
  Dockerfile.ol8 + build.sh) e roda a suíte MTR (run-mtr.sh), publicando o
  .so como artefato. É caro (~40 min/série), daí o gating e o cache de
  ccache entre execuções.

Por que build de fonte no CI, e não pacotes: verifiquei que `MariaDB-devel`
**não** inclui os headers de plugin de servidor (`plugin_audit.h` etc.) —
eles só existem na árvore de fonte. Portanto não há atalho: compilar o
plugin exige o fonte, como todo o setup Docker do projeto já assumia.

Descobertas ao validar o caminho crítico (corrigidas):
- O mtr do **12.3** passou a exigir módulos Perl que não vinham na imagem
  OL8: `Memoize`, `Time::HiRes`, `JSON::PP` (+ Data-Dumper/Getopt/Env por
  segurança). Adicionados ao Dockerfile.ol8.
- `run-mtr.sh` agora exige `mariadbd` presente (o MTR precisa do servidor e
  clientes locais, não só do .so) — falha cedo com mensagem clara se o build
  for parcial.

Prova de qualidade obtida: a **mesma** suíte MTR (mesmo .result) passa em
11.4.4 e 12.3.2 — o comportamento observável do plugin é idêntico entre
séries; só a ABI de compilação difere (D18).

## D20. Renomeação para `selective_trace` — reposicionamento como trace (v0.7.0)

O plugin nasceu rotulado como "auditoria", mas o propósito real sempre foi
o que o `general_log` não faz: **rastrear parcialmente** — só queries de
schemas/tabelas específicos, para diagnóstico. Auditoria carrega expectativas
de compliance (registro imutável, foco em quem/quando) que não são o caso.
Renomeado `selective_log` → `selective_trace` em todo o projeto:

- Nome do plugin, namespace C++, include guards, arquivo `selective_trace.cc`.
- Variáveis `selective_trace_*` (mantido `` em schemas/tables — o
  sufixo descreve a ação de rastrear; `log_file_path` virou `file_path`,
  removendo o "log" redundante).
- Tabela `mysql.selective_trace_events`, status `Selective_trace_*`.
- Suíte MTR `suite/selective_trace/`, docs e scripts.

**Não** mudou: a Audit Plugin API interna (é só o mecanismo — o único hook
que dá schema+tabela resolvidos; serve para trace tanto quanto para audit),
o comportamento observável, os defaults (mask_passwords segue ON — mesmo num
trace, proteger segredo por padrão é prudente; quem quer a query crua
desliga). `CLAUDE.md` preservado com o nome antigo como documento histórico.
Validado: 108 unitários, MTR, Valgrind sem leaks, funcional no 11.4 e 12.3.

## D21. Code-review pass (v0.7.1): mask_secrets password-leak fix

Adversarial code review + edge-case testing found one real defect (plus
confirmed several non-bugs). Fixed:

- **mask_secrets leaked credentials in three forms** the original code
  didn't cover: unquoted hex hashes (`IDENTIFIED BY PASSWORD 0x1234...`,
  `IDENTIFIED BY 0xDEAD...`), the MariaDB `VIA` connector (vs `WITH`), and
  the `OLD_PASSWORD()` function. `mask_following_quote` now also recognizes
  `0x...` hex literals; `mask_secrets` handles the `VIA` connector and
  `OLD_PASSWORD`. Guarded against false positives: a `0x` literal outside a
  credential context (e.g. `WHERE id = 0xFF`) is left untouched. 7 new unit
  tests (115 total); validated end-to-end on a live server (hash absent from
  the log, `***` present).

Confirmed NOT bugs (verified against the MariaDB source, not assumed):

- **deinit not holding filter_lock while freeing active_rules**: safe. The
  server acquires an audit plugin per-THD (`my_plugin_lock` in
  `sql_audit.cc:acquire_plugins`) and only lets UNINSTALL/deinit run once
  every THD has released it — no callback can be in flight during deinit.
- **file_writer_write lazy-open lock upgrade**: safe. A reopen/close needs
  the wrlock, which is exclusive with the rdlock held around `logger_write`.
- Server survived 14 adversarial edge cases (prepared statements,
  multi-statement, unicode/emoji, transactions, USE, nested stored routines,
  100k-char queries, syntax/runtime errors, a 300-reconnect storm, a
  3200-insert concurrent TABLE-mode burst) with 0 crashes, 0 drops, 0
  callback errors and 100% valid JSON.

All three platform builds regenerated at 0.7.1 (Ubuntu, EL8, 12.3/EL9) and
the hash-masking fix validated end-to-end on both live series — MariaDB
11.4.4 (test container) and 12.3.2 (OL9): the hash literal is absent from the
log and `***` is present. Fixing the 12.3 incremental build surfaced a stale
`plugin/selective_log` symlink left by the rename (two links to the same
`src/` → duplicate CMake target); `build.sh` now removes it.

Known minor (not fixed): the status counters (`events_logged` etc.) are
plain globals incremented without atomics, so under heavy concurrency the
reported totals can slightly under-count. Diagnostic-only; never corrupts
state. Would move to atomics if precise counts become a requirement.

## D22. Per-connection tracing (v0.8.0): connections

Trace requirement: capture everything a specific connection runs (a session
spotted in SHOW PROCESSLIST), regardless of schema/table — the diagnostic
counterpart of "general_log, but for one connection".

- New sysvar `selective_trace_connections`: comma-separated decimal
  connection ids. Parsed (in filter_engine, testable) into a sorted,
  de-duplicated vector; matched with binary_search in the hot path.
- Semantics (chosen with the user): a listed connection is traced **in
  full** — the decision at GENERAL_STATUS sets `allowed = CMD_ALL` when
  `match_connection(general_thread_id)` hits, so even table-less statements
  (SET, SHOW, DO, SELECT 1) that would otherwise fall through the
  schema/table filters are captured. It's effectively OR-ed with the other
  filters. `min_duration_ms` still applies to everyone (consistency).
- The connection id is the same `conn_id` already in the output and the
  `general_thread_id`/`thread_id` of the audit events (= SHOW PROCESSLIST id).
- Non-numeric tokens are rejected at SET time (ER_WRONG_VALUE_FOR_VAR).

Validated: 6 new unit tests (138 total), an MTR case tracing the test's own
connection (DO/SELECT captured with empty schema/table filters), a live test
confirming a full connection is captured and that other connections are not,
and Valgrind clean.

## D23. Transaction-control commands in the command filter (v0.9.0)

Requirement: trace by transaction commands (e.g. only COMMIT, to count
commits per hour). Added CMD_COMMIT/ROLLBACK/BEGIN/SAVEPOINT to CommandBits,
the `tcl` group, and the keyword map (BEGIN and START both open a
transaction). New qualifier tokens: commit, rollback, begin, savepoint, tcl.

Empirically verified against the audit API first (before coding): an
explicit `COMMIT`/`ROLLBACK`/`START TRANSACTION` DOES reach the plugin as a
GENERAL_STATUS command and is classified by extract_command — so filtering
`schema:commit` works and captures exactly the explicit commits.

Documented limitation (also verified): with autocommit=1 (the default) the
server commits each statement automatically and emits NO separate COMMIT
command — the audit API just sees the INSERT/UPDATE/DELETE. So `:commit`
counts only explicit COMMIT statements; to count all durable writes, use
`:dml`. This is an audit-API limitation, not fixable in the plugin.

Validated: 5 new unit tests (149 total), MTR green, and a live test where
`app:commit` collected exactly the 3 explicit commits out of a mix of
INSERT/SELECT/ROLLBACK/COMMIT.

## D23. Maturity STABLE (v1.0.0): install without the plugin-maturity flag

The plugin declared EXPERIMENTAL, so a default server (plugin-maturity floor
= gamma) refused to load it unless the admin lowered the floor with
plugin-maturity=experimental — friction at install time. Bumped the declared
maturity to MariaDB_PLUGIN_MATURITY_STABLE, which is >= any floor, so
INSTALL PLUGIN (and plugin-load-add) works on any server with no flag and no
restart.

The maturity label is the author's self-assessment, and STABLE is defensible
here: 138 standalone unit tests, the MTR integration suite, Valgrind with
zero plugin leaks, a 7/7 adversarial security battery, production-profile
benchmarks, and validation on two server series (11.4.x and 12.3.x) across
Ubuntu/OL8/OL9. Reflected as version 1.0.0.

Removed --plugin-maturity=experimental from test-my.cnf and from the
validate/security/valgrind scripts, so those now exercise the real default
(no flag). SECURITY.md keeps the operational advice to review/pilot before
enabling in production.

## D24. Bug fix (v1.0.1): START SLAVE misclassified as a transaction BEGIN

A code-review pass over the v0.9.0 transaction-command feature found a real
false positive: command_bit mapped the bare keyword `START` to CMD_BEGIN, so
`START SLAVE` / `START REPLICA` / `START ALL SLAVES` (replication admin
commands) matched a `:begin` filter and were traced as transaction begins.
Reproduced live: a `:begin` filter captured `START SLAVE`.

Root cause: command_bit only sees the first keyword, so it can't tell
`START TRANSACTION` from `START SLAVE`. Fix moves the disambiguation to
extract_command (which has the full query): when the first keyword is
`START`, it peeks the next word and, only if it is `TRANSACTION`,
canonicalizes the command to `BEGIN`; any other `START` stays `START` and
command_bit now maps bare `START` to CMD_OTHER. Result: `START TRANSACTION`
and `BEGIN` both report/count as `BEGIN`; `START SLAVE` is `other`.

Note: the pre-existing unit test actually asserted the buggy behavior
(`command_bit("START") == CMD_BEGIN`) — a reminder that a green test only
proves the code matches the test, not that the test encodes the right
expectation. 8 new/updated unit tests (157 total), validated live, MTR and
Valgrind clean, all three builds regenerated at 1.0.1.

## D25. Breaking rename (v1.1.0): drop the `_to_log` suffix from filter vars

The three filter list variables carried a redundant `_to_log` suffix — every
variable already lives under the `selective_trace_` namespace, so `_to_log`
only added noise. Renamed for a cleaner, shorter API:

| Before | After |
|---|---|
| `selective_trace_schemas_to_log` | `selective_trace_schemas` |
| `selective_trace_tables_to_log` | `selective_trace_tables` |
| `selective_trace_connections_to_log` | `selective_trace_connections` |

The internal C identifiers backing them (`opt_*`, `check_*`, `update_*`) lost
the suffix too, for consistency. The pure filter engine
(`filter_engine.{h,cc}`) and its 157 unit tests were unaffected — only a
header comment mentions the names.

**This is a breaking change**: any `my.cnf`, init file, or automation using
the old names fails with "Unknown system variable". Hence the minor bump to
**1.1.0** (SemVer: pre-1.0 would have allowed a patch, but post-1.0 a public
rename is at least a minor). Migration is a mechanical `sed 's/_to_log//g'`
over your config — see CHANGELOG.md. No behavior, output format, or table
schema changed.

## D26. Bug fix (v1.2.2): unbounded RSS growth in TABLE mode under sustained load

Reported by a user running a sustained insert benchmark against `TABLE`
output: `mariadbd` was OOM-killed after roughly 635k events, and
`mysql.selective_trace_events` (Aria) came back marked as crashed after the
unclean shutdown — the 145 error is a symptom of the crash, not the cause.

**Reproduction** (MariaDB 11.4.4, `mariadb-slap`, `TABLE` output filtering one
schema): a 500k-insert control run with the plugin disabled held RSS flat
(228→262 MB); the same run in `FILE` mode also held flat (274→280 MB); the
same run in `TABLE` mode grew RSS from 212 MB to **17.8 GB** over 1.5M events
(~11–12 KB/event) and did not release it afterward.

**Root cause.** `log_writer_table.cc`'s background writer thread keeps a
single internal SQL-service connection (`mysql_real_connect_local`) — and
its one long-lived server-side `THD` — alive for the plugin's entire
lifetime, reused for every queued `INSERT`. The growth rate was identical at
concurrency 1 and concurrency 16 (ruling out a per-thread/arena-multiplication
effect), and `MALLOC_ARENA_MAX=1` did not cap it either (ruling out ordinary
glibc arena fragmentation from concurrent frees). A Valgrind run across a full
clean lifecycle (start → 6000 `TABLE`-mode inserts → drain → shutdown)
reported **0 bytes definitely/indirectly lost, 0 still reachable** — so
nothing is an unreachable pointer; every allocation is freed by a matching
`free()`/`cleanup_after_query()` somewhere in that THD's lifetime. Consistent
picture: it is heap fragmentation on a single very-long-lived THD, not a
classic leak — freed blocks end up scattered among still-live ones on that
THD's arena, so glibc keeps the pages resident instead of returning them to
the OS, and RSS climbs monotonically until the OOM killer intervenes.
`malloc_trim(0)` from the writer thread was tried and does not help (trim can
only reclaim a contiguous run at the top of the heap; fragmented freed blocks
lower down are not reclaimable that way).

**Fix.** Recycle the writer's internal connection periodically:
`writer_thread_func()` now closes it (`close_conn()`) every
`RECONNECT_EVERY_N_INSERTS` (2×10⁴) processed events; `ensure_conn()`
transparently reopens on the next `INSERT`, which is now a lazily-created
short-lived THD instead of one that lives forever. This bounds how much any
single THD can accumulate before being torn down. New informational status
counter `Selective_trace_writer_reconnects` tracks how many times this has
fired.

**Verification.** Same 1.5M-event, concurrency-16 reproduction with the fix:
RSS 108 MB → **486 MB**, flat for the remainder of the run (vs. 17.8 GB and
climbing before the fix); 0 write failures, 0 dropped events, all 1.5M rows
present in the log table. MTR and the existing Valgrind battery both still
pass clean. `FILE` output was never affected (it writes synchronously on the
query thread, no persistent internal connection) and needed no change.

**Operational mitigation in the meantime** (documented for users on older
binaries who cannot upgrade immediately): switch to `selective_trace_output
= 'FILE'`, or lower exposure by narrowing the filters / raising
`selective_trace_min_duration_ms`. `mysql.selective_trace_events` being
marked crashed after an unclean shutdown is recovered with
`REPAIR TABLE mysql.selective_trace_events;` (it is an `Aria`,
`TRANSACTIONAL=0` table by design — see D12 — so it is not crash-safe by
itself; `aria_recover_options` controls whether the server auto-repairs it on
restart).

## D27. Bug fix (v1.2.3): TABLE writer stuck forever on a crashed log table

Reported as "after toggling `selective_trace_enabled` OFF and ON it stops
collecting / stops writing to the table". Investigation showed the toggle
itself is not at fault — ON/OFF/ON works correctly, including within a single
persistent session and under concurrent load. The real failure is stickier and
was reachable from the OOM crash fixed in D26.

**What happens.** `run_insert()` only recovered from two classes of failure:
`1146/1049` (table or schema went missing → recreate the table) and
`2006/2013` (connection gone → reconnect). *Every other* INSERT error just
incremented `insert_failures` and moved on, with no retry strategy. The log
table is `Aria`/`TRANSACTIONAL=0` (D12: chosen for write speed, explicitly not
crash-safe), so any unclean shutdown — such as the OOM kill from D26 — can
leave it marked as crashed. From that moment every INSERT failed forever and
tracing silently wrote nothing, while `Selective_trace_events_logged` kept
climbing (it counts *enqueued* events, not committed rows), so the plugin
looked healthy from the outside. Because the damage is on disk rather than in
plugin state, this survived not only `enabled=OFF/ON` but even
`UNINSTALL`/`INSTALL PLUGIN` — matching the reported symptom exactly.

**Error codes.** The codes that actually reach the writer are the *raw handler*
values from `include/my_base.h`, not the mapped `ER_CRASHED_ON_USAGE` (1194)
one would expect: verified against a deliberately corrupted Aria index, the
writer observes errno **144** (`HA_ERR_CRASHED_ON_REPAIR`), and the user's
server reported **145** (`HA_ERR_CRASHED_ON_USAGE`). An implementation written
against the mapped codes alone would not have fixed the reported case.

**Fix.** `run_insert()` gains a recovery branch for corrupted-table errors
(126, 127, 144, 145, 180, plus the mapped 1034/1194/1195): it issues
`REPAIR TABLE mysql.selective_trace_events`, drains the result set that REPAIR
returns (otherwise the connection desyncs and every later query fails), and
retries the INSERT once. This is the natural counterpart to the existing
"recreate if missing" branch. New status counter
`Selective_trace_table_repairs` — a non-zero value is a signal that the server
did not shut down cleanly at some point, so it is worth surfacing rather than
repairing silently.

**Deliberately not auto-recovered.** Errors that represent a real operator
decision are still only counted and logged once: `1114` (table is full),
permission problems, and schema mismatches (e.g. `1054` after someone
`ALTER`s the log table). Silently dropping or rebuilding a table holding user
data to clear those would be more dangerous than stopping. Confirmed by test
that once such a condition is resolved externally, the writer resumes on its
own with no restart — the retry is per-INSERT, so there is no stuck state to
clear.

**Verification.** Corrupted an Aria index on disk to put the log table into a
genuine crashed state (errno 144) with `aria_recover_options=OFF`: before the
fix, writes failed indefinitely and survived UNINSTALL/INSTALL; after the fix,
the writer repaired the table automatically (`CHECK TABLE` → OK, counter at 1)
and the connection stayed usable. Separately verified that ON/OFF toggling
under concurrent load keeps collecting across every cycle (rows 29k → 181k over
six toggles) with RSS flat, that a healthy table resumes writes immediately,
and that MTR and the Valgrind battery still pass clean.

## D28. Validation battery (v1.2.4): DDL, SELECT and TABLE mode under sustained load

After the two TABLE-mode defects fixed in D26 (unbounded RSS growth) and D27
(writer stuck on a crashed log table), the mode needed evidence — not just
absence of new reports — that it is safe under the workloads people actually
run. TABLE is the most used output format, so the battery targets it directly.

**Unit tests: 157 → 242.** Three new groups covering the areas the earlier
suites under-tested:

- *DDL* — every DDL verb resolved from real statement text (`CREATE TABLE`,
  `CREATE INDEX`, `CREATE OR REPLACE VIEW`, `ALTER`, `DROP`, `TRUNCATE`,
  `RENAME`, plus `/*!40000 ALTER ... */` versioned-comment wrappers), the
  keyword→bit mapping, and the group invariant `CMD_DDL & CMD_DML == 0` so a
  `:ddl` filter can never catch DML.
- *SELECT* — plain, parenthesised, `UNION`, subquery, `JOIN`, optimizer-hint
  and CTE forms; and the inverse, that statements merely *containing* the word
  (`INSERT ... SELECT`, `CREATE TABLE ... AS SELECT`, `REPLACE ... SELECT`)
  are classified by their real verb, not as reads.
- *Edge/robustness* — a 60 KB statement, a 5 KB single keyword, a 9 KB leading
  comment before the verb, an unterminated comment, an embedded NUL, and
  200-char identifiers. These exercise the fixed-size command buffer that runs
  in the audit hot path, where an overflow would be a server crash. Run under
  Valgrind: 171 allocs / 171 frees, 0 errors.

**Integration battery on MariaDB 11.4.4** (TABLE output throughout):

| Phase | Workload | Result |
|---|---|---|
| DDL storm | 1,200 statements over 200 table lifecycles, `app:ddl` filter | all 1,200 captured and correctly classified; 0 failures |
| SELECT storm | 150k JOIN queries, concurrency 8 (~42k q/s) | 136,673 logged; **13,327 dropped** |
| Soak | 8 rounds of 150k SELECT + 40k UPDATE | 1.66M events, 0 write failures |
| Integrity | after 1.52M rows | 0 malformed rows, 0 rows from an unfiltered schema, `CHECK TABLE` OK |

The dropped events in the burst phase are the queue cap (`QUEUE_MAX_EVENTS`,
10,000) doing its job: at ~42k statements/s the writer cannot keep up, and the
design choice is to drop and count rather than grow the queue without bound.
That is the guard that keeps a burst from turning into the D26 failure mode.
Worth stating plainly in the docs rather than hiding: TABLE output is not
lossless under extreme burst, and `Selective_trace_events_dropped` is how you
detect it. FILE output has no such queue and does not drop.

**Memory, the primary question.** RSS across the soak: 433 → 441 → 486 → 531 →
541 → 547 → 547 → 547 → 547 MB. It plateaus: the last 570k events produced
**zero** RSS growth. Against the pre-D26 rate (~11 KB/event) the same 1.66M
events would have consumed roughly 18 GB.

**Valgrind, full lifecycle** (start → DDL storm → SELECT storm → DML →
error paths → filter churn → FILE/TABLE switch → enable toggle →
UNINSTALL/INSTALL → clean shutdown): 0 bytes definitely lost, 0 indirectly
lost, 0 still reachable, and **no plugin frame in any leak or error record**.
The single 336-byte "possibly lost" block is pre-existing server infrastructure
noise, present before these changes and unrelated to the plugin.

**Cross-schema isolation** was asserted rather than assumed: an unfiltered
schema was written throughout every phase, and the log table ended with
`COUNT(*) WHERE db='cold'` = 0. No crash, no signal, no corruption in the
error log across the entire battery.

## D29. Production crash post-mortem (v1.2.6): NULL per-connection state after UNINSTALL/INSTALL

**Report.** Right after "applying" 1.2.5 on a production MariaDB 11.4.4
(generic Linux tarball, 179 threads, `server_audit` also loaded), `mariadbd`
died with signal 11. The crashing thread's query was `SHOW GLOBAL STATUS`
(a monitoring connection); the faulting frame was outside `mariadbd` and
`libc`; the error log also carried an unrelated InnoDB "row size greater
than maximum allowed size (8126 bytes) for a record on index leaf page"
line from an application `ALTER TABLE` (confirmed at
`ha_innodb.cc:13127`, InnoDB-only — our log table is Aria).

**What was ruled out first, against the source.** (a) `SHOW GLOBAL STATUS`
racing `UNINSTALL`: `fill_status()` holds `LOCK_all_status_vars` (read) for
the whole callback loop and `remove_status_vars()` needs it for write before
`deinit()`/`dlclose()` run — structurally impossible, and a 20-session
`SHOW GLOBAL STATUS` storm across UNINSTALL/INSTALL did not crash.
(b) SHOW_FUNC callback ABI: `mysql_show_var_func` in 11.4.4 `plugin.h`
matches our four callbacks exactly. (c) The THDVAR blob size: 4017 bytes
strdup'ed vs `sizeof(StatementState)` = 4016 — no overflow.

**What found it.** A new ASan/UBSan harness (`scripts/asan-test.sh` +
`scripts/deep-battery.sh`): plugin built with
`-fsanitize=address,undefined`, loaded into the dev-built server with
`libasan` preloaded, driven by an adversarial workload that includes
UNINSTALL/INSTALL cycles under monitoring load. Two findings, both in that
path:

1. **UBSan: `get_state()` dereferenced NULL** (`selective_trace.cc:135`,
   from `handle_status_event` ← `notify`). Mechanism in `sql_plugin.cc`:
   `plugin_vars_free_values()` (UNINSTALL) frees the global default of a
   `MEMALLOC` THDVAR and sets it NULL; a session created in the window copies
   NULL (`sync_dynamic_session_variables`: `if (*pp) strdup`); the next
   INSTALL finds the existing bookmark, so the session's
   `dynamic_variables_version` is already current and the slot is never
   re-copied. First traced statement → NULL deref. Reproduced on the
   official `mariadb:11.4.4` image with 1.2.5: `signal 11`, frames
   `selective_trace.so(+0x5253)` ← `mysql_audit_notify` ←
   `general_log_write` ← `dispatch_command`, on a connection opened during
   the window (the *installer's own* client session in the repro; a
   monitoring agent in production). Present since 1.0.0 — every in-place
   upgrade was a loaded gun; 1.2.4 → 1.2.5 fired it.

2. **ASan: heap-use-after-free** of the sysvar `std::string` buffers:
   freed by `selective_trace_deinit` (thread reaping the plugin), read by
   `show_status_array` ← `fill_variables` (SHOW GLOBAL VARIABLES) on another
   thread — the sysvars stay registered until `plugin_del()` runs *after*
   `deinit()`. This was "item 6" of the 1.2.5 review, rated minor.

**Fixes.** `get_state()` allocates the slot with `my_malloc` when NULL
(freed by the server's `cleanup_variables` like the strdup'ed default;
`THDVAR()` is an lvalue), and all three callers tolerate NULL (stateless
trace). Sysvar storage became static objects that are never freed in
`deinit`. Bonus: PFS category shortened to `sel_trace` (the old one exceeded
`PFS_MAX_FULL_PREFIX_NAME_LENGTH`, so both rwlocks were uninstrumented and
`build_prefix: prefix+category is too long` was logged at every load);
JSON number buffer 64 → 96.

**Verification.** Official 11.4.4 image with 1.2.6: 3 rounds of UNINSTALL →
open monitor/app/installer sessions → INSTALL → all survive; 10 sessions of
`SHOW VARIABLES` across 12 UNINSTALL/INSTALL cycles; ASan/UBSan battery
(150 s storm, 10 cycles with window sessions) — 0 reports; Valgrind harness
extended with the window scenario; PFS instruments now visible; 242/242
unit tests. Lesson recorded in the harness itself: Valgrind alone had passed
every release since 1.0 — it serializes threads and does not instrument
the plugin's stores, so neither bug was visible to it.

## D30. "*" wildcard for selective_trace_schemas (v1.3.0)

Requested use case: count INSERT/UPDATE/DELETE across the whole server,
not one schema at a time — the natural next step after D22's per-connection
tracing, and a direct product request (not a bug fix).

**Where it does NOT go**: not a change to the fail-safe ("both lists empty
⇒ log nothing" stays exactly as-is — `*` must be set explicitly, it is not
a new default). Not a change to `selective_trace_tables`: a `*.table`
cross-schema table wildcard was considered (symmetric with the existing
`schema.*` whole-schema wildcard) but is out of scope for this request;
`*` there remains a literal, never-matching identifier, documented as such
so it is not a silent gap.

**Design**: `FilterRules` gained one field, `unsigned all_schemas_cmds`
(default 0 via in-class initializer — the struct stays an aggregate,
`gnu++11` default-constructs it fine), instead of a dedicated vector: only
one `*` entry is meaningful per filter set, so a scalar mask is simpler
than reusing `FilterEntry`/`add_entry` machinery built for a list. Parsing:
in `parse_filter_lists`, a schema token that strips down to exactly `"*"`
ORs into `all_schemas_cmds` instead of `rules.schemas` (duplicate `"*"`
entries merge the same way duplicate named entries do). Matching:
`match_schema` ORs `rules.all_schemas_cmds` in unconditionally (still
gated by the existing `db == NULL || db_len == 0` early return, so a
connection with no current schema still never matches `*`, consistent
with how a named schema entry already behaves). `match_table` is
deliberately untouched — the server already combines `match_table` and
`match_schema` per table event (`handle_table_event`) and per statement
fallback (`handle_status_event`), so updating `match_schema` alone is
sufficient for `*` to cover every table of every schema through the
existing call sites, with no new branch in the hot path.

**Verified**: unit tests (bare `*`, qualified, duplicate merge, combined
with a named schema, combined with `schema.*` table wildcards, backtick-
quoted, and the `*` in `selective_trace_tables` is inert — 31 new checks,
273 total). Live on the official 11.4.4 image: `selective_trace_schemas
='*:dml'` across three real schemas (`vendas`, `estoque`, `testdb`) logged
every INSERT/UPDATE/DELETE and none of the SELECTs; resetting the filter
to empty immediately stopped logging (fail-safe intact) and setting it
back to bare `*` resumed logging on the very next statement.

## D31. Release artifacts collapse to one `.so` per MariaDB series (v1.3.0 packaging)

The release matrix had 3 binaries: Ubuntu/11.4, EL8-EL9/11.4, EL8-EL9/12.3.
The Ubuntu one was redundant — D14 already notes the EL8 build (gcc-toolset-12,
glibc 2.17 floor) "covers EL8, EL9 e distros mais novas", and glibc is
backward-compatible (a binary built against an older glibc always loads on a
newer one, never the reverse). So the EL8-built `.so` for a given series
already satisfies Ubuntu/Debian too; the Ubuntu-specific build added nothing
but a second file with a narrower, misleading name.

What was wrong was treating the split as per-*OS*, when the only real binary
boundary is per-*MariaDB series* (11.4 vs 12.3 — the audit interface version,
0x0302 vs 0x0303, D18). Two series cannot be collapsed the same way: that
split is enforced by `mariadbd` itself at `INSTALL PLUGIN` (it checks the
plugin's compiled interface version), not a build-time choice we can work
around without runtime dispatch — not worth the complexity for this plugin.

**Verified before dropping the Ubuntu artifact**, not assumed: copied
`plugin_output-ol8/selective_trace.so` (the 11.4 EL8 build) onto the official
`mariadb:11.4.4` image (Ubuntu 24.04 base) in place of the Ubuntu-built one,
`INSTALL PLUGIN` → ACTIVE, full smoke test (FILE, TABLE, `*:dml` wildcard
across a real schema, UNINSTALL/INSTALL) — identical behavior to the
Ubuntu-built binary.

**From 1.3.0 on, every release ships exactly 2 binaries**: one per MariaDB
series (currently 11.4 and 12.3+), each built against the EL8 toolchain and
each covering every homologated Linux distro for that series. The `dev`
(Ubuntu) container stays for day-to-day development convenience only — its
`.so` is never packaged into a release.

## D32. Windows CI: every run had failed since v1.2.0 — a quoting bug, not a build bug

`windows.yml` (`workflow_dispatch` / push of a `v*` tag) had **never**
produced a `.dll`: every run (main, every version tag through v1.3.0)
failed at the "Configure" step in under a second, before CMake even wrote
`CMakeOutput.log`/`CMakeError.log` — so the "Dump CMake diagnostics on
failure" step had nothing to upload, and the failure was invisible from the
Actions UI (no admin token on hand to pull raw job logs either).

**Root cause, reproduced locally** (same toolchain: VS Build Tools 2022,
CMake 4.4.4, win_bison, same MariaDB 11.4.4 source, same command): pwsh's
native-argument passing mangles an *unquoted* `-DNAME=3.5`-shaped token —
`cmake.exe` receives `-DCMAKE_POLICY_VERSION_MINIMUM=3` and a stray `.5` as
a second, separate argument (confirmed with `cmake -E echo` in isolation:
unquoted prints `...=3 .5`, quoted prints `...=3.5` intact). CMake logs the
stray `.5` as "Ignoring extra path from command line" and then fails at
`CMakeLists.txt:17 (CMAKE_MINIMUM_REQUIRED)`: *"Invalid
CMAKE_POLICY_VERSION_MINIMUM value \"3\". A numeric major.minor[.patch...]
must be given."* — the exact point and exit shape every CI run showed.

**Fix**: quote the value — `"-DCMAKE_POLICY_VERSION_MINIMUM=3.5"` instead of
the bare token — in `windows.yml`. Nothing else in the workflow was at
fault: `-DBISON_EXECUTABLE="${{ ... }}"` was already fully quoted and never
hit this.

**Verified**: configure (same flags as `windows.yml`, MariaDB 11.4.4) now
reaches "Configuring done" / "Generating done" and lists `SELECTIVE_TRACE,
Server plugin MODULE` among the enabled features — exit 0.

## D33. Two real Windows runtime crashes fixed; a third left open because it was only reproduced on an unsupported server

With D32's CI fix landed, a report came in against the user's own local
Windows install: `SET GLOBAL selective_trace_output='TABLE'` took the
`mariadb` service down. That server is MariaDB 10.6.10 — outside this
plugin's supported range (11.4+/12.3+, D18's audit-ABI split) — so the
first question was whether to even investigate on it. Decided yes, because
reproducing and fixing a crash doesn't require the crash to be on a
supported version; it only requires caution about which fixes get recorded
as "confirmed" for supported servers versus "observed on this one install."

**Bug #1 — confirmed, affects every Windows build, not 10.6.10-specific.**
`output_typelib` and the THDVAR default blob were initialized by
`__attribute__((constructor))` functions (same pattern `server_audit` uses
on Linux). That attribute is a GCC/Clang extension; MSVC accepts it
silently and never calls the function — no warning, no error. The struct
stayed zero-initialized, so `find_type()` dereferenced a NULL
`type_names` on the very first `SET GLOBAL selective_trace_output=...` on
*any* Windows build of the plugin, not just this server. Reproduced live
against the user's 10.6.10 service, then fixed by converting both to C++
static-object constructors (`So_init`, `Typelib_init`), which every
supported compiler (GCC, Clang, MSVC) guarantees runs before first use of
the namespace they're declared in. Re-verified live: the command that used
to take the service down now succeeds and the service stays up.

**Bug #2 — confirmed mechanism, fix verified independently, but the
downstream symptom it was chasing did not fully clear.** MariaDB's plugin
"services" (`libservices/*.c`: `sql_service`, `debug_sync_service`, etc.)
are each a global function-table pointer that starts out holding a
version-marker constant; at plugin-load time the server looks the symbol
up by name in the just-loaded module (`sql_plugin.cc`) and overwrites it
with the real table. None of those globals are declared
`MYSQL_PLUGIN_EXPORT`. On Linux this is a non-issue — ELF exports every
global symbol from a `.so` by default — but a normal MSVC DLL exports
*nothing* unless marked, so the server's lookup never finds `sql_service`
in our `.dll` and never patches it. Confirmed by `dumpbin /EXPORTS`
(symbol absent) and fixed with `WINDOWS_EXPORT_ALL_SYMBOLS` on the
plugin's CMake target — confirmed present and resolvable afterward via an
external `GetProcAddress` test. This is the correct, general fix for the
mechanism and is kept regardless of what follows.

**What's still open.** Even with bug #2's fix deployed, TABLE mode's
writer thread still crashed on the 10.6.10 test server, in `ensure_conn()`
→ `mysql_init()`, and a debug print showed `sql_service` still held the
unpatched version-marker value at the very first plugin `init()` call —
meaning the server-side patch step isn't completing for this symbol in
this environment even though the symbol is now genuinely exported. An
attempt to settle whether this is a 10.6.10-only artifact (an unsupported,
older server whose plugin-loading internals may differ) or a gap that also
reaches 11.4+/12.3+ on Windows was started — building an officially
supported 11.4.4 server from source on Windows to retest — and abandoned:
a from-source checkout has no `mariadb-install-db.exe`-style bootstrap and
`--initialize-insecure` isn't accepted by that build, so standing up a
fresh datadir to test against turned into a disproportionate yak-shave.

**Decision**: ship bugs #1 and #2 as confirmed fixes (both are general
Windows-portability corrections, independent of server version). Do
**not** record the writer-thread crash as a known bug of a supported
MariaDB series — it has only ever been observed against a server this
plugin doesn't support. Instead, downgrade TABLE mode on Windows from
"supported" to "not yet homologated" in the docs until it's retested
against the actual CI-built `.dll` (`windows.yml`, which builds against
the real 11.4.4/12.3.2 source) on an officially supported server. FILE
mode has no dependency on plugin services and is unaffected.

## D34. `windows.yml`: pin `windows-2022`, not `windows-latest` — the label moved to VS2026

The v1.3.1 tag push failed `windows.yml` again, on both matrix jobs, in ~1s
at the "Configure" step — superficially the same signature as D32's quoting
bug, but D32's fix was verified present in the pushed YAML. The actual log
(the GitHub API refuses job logs without admin-on-repo auth, and the web UI
needs login that wasn't available in-session; the user pulled it manually)
showed a different, unrelated error:

```
CMake Error at CMakeLists.txt:40 (PROJECT):
  Generator
    Visual Studio 17 2022
  could not find any instance of Visual Studio.
```

Confirmed (web search against GitHub's own changelog and the
`actions/runner-images` release notes): the `windows-latest` label moved
from Windows Server 2022 to **Windows Server 2025 with Visual Studio
2026** (migration ran 2025-09; VS2026 lives under
`C:\Program Files\Microsoft Visual Studio\18\Enterprise`, no VS2022
anywhere on the image). Our CMake invocation hard-codes the
`"Visual Studio 17 2022"` generator, which only matches an installed
VS2022 — there is none anymore, hence the immediate, pre-build failure.
This was never a bug in the plugin's CMake flags; `windows-latest` is a
moving target GitHub explicitly reserves the right to re-point, and our
Configure step reproduced successfully every time *locally*, against a
machine that still has VS2022 installed — the drift only showed up on
GitHub's own runner.

**Fix**: `runs-on: windows-2022` instead of `windows-latest` — GitHub's
own 2026-05-14 changelog names this exact label as the supported way to
stay on VS2022. `windows-2022` has no announced removal date as of this
writing, but it is a GA image under GitHub's "latest 2 OS versions" policy,
so it is a candidate for retirement later; if `windows-2022` ever
disappears, the real fix is bumping the CMake generator to whatever VS
version replaces it (VS2026 → `"Visual Studio 18 2026"`, name unconfirmed),
not chasing `-latest` again.

**Not yet verified**: this fix was pushed without a live CI run to confirm
it (no way to trigger `workflow_dispatch` or watch Actions without the
user's GitHub login in this session) — re-check the next tag push or ask
the user to dispatch it manually.
