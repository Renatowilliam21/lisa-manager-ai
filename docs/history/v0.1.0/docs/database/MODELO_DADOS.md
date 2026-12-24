# Modelo lógico preliminar

PK/FK indicam chaves; tipos finais e migrations no pacote correspondente. IDs internos UUID ou bigint a decidir no PT00; datas UTC, apresentação no fuso local.

| Tabela | Campos principais |
| --- | --- |
| users | id PK, name, email UNIQUE, password_hash, active |
| roles | id PK, name UNIQUE |
| permissions | id PK, name UNIQUE |
| user_roles | user_id FK, role_id FK, UNIQUE par |
| role_permissions | role_id FK, permission_id FK, UNIQUE par |
| projects | id PK, name, description, objectives, type, status, starts_at, ends_at |
| project_members | id PK, project_id FK, user_id FK, role, starts_at, ends_at |
| project_milestones | id PK, project_id FK, title, due_at |
| tasks | id PK, project_id FK, parent_id FK nullable, title, description, criteria, priority, status, starts_at, due_at |
| task_assignees | task_id FK, user_id FK, UNIQUE par |
| task_dependencies | task_id FK, depends_on_id FK, UNIQUE par |
| task_status_history | id PK, task_id FK, actor_id FK nullable, old_status, new_status, old_due_at, new_due_at, created_at |
| deliverables | id PK, task_id FK, title, criteria, weight, status, due_at |
| deliverable_reviews | id PK, deliverable_id FK, reviewer_id FK, decision, notes, created_at |
| github_installations | id PK, external_id UNIQUE, status |
| repositories | id PK, installation_id FK, external_id UNIQUE, full_name, last_sync_at |
| project_repositories | project_id FK, repository_id FK, UNIQUE par |
| github_accounts | id PK, user_id FK, external_id UNIQUE, login |
| repository_events | id PK, repository_id FK, delivery_id UNIQUE nullable, external_key, type, occurred_at, payload JSONB |
| evidences | id PK, repository_event_id FK nullable, uploader_id FK nullable, type, source_url, sha256, object_key, observed_at |
| task_evidences | task_id FK, evidence_id FK, relation_status, UNIQUE par |
| deliverable_evidences | deliverable_id FK, evidence_id FK, UNIQUE par |
| evidence_analyses | id PK, evidence_id FK, agent_run_id FK, result JSONB |
| followup_schedules | id PK, project_id FK, timezone, schedule JSONB, enabled |
| checkins | id PK, user_id FK, project_id FK, period_start, status, summary JSONB, UNIQUE user/project/period |
| checkin_responses | id PK, checkin_id FK, message_id FK, created_at |
| conversations | id PK, user_id FK, channel, status |
| messages | id PK, conversation_id FK, external_key UNIQUE nullable, direction, body, status, created_at |
| channel_accounts | id PK, user_id FK, channel, external_id, UNIQUE channel/external_id |
| blockers | id PK, project_id FK, reporter_id FK nullable, resolver_id FK nullable, category, urgency, status, description, created_at, resolved_at |
| blocker_tasks | blocker_id FK, task_id FK, UNIQUE par |
| blocker_history | id PK, blocker_id FK, actor_id FK nullable, action, notes, created_at |
| reports | id PK, scope, scope_id nullable, period_start, period_end, version, status, content JSONB |
| report_items | id PK, report_id FK, source_type, source_id, content |
| agent_runs | id PK, agent, model, prompt_version_id FK, status, input_tokens, output_tokens, cost, latency_ms, created_at |
| agent_tool_calls | id PK, agent_run_id FK, tool, status, redacted_args JSONB |
| prompt_versions | id PK, name, version, hash |
| llm_providers | id PK, name, model, secret_ref, enabled |
| notifications | id PK, user_id FK, idempotency_key UNIQUE, status, attempts |
| audit_logs | id PK, actor_id FK nullable, action, target_type, target_id, metadata JSONB, created_at |
| system_settings | key PK, value JSONB |

## Integridade
Validar que responsáveis pertencem ao projeto, impedir ciclos de dependência, restringir exclusões históricas, indexar FKs, status e prazos; transações para revisão e histórico. Eventos reconciliados por chave externa composta por repositório/tipo/identificador. Relatórios únicos por escopo/período/versão. Arquivos privados com acesso autorizado, hash e limites de tamanho. Retenção e anonimização conforme política institucional.

```mermaid
erDiagram
 USERS ||--o{ PROJECT_MEMBERS : participa
 PROJECTS ||--o{ PROJECT_MEMBERS : possui
 PROJECTS ||--o{ TASKS : possui
 TASKS ||--o{ DELIVERABLES : produz
 TASKS ||--o{ TASK_EVIDENCES : vincula
 EVIDENCES ||--o{ TASK_EVIDENCES : comprova
 PROJECTS ||--o{ CHECKINS : acompanha
 USERS ||--o{ CHECKINS : responde
 PROJECTS ||--o{ BLOCKERS : registra
```
