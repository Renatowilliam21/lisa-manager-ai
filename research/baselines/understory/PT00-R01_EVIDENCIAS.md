# PT00-R01 — Registro cumulativo de evidências do Understory

**Projeto:** LISA Manager AI v0.2.0 Full Stack Edition — LISA/IFCE Campus Boa Viagem.  
**Data do registro:** 24/12/2026.  
**Estado:** em andamento; suíte integral aprovada sem paralelismo; integridade confirmada; auditoria estática e matriz elaboradas, ADR proposto, ensaios e gate de integração pendentes.

## 1. Rastreabilidade

- Fonte: saídas de terminal PowerShell informadas pelo coordenador na conversa. Não são logs brutos assinados nem resultados de execução independente pelo redator.
- Baseline documental LISA: commit `28870241dee69e04817971f32059cc6d2c4a874f`.
- Understory: [maricastroc/understory](https://github.com/maricastroc/understory), versão 0.1.0, referência [000249cba66d8b7e7ca62105907b2d6ff59c45af](https://github.com/maricastroc/understory/tree/000249cba66d8b7e7ca62105907b2d6ff59c45af).
- Objetivo: avaliar reprodutibilidade técnica do Understory como referência para o LISA Evidence Engine, antes da implementação do LISA.

## 2. E01 — Ambiente e instalação

| Item | Observação |
|---|---|
| Host | Windows, PowerShell, WSL2 (Ubuntu) |
| Git host | 2.53.0.windows.1 |
| Node/npm host | 24.13.0 / 11.6.2 |
| Docker / Compose | 29.6.1 / 5.3.0 |
| Contêiner | lisa-understory-audit; referência node:22-bookworm; versão exata de Node e digest da imagem pendentes de captura |
| npm no contêiner | 10.9.9 |
| Diretório | /work/understory, clone separado da cópia montada em /source |
| Checkout | detached HEAD no SHA indicado, confirmado por git rev-parse HEAD |
| Instalação | npm ci --no-audit --no-fund; 754 pacotes em aproximadamente 3 min |
| Prisma | Cliente 6.19.3 gerado em 120 ms |
| Avisos | whatwg-encoding@3.1.1 e prebuild-install@7.1.3 depreciados |

O manifesto do Understory exige Node 22.x. A geração do cliente Prisma não comprova conectividade ou migrations. Não houve atualização de dependências na etapa reportada. Hash SHA-256 do package-lock registrado anteriormente: `76941869C855CF26D46CC518949AAA80F88B5C3BF30B7ADB3C9375F4A2C5E54C`; conferir dentro do contêiner.

## 3. E02 — Primeira execução da suíte completa

```powershell
docker exec -w /work/understory lisa-understory-audit npm test
```

| Indicador | Resultado |
|---|---:|
| Arquivos aprovados | 138/139 |
| Arquivos com falha | 1 |
| Testes aprovados | 1280/1281 |
| Testes com falha | 1 |
| Aprovação por teste | 99,92% |
| Duração total | 147,24 s |

Trecho do resultado informado:

```text
FAIL dom src/components/investigator/case-view-in-portuguese.test.tsx
> the case view without a line, in Portuguese
> names its sections, counts and verdict in Portuguese
Error: Test timed out in 5000ms.
Test Files  1 failed | 138 passed (139)
Tests       1 failed | 1280 passed (1281)
Start at    14:02:37
Duration    147.24s (transform 17.38s, setup 14.78s,
            import 75.86s, tests 183.95s, environment 87.34s)
```

O teste inclui checagem de acessibilidade com axe na revisão auditada. Foi identificado timeout, e não uma falha específica de asserção. Fuso das horas emitidas pelo Vitest não confirmado.

## 4. E03 — Primeira reexecução isolada

```powershell
docker exec -w /work/understory lisa-understory-audit npm test -- --project dom src/components/investigator/case-view-in-portuguese.test.tsx
```

Saída informada:

```text
RUN v4.1.9 /work/understory

✓ dom src/components/investigator/case-view-in-portuguese.test.tsx (7 tests) 5117ms
  ✓ names its sections, counts and verdict in Portuguese 2773ms
  ✓ marks the writer's sentences with their language and keeps the labels out of it 347ms
  ✓ keeps what the auditor and core wrote as written, marked as English 718ms
  ✓ tells the file-level note in Portuguese and an error from the writer as written 488ms
  ✓ shows the general question in Portuguese when none was asked, and an out-of-scope answer 303ms

Test Files  1 passed (1)
Tests       7 passed (7)
Start at    14:06:29
Duration    10.10s (transform 724ms, setup 324ms, import 1.27s,
            tests 5.12s, environment 2.65s)
```

| Indicador | Resultado |
|---|---:|
| Arquivos aprovados | 1/1 |
| Testes aprovados | 7/7 (100%) |
| Teste anteriormente com timeout | aprovado em 2773 ms |
| Limite original | 5000 ms |
| Margem em relação ao limite | 2227 ms |
| Duração dos testes no arquivo | 5117 ms |
| Duração total | 10,10 s |

Os 5117 ms correspondem ao conjunto de sete testes, não ao teste individual. A saída não individualiza os tempos dos outros dois testes. Não foi utilizado argumento de ampliação de timeout.

## 5. E04 e E05 — Segundo e terceiro retestes isolados

Fonte adicional: arquivo fornecido pelo coordenador, `Texto colado(20261224-142042).txt` (25.220 bytes, SHA-256 `e966080415411a30180f96965b7dff064182fe3352d4f521abbd83cf5a2f3cf9`). A primeira linha do arquivo começa com um fragmento do comando; a invocação Vitest e o resultado estão presentes. Horas conforme logs, fuso não identificado.

Comando utilizado individualmente, sem alteração de timeout:

```powershell
docker exec -w /work/understory lisa-understory-audit npm test -- --project dom src/components/investigator/case-view-in-portuguese.test.tsx
```

| Evidência | Início | Arquivos | Testes aprovados | Tempo do teste-alvo (ms) | Tempo do arquivo (ms) | Total (s) |
|---|---|---:|---:|---:|---:|---:|
| E03 | 14:06:29 | 1/1 | 7/7 | 2773 | 5117 | 10,10 |
| E04 | 14:12:46 | 1/1 | 7/7 | 2111 | 3887 | 7,78 |
| E05 | 14:14:26 | 1/1 | 7/7 | 2036 | 3303 | 7,46 |

Vitest 4.1.9. Alvo: `names its sections, counts and verdict in Portuguese`. Em todas as três observações isoladas: 100% de aprovação. Para o alvo, média 2306,67 ms, mediana 2111 ms, desvio-padrão amostral 405,59 ms, mínimo 2036 ms e máximo 2773 ms (n=3). Não inferir tendência temporal ou estabilidade universal a partir dessa amostra.

## 6. E06 — Segunda execução da suíte completa

```powershell
docker exec -w /work/understory lisa-understory-audit npm test
```

Resultado informado:

```text
FAIL dom src/components/investigator/case-view-in-portuguese.test.tsx
> the case view without a line, in Portuguese
> names its sections, counts and verdict in Portuguese
Error: Test timed out in 5000ms.
Test Files  1 failed | 138 passed (139)
Tests       1 failed | 1280 passed (1281)
Start at    14:14:42
Duration    134.95s (transform 17.40s, setup 15.46s,
            import 69.36s, tests 169.71s, environment 84.35s)
```

O arquivo com a falha permaneceu com 6 de 7 testes aprovados, duração 8057 ms. Foi novamente o mesmo teste, mesma mensagem e limite de 5000 ms. Não há tempo individual de conclusão bem-sucedida para esse teste nas suítes completas.

| Condição | Execuções | Aprovações do alvo | Resultado geral por execução |
|---|---:|---:|---|
| Suíte completa original | 2 | 0/2 | 1280/1281 (99,92%) |
| Arquivo isolado | 3 | 3/3 | 7/7 (100%) |

Os conjuntos não são independentes em relação ao universo de casos. Não somar resultados para afirmar quantidade de testes distintos. As durações totais das duas suítes foram 147,24 e 134,95 s.

### 6.1. Evidência do núcleo

Contagem extraída das linhas de aprovação do log E06 com caminho iniciado por `packages/core/`: 38 arquivos, 412 testes aprovados, sem falha reportada nesse subconjunto. Exemplos de mecanismos cobertos: coleta local/GitHub/GitLab, histórico e blame, verificação, proveniência, citações, contradições, síntese, classificação e contexto de código. Este subconjunto integra os 1281 testes; não representa nova suíte executada independentemente. A interpretação decorre dos nomes dos arquivos e da saída, não de uma auditoria integral das asserções. Qualidade com LLM real, compatibilidade com LISA e desempenho operacional continuam pendentes.

## 7. E07 e E08 — Verificações estáticas

```powershell
docker exec -w /work/understory lisa-understory-audit npm run typecheck
docker exec -w /work/understory lisa-understory-audit npm run lint
```

Saída E07: `tsc --noEmit`, retorno ao prompt sem diagnóstico de erro.
Saída E08: `eslint`, retorno ao prompt sem diagnóstico de erro.
Não foram impressos códigos de saída nem tempos. Classificação: sem erros reportados; confirmação explícita dos códigos de saída pendente. Nenhum ajuste de código foi solicitado.

## 8. Interpretação após E06 (histórico)

- A falha do alvo ocorreu em 2/2 suítes completas; não ocorreu em 3/3 retestes isolados. Timeout associado à condição de execução observada, não confirmado como defeito funcional.
- Hipóteses a investigar: concorrência entre arquivos, carga, recursos do contêiner/host, interação entre testes. Não se estabeleceu causalidade nem se atribui a falha ao axe.
- As duas suítes integrais permanecem com uma falha. Nenhuma deve ser classificada como totalmente aprovada.
- As durações são métricas do ambiente de testes automatizados, não latência de análise por IA.
- Não demonstrados: conectividade de banco, E2E, chamadas LLM, custos, qualidade do Evidence Engine ou desempenho de produção. Tampouco foram medidos CPU/memória durante as execuções.
- Não houve confirmação de alteração de código/configuração entre as execuções; os comandos informados mantiveram o mesmo timeout. Confirmar integridade atual do checkout e lockfile.

## 9. Protocolo diagnóstico proposto após E06 (histórico; execução registrada em E09–E10)

Manter o baseline intacto. Executar a mesma suíte integral, desabilitando exclusivamente o paralelismo entre arquivos via CLI, mantendo 5000 ms:

```powershell
docker exec -w /work/understory lisa-understory-audit npm test -- --no-file-parallelism
$LASTEXITCODE
```

Referência: [Vitest 4, CLI](https://v4.vitest.dev/guide/cli) e [fileParallelism](https://vitest.dev/config/fileparallelism.html). A opção limita a concorrência entre arquivos a um worker; não implica desabilitar concorrência interna de testes. Registrar a saída e duração, repetir para confirmação se necessário. Aprovação sem paralelismo reforçará associação à concorrência entre arquivos, sem provar causa exclusiva. Se o timeout persistir, investigar isolamento e recursos; só em etapa separada avaliar timeout ampliado, sem substituir observações originais.

Capturar metadados (comandos somente de leitura):

```powershell
docker exec lisa-understory-audit node -v
docker exec lisa-understory-audit npm -v
docker exec -w /work/understory lisa-understory-audit git rev-parse HEAD
docker exec -w /work/understory lisa-understory-audit git status --short
docker exec -w /work/understory lisa-understory-audit sha256sum package-lock.json
docker inspect --format '{{.Image}}' lisa-understory-audit
docker image inspect node:22-bookworm --format '{{json .RepoDigests}}'
```

Comparar identidade do contêiner com a imagem de referência; a etiqueta pode ter mudado. Para confirmação estática, executar os comandos seguidos imediatamente de `$LASTEXITCODE`. Preservar logs brutos e revisar antes de publicação.

| Etapa | Situação |
|---|---|
| Fixação inicial da revisão e instalação | Concluída |
| Duas suítes completas originais | Executadas; uma falha por timeout em cada |
| Três retestes isolados | Aprovados |
| Typecheck e lint | Sem erros reportados; códigos de saída pendentes |
| Diagnóstico com paralelismo entre arquivos desabilitado | Pendente |
| Captura de identificação exata do ambiente e integridade | Pendente |
| Avaliação arquitetural do núcleo relevante ao LISA | Pendente; evidência automatizada favorável |
| Enquadramento de reutilização/adaptação e limites | Pendente |

PT00-R01 permanece em andamento. Não iniciar implementação do LISA nesta etapa.

## 10. Histórico cumulativo

| Evidência | Data do registro | Descrição |
|---|---|---|
| E01 | 24/12/2026 | Ambiente e dependências |
| E02 | 24/12/2026 | Suíte completa inicial |
| E03 | 24/12/2026 | Primeiro reteste isolado |
| E04 | 24/12/2026 | Segundo reteste isolado |
| E05 | 24/12/2026 | Terceiro reteste isolado |
| E06 | 24/12/2026 | Segunda suíte completa; mesmo timeout |
| E07 | 24/12/2026 | Typecheck sem erros reportados |
| E08 | 24/12/2026 | ESLint sem erros reportados |

## 11. E09 — Suíte integral sem paralelismo entre arquivos

Fonte: `Texto colado(20261224-144849).txt` (42.691 bytes; SHA-256 `3fc9a3e75b03a6ef4b762a2dc24a04ae1d6a7a69fec109f12f05e7c2b26be7ce`). O arquivo contém novamente E04–E08, que não são novas repetições, seguido de E09 e E10. Horários conforme o terminal, fuso não confirmado.

```powershell
docker exec -w /work/understory lisa-understory-audit npm test -- --no-file-parallelism
$LASTEXITCODE
```

```text
RUN v4.1.9 /work/understory
✓ dom src/components/investigator/case-view-in-portuguese.test.tsx (7 tests) 3014ms
  ✓ names its sections, counts and verdict in Portuguese 1815ms
Test Files  139 passed (139)
Tests       1281 passed (1281)
Start at    14:42:49
Duration    197.28s (transform 8.13s, setup 6.27s, import 35.00s,
            tests 80.50s, environment 40.26s)
$LASTEXITCODE
0
```

| E09 | Arquivos aprovados | Testes aprovados |
|---|---:|---:|
| DOM | 30/30 | 279/279 |
| Node | 109/109 | 1002/1002 |
| Total | 139/139 | 1281/1281 |
| Subconjunto packages/core/ (incluído no grupo Node) | 38 | 412 |

Contagens por grupo extraídas das linhas de aprovação E09. Código de saída 0 explicitamente observado. O comando não alterou o timeout por CLI. A nova condição não substitui a condição padrão E02/E06.

### Complemento de E06

O novo arquivo inclui a linha detalhada do teste com falha em E06: `× names its sections, counts and verdict in Portuguese 5144ms`. Portanto, 5144 ms é a duração reportada da falha (não duração de uma conclusão bem-sucedida).

| Evidência | Condição | Testes aprovados | Duração total (s) | Duração alvo (ms) |
|---|---|---:|---:|---:|
| E02 | Suíte padrão 1 | 1280/1281 | 147,24 | timeout; duração individual não informada |
| E03 | Isolado 1 | 7/7 | 10,10 | 2773 |
| E04 | Isolado 2 | 7/7 | 7,78 | 2111 |
| E05 | Isolado 3 | 7/7 | 7,46 | 2036 |
| E06 | Suíte padrão 2 | 1280/1281 | 134,95 | 5144 (falha) |
| E09 | Suíte sem paralelismo entre arquivos | 1281/1281 | 197,28 | 1815 |

Média das duas suítes padrão: 141,095 s. E09 levou mais 56,185 s (+39,82%). O alvo aprovado em E09 utilizou 36,3% do limite nominal de 5000 ms. O resultado (1/1 na condição não paralela, 0/2 nas suítes padrão, 3/3 isolado) reforça a hipótese de sensibilidade às condições de concorrência; não estabelece causalidade exclusiva, estabilidade geral nem comparação estatística robusta. Sem métricas de CPU/RAM.

## 12. E10 — Identificação do ambiente experimental

| Item | Valor observado |
|---|---|
| Node.js no contêiner | v22.24.0 |
| npm no contêiner | 10.9.9 |
| HEAD | `000249cba66d8b7e7ca62105907b2d6ff59c45af` |
| git status --short | saída vazia |
| SHA-256 do package-lock.json no contêiner | `0971e0ecd43aba5860597e3c0f92a52affab753a6b8ed28b58f3575c70767ed3` |
| ID da imagem do contêiner | `sha256:9e8b1147e80ab337b0f2f41bfac690fea276ca07260da6131096cee403152d63` |

O commit coincide com o fixado. A saída vazia indica ausência de alterações visíveis ao git status padrão; não garante identidade byte a byte entre cópias nem ausência de arquivos ignorados. ID da imagem Docker não equivale necessariamente ao digest de distribuição (RepoDigests).

**Pendência de integridade:** o lockfile do contêiner tem SHA-256 diferente do registrado anteriormente (E01: `76941869C855CF26D46CC518949AAA80F88B5C3BF30B7ADB3C9375F4A2C5E54C`). Possível diferença de finais de linha Windows CRLF/Linux LF, mas não demonstrada. Não modificar ou regenerar o lockfile. Comparar os bytes da revisão Git com a cópia do contêiner, os finais de linha e o hash no host.

```powershell
docker exec -w /work/understory lisa-understory-audit bash -lc 'git show HEAD:package-lock.json | sha256sum'
docker exec -w /work/understory lisa-understory-audit git ls-files --eol package-lock.json
git -C C:\dev\understory ls-files --eol package-lock.json
Get-FileHash -Algorithm SHA256 C:\dev\understory\package-lock.json
docker image inspect sha256:9e8b1147e80ab337b0f2f41bfac690fea276ca07260da6131096cee403152d63 --format '{{json .RepoDigests}}'
```

Se o hash do blob do commit coincidir com o hash observado no contêiner, a identidade do lockfile do contêiner com o blob estará confirmada. Para relacionar o hash anterior ao atual, verificar origem e normalização de finais de linha; não assumir que sejam iguais ou que haja alteração funcional. Registrar ausência de RepoDigests se vier vazio. Os códigos de saída TypeScript e ESLint seguem não documentados; a saída sem erros já foi registrada.

## 13. Situação e decisão de avanço após E09–E10 (histórico)

| Etapa | Situação atual (após E09–E10) |
|---|---|
| Revisão e instalação | Concluídas |
| Suítes com configuração padrão | 2/2 com o mesmo timeout |
| Retestes isolados | 3/3 aprovados |
| Suíte integral sem paralelismo entre arquivos | 1/1 aprovada; 1281/1281; exit 0 |
| Typecheck e lint | Sem erros reportados; códigos de saída pendentes |
| Identificação de Node/npm, commit, status e ID da imagem | Capturada |
| Verificação de integridade do lockfile / digest de distribuição | Pendente |
| Auditoria do núcleo e mapeamento de reutilização | Pendente |

Decisão recomendada: aceitar E09 como referência de execução funcional controlada, mantendo E02/E06 disponíveis; uma nova repetição não paralela é opcional para reforçar a estabilidade, não é pré-requisito para iniciar a auditoria arquitetural. Antes de fechar formalmente PT00-R01, esclarecer a divergência de hash e completar metadados. Qualidade em chamadas reais de IA, banco, E2E e integração LISA não testadas. A auditoria deve avaliar contratos, coleta/proveniência/verificação, dependências, licença e isolamento do núcleo, limites de reutilização e compatibilidade com NestJS/React/Vite/Prisma/MySQL/Redis/BullMQ/AI SDK. Não iniciar implementação.

| Nova evidência | Data do registro | Descrição |
|---|---|---|
| E09 | 24/12/2026 | Suíte integral sem paralelismo entre arquivos aprovada |
| E10 | 24/12/2026 | Metadados de ambiente e divergência de hash |

## 14. E11 — Verificação de integridade do lockfile

Data: 24/12/2026. Fonte: saída PowerShell enviada na conversa, não execução independente pelo redator.

Repetidos os metadados de E10: Node v22.24.0, npm 10.9.9, HEAD `000249cba66d8b7e7ca62105907b2d6ff59c45af`, git status --short vazio, ID de imagem `sha256:9e8b1147e80ab337b0f2f41bfac690fea276ca07260da6131096cee403152d63`. Esses valores são confirmações, não uma nova suíte de testes.

| Origem | SHA-256 do package-lock.json | Finais de linha |
|---|---|---|
| Blob de HEAD (git show HEAD:package-lock.json) | `0971e0ecd43aba5860597e3c0f92a52affab753a6b8ed28b58f3575c70767ed3` | índice LF informado |
| Arquivo no contêiner | `0971e0ecd43aba5860597e3c0f92a52affab753a6b8ed28b58f3575c70767ed3` | i/lf w/lf |
| Arquivo no Windows | `76941869C855CF26D46CC518949AAA80F88B5C3BF30B7ADB3C9375F4A2C5E54C` | i/lf w/crlf |

O hash do contêiner coincide com o hash do blob versionado em HEAD. O hash do host coincide com aquele registrado inicialmente em E01. O Git informa conversão dos finais de linha na árvore de trabalho Windows (CRLF) em contraste com o índice e contêiner (LF). Esses dados corroboram a explicação da divergência por finais de linha. Não foi refeito o hash do arquivo Windows após normalização explícita; portanto não se atribui matematicamente toda a divergência exclusivamente a CRLF, embora a identidade do arquivo efetivamente usado no contêiner com a revisão Git esteja confirmada pelos hashes. Não há necessidade de regenerar o lockfile ou repetir npm ci por esse motivo.

Situação: integridade do lockfile da execução no contêiner confirmada. RepoDigests da imagem não apresentado; o ID da imagem local foi capturado. Exit codes de typecheck/lint continuam sem registro explícito. O exit 0 retomado na mensagem refere-se ao resultado já registrado de E09, não a uma nova execução.

## 15. E12 — Início da auditoria arquitetural (inspeção estática preliminar)

Fonte: arquivos consultados diretamente no GitHub na revisão fixada `000249cba66d8b7e7ca62105907b2d6ff59c45af`, em 24/12/2026. Não houve implementação nem teste de integração.

| Arquivo consultado | Constatação | Consequência para o LISA |
|---|---|---|
| [Manifesto raiz](https://github.com/maricastroc/understory/blob/000249cba66d8b7e7ca62105907b2d6ff59c45af/package.json) | Workspaces npm, Node 22.x, TypeScript, Next.js 16.2.10, React 19.2.4, Prisma 6.19.3, AI SDK 7 (faixas declaradas) | Manter NestJS e React/Vite; não importar a aplicação inteira |
| [Manifesto do núcleo](https://github.com/maricastroc/understory/blob/000249cba66d8b7e7ca62105907b2d6ff59c45af/packages/core/package.json) | @understory/core é privado, ESM e usa ./src/index.ts como main; dependências ai, @ai-sdk/groq, zod | Candidato a encapsulamento/reutilização seletiva, não distribuição npm pública pronta |
| [Entrada do núcleo](https://github.com/maricastroc/understory/blob/000249cba66d8b7e7ca62105907b2d6ff59c45af/packages/core/src/index.ts) | Exporta investigate, anchorQuestion, parseLocation, traceProvenance, readAnswer, cosmeticOrigin, runWithTokens e tipos | Avaliar contratos, empacotamento e isolamento do núcleo |
| [Orquestração](https://github.com/maricastroc/understory/blob/000249cba66d8b7e7ca62105907b2d6ff59c45af/packages/core/src/investigate.ts) | collect → narrate (synthesize → checkEntailment opcional → verify); sem modelo retorna evidências, sem narrativa; erros de síntese também preservam evidências após coleta bem-sucedida | Referência para coleta independente, verificação e degradação explícita; avaliar tratamento de falhas de coleta e auditoria |
| [Prisma schema](https://github.com/maricastroc/understory/blob/000249cba66d8b7e7ca62105907b2d6ff59c45af/prisma/schema.prisma) | PostgreSQL; modelo Investigation com resultado JSON | Não importar persistência ou migrations; LISA permanece MySQL/Prisma e usa modelagem própria |
| [Licença](https://github.com/maricastroc/understory/blob/000249cba66d8b7e7ca62105907b2d6ff59c45af/LICENSE) | MIT, copyright 2025–2026 Mariana Castro | Preservar aviso de licença e autoria em reutilização de cópias ou partes substanciais; auditar dependências e terceiros |

Recomendação preliminar, não ADR aprovada: separar a camada de domínio e orquestração LISA da lógica de evidência inspirada no Understory; encapsular acesso a repositórios, síntese e auditoria por interfaces/adaptadores; manter controle de projetos, bolsistas, agendas, impedimentos, Telegram, relatórios e dashboard no LISA. Investigar segurança contra entradas não confiáveis e tokens, versionamento de evidências, atribuição de fontes, isolamento de execução, contratos de dados, ESM/TypeScript, testes de integração, condições de uso das dependências e compatibilidade com a stack obrigatória. Não inferir compatibilidade operacional, qualidade da IA ou cobertura de requisitos a partir de análise estática.

## 16. Situação atual após E11–E12

- Concluídos: ambiente, revisão fixada, instalação, 3 retestes isolados, 2 suítes padrão (com timeout), 1 suíte sem paralelismo entre arquivos (1281/1281, exit 0), metadados principais, integridade do lockfile no contêiner.
- Registrados com ressalva: TypeScript e ESLint sem erros reportados (sem códigos de saída); ID de imagem sem RepoDigests; teste de causa do timeout limitado às condições observadas.
- Em andamento: auditoria arquitetural inicial, matriz de reutilização e adaptação por componente, ADR e relatório conclusivo de PT00-R01.
- Pendentes: E2E, banco de dados, LLM real, validação operacional e avaliação científica do Evidence Engine.
- Sem implementação do LISA. Não houve commit do relatório no GitHub.

| Nova evidência | Data | Descrição |
|---|---|---|
| E11 | 24/12/2026 | Integridade do lockfile confirmada no contêiner; CRLF/LF identificado |
| E12 | 24/12/2026 | Inspeção estática preliminar do núcleo e arquitetura |


## 17. E13 — Auditoria aprofundada estática (24/12/2026)

Revisão Understory 000249cba66d8b7e7ca62105907b2d6ff59c45af. A árvore Git recursiva não truncada enumerou 132 blobs em packages/core. Consulta por SHA recuperou todos os 132 arquivos com SHA de blob retornado igual ao inventário: 57 módulos de produção, 35 declarações de tipos, 38 arquivos de testes, 1 auxiliar de teste e 1 manifesto. Foram analisados contratos, exports/imports, fluxo de coleta, limites, verificação, prompts, cache e riscos de adaptação; casos representativos de testes inspecionados. Isso não mede cobertura de código nem representa revisão formal de cada instrução. Baseline LISA 28870241dee69e04817971f32059cc6d2c4a874f: PT00-R01, RF/RNF/CT, ADR-002, 006–010, arquitetura Evidence Engine e protocolos científicos consultados.

Artefato: PT00-R01_AUDITORIA_CORE.md, com inventário de blobs e links, diagnóstico e planejamento de 15 casos negativos/controle e piloto de 24 casos (proposto). Observações: verificação upstream não exige todas citações válidas por claim; quote normalizado não equivale à igualdade literal; auditoria limitada a 6 claims elegíveis, cobertura parcial; coleta limitada e fallback arquivo, IDs locais e cache sem escopo de autorização LISA, provedor Groq por configuração. São riscos de transposição identificados por inspeção, não explorações ou falhas comprovadas em produção. Não foram realizados novos testes dinâmicos, chamadas a LLM, banco, benchmark, integração ou implementação.

## 18. E14 — Matriz de decisão de reaproveitamento (proposta)

PT00-R01_MATRIZ_REUTILIZACAO.md: 26 grupos; 2 candidatos a reaproveitamento seletivo (R), 12 adaptação (A), 7 inspiração/implementação própria (I), 3 futuro (F), 2 não incorporar (X). Não é porcentagem de código. Mapeamento para RF/RNF/CT, contratos e critérios de aceitação. Priorizar domínio próprio e adaptadores NestJS; não incorporar UI Next.js, PostgreSQL, score heurístico ou token fallback global. Licença MIT da revisão confirmada; revisão de dependências transitivas, termos de dados, custo e testes de contrato pendentes.

## 19. E15 — ADR de integração (proposto)

ADR-011.md complementa ADR-002 conforme instrução de preservar histórico e criar nova decisão posterior. Não aprovado pelo coordenador; numeração sugerida com base em ADR-001–010. Recomendação: pacote evidence-core próprio, integração seletiva de mecanismos, coleta autorizada e verificação antes de auditoria, revisão humana, ERS do LISA e sem mudar stack. Alternativas comparadas; gate/rollback e consequências documentados. Nenhum código incorporado.

## 20. Estado oficial do PT00-R01 (após E13–E15)

| Subetapa | Situação |
|---|---|
| .1 Clonar e fixar SHA | Concluída |
| .2 Instalar isoladamente | Concluída |
| .3 Auditar código | Inventário e inspeção estática direcionada concluídos |
| .4 Verificação e prompts | Análise documental concluída; casos negativos novos pendentes |
| .5 Testes originais | Executados; E09 aprovação integral, E02/E06 timeouts preservados |
| .6 Ensaios públicos/sintéticos LISA | Planejados, não executados |
| .7 Avaliar reutilização | Matriz e licença upstream registradas; comparação e revisão de dependências pendentes |
| .8 Prototipar adaptador | Bloqueado: usuário solicitou não implementar |
| .9 Revisar arquitetura | ADR-011 proposto, pendente aprovação/revisão |
| .10 Documentar | Registro cumulativo atualizado; relatório conclusivo final condicionado ao gate |

A documentação original estima 28h; tempo real de trabalho não mensurado neste registro. Não confundir avanço documental com execução experimental. Gate ainda não fechado: verificar dependências/advisories, corpus e comparações controladas, aprovação do coordenador e autorização explícita para protótipo; nenhuma implementação solicitada. RepoDigests e exit codes estáticos explicitamente registrados permanecem pendentes. Entregáveis preparados para inclusão posterior no GitHub, não publicados. Preservar E01–E12 e a revisão documental original.

| ID | Data | Evidência |
|---|---|---|
| E13 | 24/12/2026 | Auditoria estática aprofundada / inventário 132 blobs |
| E14 | 24/12/2026 | Matriz de reutilização/adaptação de 26 grupos, proposta |
| E15 | 24/12/2026 | ADR-011 proposto, complementa ADR-002 |

