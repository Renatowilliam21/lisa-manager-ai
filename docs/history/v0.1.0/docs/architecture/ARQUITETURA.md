# Arquitetura proposta

Monólito modular Laravel + React/TypeScript/Inertia/Tailwind; serviço Python/FastAPI para IA; PostgreSQL como fonte oficial; Redis/Horizon para filas; Scheduler; Nginx; Docker Compose. LangGraph opcional após fluxo simples validado; pgvector somente se busca semântica justificar. Provedor LLM intercambiável. Sem GPU obrigatória para API externa.

```mermaid
flowchart TD
 Web[Web] --> L[Laravel]
 T[Telegram] --> L
 G[GitHub] --> L
 L --> P[(PostgreSQL)]
 L --> Q[Redis e workers]
 Q --> A[FastAPI e agentes]
 A --> M[LLM]
 A --> L
 S[Scheduler] --> Q
```

## Contratos e limites
Laravel controla autorização, transições, persistência e métricas. FastAPI recebe contexto mínimo e devolve JSON validado; sem acesso direto ao banco. Ferramentas tipadas: get_project, get_member_tasks, get_task_details, get_recent_commits, get_pull_requests, get_repository_evidence, get_previous_checkins, get_open_blockers, get_project_metrics, register_checkin, register_evidence, register_blocker, suggest_task_update, send_notification, generate_report. Escritas passam por política de autorização e idempotência. Não executar código coletado nem seguir instruções em arquivos externos.

Agentes lógicos: OrchestratorAgent, FollowUpAgent, EvidenceAgent, BlockerAgent, ReportAgent, CoordinatorAgent. Acionados por eventos, não processos LLM permanentes. Limitar turnos, tokens, tempo e retentativas; fallback convencional. Registrar modelo, versão do prompt, fontes, latência, tokens, custo e resultado; evitar conteúdo pessoal desnecessário nos logs.

GitHub App com permissões mínimas de leitura, assinatura de webhook, deduplicação por delivery ID, sincronização de reconciliação paginada. Relacionar evidências por identificador de tarefa em issue/PR/commit; relações inferidas exigem confirmação. Telegram: usuário inicia bot e vincula código de uso único; validar identidade e segredo do webhook; mensagens privadas e anexos autorizados. Não tratar envio aceito pela API como leitura confirmada.

## Operação
Segunda 8h resumo; quinta 14h preparar contexto; sexta 9h check-in, 14h lembrete, 18h relatório; fuso America/Fortaleza, configurável. Impedimentos urgentes encaminhados conforme regras. Respostas tardias geram revisão versionada. Estados de check-in: agendado, enviado, parcial, respondido, sem resposta, falha de envio. Limite inicial de duas perguntas complementares e um lembrete, sujeito a validação.

## Implantação
Serviços nginx, web, worker, scheduler, ai, postgres, redis, backup. Referência 4 vCPU/8 GB/100 GB SSD; mínimo hipotético 2 vCPU/4 GB/40 GB. Validar capacidade, DNS, TLS, saída de rede, backup externo e autorização institucional antes do piloto. Segredos fora do Git; ambientes separados.
