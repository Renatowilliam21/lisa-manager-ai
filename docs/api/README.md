# Contratos REST propostos (não implementados)
Prefixo /api/v1; OpenAPI gerado no PT00, DTOs e schema finais no PT de cada domínio. Respostas HTTP 200/201/202, 400 validação, 401 identidade, 403/404 acesso, 409 conflito, 429 limite, 503 indisponibilidade; erro com code/message/requestId sem dado sensível. Paginação cursor/limit e filtro autorizado; operações demoradas retornam jobId e status; idempotência nos comandos reexecutáveis.
| Método e rota | Ator | Finalidade |
| --- | --- | --- |
| POST /auth/login; /auth/refresh; /auth/logout | Usuário | Sessão JWT |
| POST /auth/password-reset | Usuário | Brevo e token temporário |
| GET/POST /projects | Coordenador; integrante leitura autorizada | Projetos |
| GET/POST /projects/:id/members | Coordenador | Vínculos |
| GET/POST /projects/:id/tasks | Coordenador; integrante leitura | Atividades |
| PATCH /tasks/:id | Autorizado | Transição validada |
| POST /tasks/:id/deliverables | Coordenador | Critérios |
| POST /deliverables/:id/reviews | Coordenador | Aprovação |
| POST /projects/:id/repositories | Coordenador | Vincular GitHub |
| POST /webhooks/github | GitHub assinado | Eventos |
| POST /webhooks/telegram | Bot secret validado | Mensagens |
| POST /telegram/link | Usuário | Código de vinculação |
| GET/POST /tasks/:id/evidences | Integrante autorizado | Evidências |
| GET /claims/:id/audits | Autorizado | Auditoria |
| POST /claims/:id/review | Coordenador | Revisão humana |
| GET/POST /checkins | Escopo próprio; sistema | Acompanhamentos |
| GET/POST /blockers | Autorizado | Impedimentos |
| GET/POST /reports | Coordenador; escopo permitido | Relatório/job |
| GET /dashboard | Coordenador | Indicadores |
| POST /coordinator/chat | Coordenador | Consulta fundamentada |
| GET /jobs/:id | Solicitante autorizado | Status |
| GET /health/live; /health/ready | Operação | Sem segredos |
