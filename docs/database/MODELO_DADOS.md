# Modelo lógico preliminar — Prisma/MySQL

PK/FK indicam chaves; tipos finais e migrations no pacote correspondente. IDs internos UUID (String @db.Char(36)) propostos; confirmar no PT00; datas UTC, apresentação no fuso local.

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
| repository_events | id PK, repository_id FK, delivery_id UNIQUE nullable, external_key, type, occurred_at, payload JSON |
| evidences | id PK, repository_event_id FK nullable, uploader_id FK nullable, type, source_url, sha256, object_key, observed_at |
| task_evidences | task_id FK, evidence_id FK, relation_status, UNIQUE par |
| deliverable_evidences | deliverable_id FK, evidence_id FK, UNIQUE par |
| evidence_analyses | id PK, evidence_id FK, agent_run_id FK, result JSON |
| followup_schedules | id PK, project_id FK, timezone, schedule JSON, enabled |
| checkins | id PK, user_id FK, project_id FK, period_start, status, summary JSON, UNIQUE user/project/period |
| checkin_responses | id PK, checkin_id FK, message_id FK, created_at |
| conversations | id PK, user_id FK, channel, status |
| messages | id PK, conversation_id FK, external_key UNIQUE nullable, direction, body, status, created_at |
| channel_accounts | id PK, user_id FK, channel, external_id, UNIQUE channel/external_id |
| blockers | id PK, project_id FK, reporter_id FK nullable, resolver_id FK nullable, category, urgency, status, description, created_at, resolved_at |
| blocker_tasks | blocker_id FK, task_id FK, UNIQUE par |
| blocker_history | id PK, blocker_id FK, actor_id FK nullable, action, notes, created_at |
| reports | id PK, scope, scope_id nullable, period_start, period_end, version, status, content JSON |
| report_items | id PK, report_id FK, source_type, source_id, content |
| agent_runs | id PK, agent, model, prompt_version_id FK, status, input_tokens, output_tokens, cost, latency_ms, created_at |
| agent_tool_calls | id PK, agent_run_id FK, tool, status, redacted_args JSON |
| prompt_versions | id PK, name, version, hash |
| llm_providers | id PK, name, model, secret_ref, enabled |
| notifications | id PK, user_id FK, idempotency_key UNIQUE, status, attempts |
| audit_logs | id PK, actor_id FK nullable, action, target_type, target_id, metadata JSON, created_at |
| system_settings | key PK, value JSON |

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


## Extensões v0.2.0
| Tabela | Campos e restrições principais |
| --- | --- |
| artifacts | id PK, project_id FK, evidence_id FK nullable, type, source_key, revision, path, snapshot_hash, storage_key, collected_at, coverage_status; UNIQUE project/source_key/revision |
| artifact_relations | id PK, from_artifact_id FK, to_artifact_id FK, relation_type, status, provenance; UNIQUE par/tipo |
| claims | id PK, project_id FK, agent_run_id FK, text, epistemic_type, status, version, supersedes_id FK nullable |
| claim_citations | id PK, claim_id FK, artifact_id FK, locator, quote nullable, status; UNIQUE claim/artifact/locator |
| verified_quotes | id PK, citation_id FK, snapshot_hash, match_status, start_offset, end_offset |
| claim_audits | id PK, claim_id FK, agent_run_id FK nullable, semantic_verdict, deterministic_verdict, reason, reviewer_id FK nullable, created_at |
| investigations (F01) | id PK, project_id FK, user_id FK, question, target_revision, status, created_at |
| investigation_artifacts (F01) | investigation_id FK, artifact_id FK, UNIQUE par |
| reliability_scores | id PK, claim_id FK nullable, task_id FK nullable, formula_version, components JSON, score DECIMAL nullable, gate_status |
| evidence_gaps | id PK, project_id FK, task_id FK, criterion, cause, status, checkin_id FK nullable |
| outbox_events | id PK, idempotency_key UNIQUE, type, payload JSON, state, attempts, available_at |
| password_reset_tokens | id PK, user_id FK, token_hash UNIQUE, expires_at, consumed_at |
| refresh_sessions | id PK, user_id FK, token_hash UNIQUE, expires_at, revoked_at |
| experiments (F02) | id PK, project_id FK, protocol_version, revision, status |
| experiment_artifacts (F02) | experiment_id FK, artifact_id FK, role, UNIQUE par/role |
## Mapeamento Prisma e decisões
Não há schema executável nesta entrega. provider mysql; String @db.Char(36) para IDs; Json para payload; DateTime(3) em UTC; Decimal para pesos/custo, com moeda; Text para conteúdo; enums para estados estáveis; índices compostos por projeto/status/prazo. Usar IDs externos como String para preservar precisão. Respeitar limites de índices MySQL; chaves derivadas por hash quando longas. Configurar utf8mb4 e collation; testar comparações de IDs case-sensitive. NULL em UNIQUE exige atenção: scope_key não nula para relatório; chaves externas normalizadas para idempotência. Artifacts normaliza metadados da evidência existente, não duplica bytes; uma fonte compartilhada só fica visível no projeto autorizado. Anexos/snapshots em volume privado ou storage aprovado, não em repositório. Migrações versionadas, teste de reset em banco descartável, backup antes de migração de produção.
```mermaid
erDiagram
 PROJECTS ||--o{ ARTIFACTS : autoriza
 EVIDENCES ||--o{ ARTIFACTS : normaliza
 ARTIFACTS ||--o{ ARTIFACT_RELATIONS : origem
 ARTIFACTS ||--o{ ARTIFACT_RELATIONS : destino
 PROJECTS ||--o{ CLAIMS : contextualiza
 CLAIMS ||--o{ CLAIM_CITATIONS : cita
 ARTIFACTS ||--o{ CLAIM_CITATIONS : sustenta
 CLAIM_CITATIONS ||--o{ VERIFIED_QUOTES : verifica
 CLAIMS ||--o{ CLAIM_AUDITS : audita
 TASKS ||--o{ EVIDENCE_GAPS : lacuna
 CLAIMS ||--o{ RELIABILITY_SCORES : mede
```
