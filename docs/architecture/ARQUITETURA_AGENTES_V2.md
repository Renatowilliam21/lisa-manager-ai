# Agentes e orquestração
OrchestratorAgent roteia eventos; FollowUpAgent conversa; EvidenceAgent sintetiza fatos; BlockerAgent tria impedimentos; ReportAgent interpreta métricas já calculadas; CoordinatorAgent consulta; EvidenceAuditorAgent julga sustentação semântica. DeterministicVerifier não é IA. Todos serviços lógicos NestJS/TypeScript. Nenhum chat livre acessa filesystem, shell, banco ou envio irrestrito.

## Sequência
```mermaid
sequenceDiagram
 participant S as Scheduler
 participant W as Worker
 participant D as Domínio
 participant E as Evidence Core
 participant L as LLM
 participant T as Telegram
 S->>W: job idempotente
 W->>D: tarefas, fontes e escopo
 W->>L: contexto mínimo e schema Zod
 L-->>W: perguntas/afirmações candidatas
 W->>E: validação determinística
 E->>L: auditoria semântica das fontes válidas
 E-->>W: verdictos
 W->>D: persistir resultados autorizados
 W->>T: pergunta ou resumo permitido
 T-->>D: resposta declarada
 D->>W: reavaliar lacunas
```
Agenda: segunda 8h resumo; quinta 14h preparação; sexta 9h check-in; 14h lembrete; 18h relatório; horários configuráveis. Um resumo por integrante pode agregar seus projetos sem perder check-ins por projeto. Até duas perguntas complementares e um lembrete inicialmente; falha de envio distinta de ausência de resposta. Resposta tardia cria revisão. Impedimento urgente encaminhado por regra, sem esperar relatório. Pause em férias.

Ferramentas autorizadas: get_project, get_member_tasks, get_task_details, get_recent_commits, get_pull_requests, get_repository_evidence, get_previous_checkins, get_open_blockers, get_project_metrics, register_checkin, register_evidence, register_blocker, suggest_task_update, send_notification, generate_report. Ferramentas recebem identidade e escopo do servidor, não do modelo; escrita validada, auditada e idempotente. Aprovação, mudança de prazos, redistribuição, exclusão e decisões sobre bolsa: exclusivamente humanas. Limitar tokens, custo, turnos e tempo; retry finito; fallback convencional. Registrar prompt/modelo/configuração, fontes, latência, tokens, custos, versão de schema e falhas.
