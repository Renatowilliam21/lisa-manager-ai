# Arquitetura vigente — Full Stack Edition
Decisão aprovada pelo coordenador: somente Node.js/TypeScript para aplicações e IA. JavaScript gerado, HTML e CSS; aceitação acadêmica formal de TS pendente. Monólito modular, processos API, worker e scheduler no mesmo código/imagem, SPA independente. MySQL auto-hospedado é fonte oficial. Redis é fila/cache, não sistema de registro. Nenhum serviço Python/PHP ou PostgreSQL na arquitetura vigente.

```mermaid
flowchart LR
 U[Coordenador e integrantes] --> W[React Vite SPA]
 W --> N[Nginx HTTPS]
 N --> A[NestJS API]
 G[GitHub App webhooks] --> A
 T[Telegram bot] --> A
 A --> DB[(MySQL Prisma)]
 A --> Q[(Redis BullMQ)]
 S[NestJS Scheduler] --> Q
 Q --> B[NestJS Worker]
 B --> DB
 B --> E[Evidence Core TypeScript]
 E --> L[AI SDK: provedor autorizado]
 B --> T
 B --> G
 B --> M[Brevo]
 A --> O[Sentry e logs sanitizados]
 B --> O
```

## Stack e fronteiras
| Camada | Escolha | Papel |
| --- | --- | --- |
| Runtime | Node.js + TypeScript | Único runtime de aplicação |
| API | NestJS REST, Swagger/OpenAPI | Regras, DTOs, guards, autorização |
| Identidade | Passport.js + JWT, Argon2 | Tokens curtos, renovação/revogação, hash |
| DTOs | class-validator, class-transformer | Whitelist, validação explícita |
| SPA | React + Vite, React Router, TanStack Query | Interface, rotas, estado de servidor |
| UI | Tailwind, shadcn/ui, Lucide, Recharts | Componentes acessíveis e indicadores |
| Dados | Prisma + MySQL | Migrações, transações e consultas |
| Tarefas | @nestjs/schedule, @nestjs/bullmq, Redis | Agenda e execução assíncrona |
| IA | Vercel AI SDK, Zod | Adaptadores, tool calling, saídas validadas |
| Integração | Octokit REST/GraphQL, grammY, Brevo | GitHub, Telegram e e-mail |
| Observabilidade | Pino, Sentry | Logs estruturados, erros sem dados sensíveis |
| Testes | Jest, Supertest, Vitest, Playwright | Unidade, integração e E2E |
| Entrega | npm workspaces, Docker Compose, Nginx, GitHub Actions | Monorepo, deployment e CI |
Versões exatas, compatibilidade e lockfile serão decididos no PT00. LangGraph.js, pgvector, banco vetorial e microsserviços não são necessários no MVP. Adotar bibliotecas opcionais conforme demanda.

## Módulos e contratos
Auth, Users, Projects, Members, Tasks, Deliverables, Github, Evidence, EvidenceEngine, Ai, Agents, FollowUp, Blockers, Telegram, Notifications, Reports, Dashboard, Scheduler, Queue, Audit, Health. Módulos de domínio são donos das regras e repositórios Prisma; um agente nunca acessa SQL arbitrário. Contratos em packages/ai-contracts e shared-types; core de evidências sem dependência de NestJS, Prisma ou frontend (injeção de adaptadores). Guards e filtros de projeto em toda consulta; autorizações também no worker, reavaliadas no processamento.

## Fluxos
API persiste evento e outbox em transação; dispatcher enfileira por chave idempotente; worker atualiza estado e verifica se efeito já aplicado; retry com backoff, limite e alerta; reconciliação de jobs perdidos. Scheduler único (ou lock persistente) em America/Fortaleza. Filas github-sync, evidence-analysis, evidence-audit, member-followup, blocker-analysis, report-generation, telegram-messages, email-notifications e maintenance. Sem garantia de exatamente uma entrega externa: duplicidades/estado incerto tratados por idempotência e reconciliação.

GitHub App leitura mínima, token temporário, evento assinado sobre corpo bruto, deduplicação delivery ID, paginação e checkpoint; associação tarefa por ID, inferidas aguardam confirmação. Telegram usuário inicia bot; código único temporário, vinculação autenticada, validar secret e sender; mensagem privada, sem conteúdo de projeto alheio. Brevo para recuperação de senha, alertas e relatórios (não monitoramento de estação); sem assumir gratuidade permanente; registrar aceite, falha e descadastro quando aplicável. SPA: API na mesma origem via Nginx preferencialmente; JWT curto em memória, refresh rotativo em cookie HttpOnly Secure SameSite; proteção CSRF nas rotas cookie, CORS restrito. JWT não significa API aberta: autorização por recurso em toda rota.

## Infraestrutura
lisa-web, lisa-api, lisa-worker, lisa-scheduler, lisa-mysql, lisa-redis, lisa-nginx, lisa-backup. API/worker/scheduler usam mesma imagem com entrypoints distintos. Rede interna sem portas de banco/Redis externas; volumes, backups criptografados fora do host e teste de restauração. 4 vCPU/8 GB/100 GB SSD recomendação hipotética; mínimo 2 vCPU/4 GB/40 GB a validar, sem GPU para IA externa. TLS, DNS e acesso externo dependem de autorização institucional.
