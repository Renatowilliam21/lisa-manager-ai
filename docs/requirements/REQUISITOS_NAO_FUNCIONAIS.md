# Requisitos não funcionais — v0.2.0

Metas propostas, nenhuma medida ainda. Os enunciados originais foram preservados; a coluna de verificação foi detalhada.

| ID | Requisito | Verificação | Estado |
| --- | --- | --- | --- |
| RNF001 | Interface responsiva | Viewport 360/768/1440 px e navegação responsiva | Pendente |
| RNF002 | Português brasileiro | Inspeção de textos e mensagens pt-BR | Pendente |
| RNF003 | Check-in básico em aproximadamente 5 minutos | Cronometrar check-in básico com tarefas representativas | Pendente |
| RNF004 | Consultas convencionais p95 < 2 s | Carga representativa: p95 API < 2 s | Pendente |
| RNF005 | Dashboard até 3 s | Medir p95 dashboard até 3 s | Pendente |
| RNF006 | IA assíncrona quando necessário | Simular LLM lenta e verificar retorno com job ID | Pendente |
| RNF007 | 100 usuários e 50 projetos | Popular 100 usuários e 50 projetos sintéticos | Pendente |
| RNF008 | Disponibilidade mensal alvo 99% | Monitorar janela mensal; indisponibilidade registrada | Pendente |
| RNF009 | HTTPS externo | Verificar TLS e redirecionamento HTTPS | Pendente |
| RNF010 | Hash seguro de senhas | Inspecionar hash e teste de login | Pendente |
| RNF011 | Credenciais protegidas | Inspecionar segredos e rotação; scan do Git | Pendente |
| RNF012 | Controle de acesso por papéis | Matriz negativa por papel e projeto | Pendente |
| RNF013 | Autenticidade de webhooks | Assinatura inválida/secret incorreto rejeitados | Pendente |
| RNF014 | Conformidade LGPD aplicável | Revisão institucional de tratamento de dados | Pendente |
| RNF015 | Coleta limitada ao trabalho institucional | Inspecionar coleta mínima | Pendente |
| RNF016 | Retenção configurável | Testar expiração/retirada conforme política | Pendente |
| RNF017 | Auditoria | Conferir trilha de ações | Pendente |
| RNF018 | Retentativas controladas | Simular erro transitório/backoff | Pendente |
| RNF019 | Idempotência | Repetir webhook e job; sem duplicatas | Pendente |
| RNF020 | Preservação de dados em indisponibilidade externa | Simular perda de API externa | Pendente |
| RNF021 | Backup diário | Backup diário validado | Pendente |
| RNF022 | RPO 24 h e RTO 4 h | Restaurar e medir RPO/RTO | Pendente |
| RNF023 | Arquitetura modular | Revisar fronteiras e dependências entre módulos | Pendente |
| RNF024 | Documentação versionada | Links e versão no Git | Pendente |
| RNF025 | Docker Compose | Compose em ambiente limpo | Pendente |
| RNF026 | API REST OpenAPI | Validar contrato REST documentado | Pendente |
| RNF027 | Provedor LLM substituível | Trocar adaptador fake e executar mesma suíte | Pendente |
| RNF028 | Logs estruturados e métricas | Logs sanitizados e métricas | Pendente |
| RNF029 | Separar fatos declarações inferências e desconhecidos | Conferir categorias epistêmicas | Pendente |
| RNF030 | Aprovação humana de entregas e avaliações | Tentar aprovação automatizada; bloquear | Pendente |
| RNF031 | Referências para conclusões | Auditar suporte das afirmações | Pendente |
| RNF032 | Conteúdo externo tratado como dados não confiáveis | Prompt injection em fonte externa | Pendente |
| RNF033 | Registrar tokens e custos | Conferir contadores e preço versionado | Pendente |
| RNF034 | Limites de orçamento | Exceder orçamento; bloquear chamadas e sinalizar | Pendente |
| RNF035 | Testes unitários integração e E2E | CI Jest, Vitest, Playwright | Pendente |
| RNF036 | Versionar modelos prompts e configurações | Registrar versão/configuração/hash | Pendente |
| RNF037 | WCAG 2.2 AA como referência | Auditoria acessibilidade automatizada e manual | Pendente |
| RNF038 | Validar saídas estruturadas | Testar JSON inválido e schema | Pendente |
| RNF039 | Operação convencional sem LLM | Desabilitar IA; CRUD e relatório convencional | Pendente |
| RNF040 | Respeitar horários e limites de mensagens | Simular agenda e limite de mensagens | Pendente |
| RNF041 | Verificar existência de referências deterministicamente. | CT026 | Pendente |
| RNF042 | Preservar revisão original do código investigado. | CT027 | Pendente |
| RNF043 | Indisponibilidade do auditor nunca equivale a aprovação. | CT028 | Pendente |
| RNF044 | Evidências possuem identificadores estáveis. | CT029 | Pendente |
| RNF045 | Permitir reproduzir análise com fontes preservadas, versões e parâmetros. | CT030 | Pendente |
| RNF046 | Registrar custo de auditoria separadamente. | CT031 | Pendente |
| RNF047 | Informar limites de cobertura do histórico. | CT032 | Pendente |
| RNF048 | Encaminhar contradições críticas à revisão humana. | CT033 | Pendente |
| RNF049 | Versionar regras de confiabilidade. | CT034 | Pendente |
| RNF050 | Registrar atribuição, licença e versão de componentes externos. | CT035 | Pendente |
