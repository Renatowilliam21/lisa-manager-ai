# Plano de implementação — v0.2.0

| PT | Entrega | Horas | Gate de aceitação |
| --- | --- | --- | --- |
| PT00-R01 | Investigação Understory | 28 | Nenhum código externo incorporado sem auditoria; relatório e decisão de reutilização. |
| PT00 | Fundação NestJS e React | 16 | Ambiente, health checks, CI e jobs demonstráveis. |
| PT01 | Identidade e usuários | 16 | JWT, guards, recuperação Brevo e isolamento. |
| PT02 | Projetos | 12 | 12 projetos e 16 integrantes cadastráveis. |
| PT03 | Atividades e entregáveis | 20 | Ciclo de atividade e aprovação humana. |
| PT04 | GitHub | 20 | Webhooks, PRs/revisões, sincronização idempotente. |
| PT05 | Evidence Engine | 32 | Citações, verificação, auditoria, ERS básico e revisão. |
| PT06 | Telegram e Brevo | 20 | Vinculação, notificações e falhas registradas. |
| PT07 | Agentes | 28 | Check-in contextual, lacunas e fallback. |
| PT08 | Impedimentos | 12 | Triagem, responsável e resolução. |
| PT09 | Relatórios | 16 | Indicadores determinísticos, versão e exportação. |
| PT10 | Chat e dashboard | 24 | Consultas com fontes e Recharts. |
| PT11 | Testes e monitoramento | 24 | Cenários críticos, Sentry, carga, backup. |
| PT12 | Piloto | 12 | Ciclo semanal autorizado e monitorado. |
| PT13 | TCC e avaliação | 24 | Matriz de evidências, resultados reais e limitações. |

Total 304 h; reserva de 20% = 365 h; a 20 h/semana, 19 semanas. Estimativa, sem data de defesa informada. 10/15/30 h por semana: 37/25/13 semanas com reserva. PT13 começa junto da documentação; validação final após PT12. F01 (arqueologia/investigações) e F02 (proveniência científica completa) são futuros, fora da estimativa. Dependências: PT00-R01 → PT00 (auditoria pode ocorrer em paralelo à preparação documental; nenhuma reutilização antes do gate); PT01 → PT02 → PT03; PT04 após PT02; PT05 após PT03/04; PT06 após PT01; PT07 após PT05/06; PT08 → PT09 → PT10 → PT11 → PT12; PT13 contínuo. Piloto sintético → 2–3 → 4–6 → 8 → 16 participantes autorizados.
