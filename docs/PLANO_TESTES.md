# Plano de testes

Nenhum teste executado. Usar fixtures sintéticas, banco isolado, mocks de APIs e testes reais autorizados em sandbox. Jest/Supertest (NestJS), Vitest (React e Evidence Core), Playwright (E2E).

| ID | Cenário | Resultado esperado |
| --- | --- | --- |
| CT001 | Login válido | Acesso autorizado |
| CT002 | Acesso a projeto não autorizado | Negar acesso |
| CT003 | Integrante em dois projetos | Mostrar apenas projetos permitidos |
| CT004 | Criação de atividade e notificação | Persistir e enfileirar |
| CT005 | Prazo vencido | Marcar atraso independente |
| CT006 | Webhook duplicado | Processar uma vez |
| CT007 | GitHub indisponível | Retentar e registrar |
| CT008 | Commit relacionado | Vincular ou sugerir com fonte |
| CT009 | Ausência de commits | Não inferir inatividade |
| CT010 | Telegram indisponível | Preservar mensagem para retentativa |
| CT011 | Sem resposta | Marcar feedback pendente |
| CT012 | Resposta ambígua | Perguntar com limite |
| CT013 | Impedimento técnico | Classificar e encaminhar |
| CT014 | Impedimento administrativo | Encaminhar autorizado |
| CT015 | Entrega sem evidência suficiente | Solicitar revisão |
| CT016 | LLM indisponível | Manter funções convencionais |
| CT017 | JSON inválido | Rejeitar ou retentar com limite |
| CT018 | Relatório semanal | Conferir métricas com banco |
| CT019 | Consulta sem dados | Explicitar limitação |
| CT020 | Instruções indevidas em arquivo | Tratar como dado |
| CT021 | Reinício do servidor | Recuperar fila |
| CT022 | Agendamento duplicado | Não duplicar relatório |
| CT023 | Credencial revogada | Registrar falha |
| CT024 | Alteração autônoma de prazo | Bloquear ou solicitar aprovação |
| CT025 | Restauração de backup | Medir RPO e RTO |

## Cobertura por requisito
Cada CT-RFxxx deve verificar o comportamento correspondente, cenário positivo, negativa de autorização quando aplicável e falha de integração quando aplicável.

| Teste | Comportamento a verificar |
| --- | --- |
| CT-RF001 | Autenticar usuários. |
| CT-RF002 | Recuperar senha. |
| CT-RF003 | Atualizar perfil. |
| CT-RF004 | Atribuir papéis e permissões. |
| CT-RF005 | Ativar e desativar usuários. |
| CT-RF006 | Restringir acesso por papel e projeto. |
| CT-RF007 | Cadastrar projetos. |
| CT-RF008 | Editar e arquivar projetos. |
| CT-RF009 | Registrar objetivos descrição datas e situação. |
| CT-RF010 | Classificar projetos por natureza. |
| CT-RF011 | Cadastrar bolsistas voluntários e pesquisadores. |
| CT-RF012 | Vincular integrantes a múltiplos projetos. |
| CT-RF013 | Definir papel no projeto. |
| CT-RF014 | Registrar período de participação. |
| CT-RF015 | Consultar histórico de participação. |
| CT-RF016 | Configurar periodicidade de acompanhamento. |
| CT-RF017 | Cadastrar atividades por projeto. |
| CT-RF018 | Atribuir um ou mais integrantes. |
| CT-RF019 | Definir início e término. |
| CT-RF020 | Definir prioridades. |
| CT-RF021 | Cadastrar critérios de aceitação. |
| CT-RF022 | Cadastrar entregáveis. |
| CT-RF023 | Criar subtarefas. |
| CT-RF024 | Estabelecer dependências. |
| CT-RF025 | Atualizar situação. |
| CT-RF026 | Anexar documentos imagens e links. |
| CT-RF027 | Registrar comentários. |
| CT-RF028 | Solicitar validação. |
| CT-RF029 | Aprovar ou solicitar correções. |
| CT-RF030 | Manter histórico de alterações. |
| CT-RF031 | Vincular múltiplos repositórios. |
| CT-RF032 | Integrar repositórios públicos e privados autorizados. |
| CT-RF033 | Associar contas GitHub. |
| CT-RF034 | Coletar commits. |
| CT-RF035 | Coletar branches. |
| CT-RF036 | Coletar issues. |
| CT-RF037 | Coletar pull requests. |
| CT-RF038 | Coletar resultados de Actions. |
| CT-RF039 | Coletar releases. |
| CT-RF040 | Receber webhooks. |
| CT-RF041 | Sincronizar periodicamente e manualmente. |
| CT-RF042 | Registrar falhas de sincronização. |
| CT-RF043 | Associar evidências a atividades e entregáveis. |
| CT-RF044 | Identificar arquivos modificados. |
| CT-RF045 | Analisar alterações relevantes. |
| CT-RF046 | Identificar relações com atividades. |
| CT-RF047 | Identificar testes e documentação. |
| CT-RF048 | Cadastrar evidências externas ao GitHub. |
| CT-RF049 | Comparar feedback e evidências. |
| CT-RF050 | Identificar divergências. |
| CT-RF051 | Apresentar fontes. |
| CT-RF052 | Distinguir observado declarado e inferido. |
| CT-RF053 | Registrar histórico de análises. |
| CT-RF054 | Executar acompanhamento agendado. |
| CT-RF055 | Consultar atividades atribuídas. |
| CT-RF056 | Consultar histórico de interações. |
| CT-RF057 | Formular perguntas contextualizadas. |
| CT-RF058 | Solicitar atividades realizadas. |
| CT-RF059 | Solicitar planejamento. |
| CT-RF060 | Solicitar dificuldades. |
| CT-RF061 | Solicitar evidências. |
| CT-RF062 | Formular perguntas complementares. |
| CT-RF063 | Identificar respostas incompletas. |
| CT-RF064 | Registrar resumo. |
| CT-RF065 | Identificar ausência de resposta. |
| CT-RF066 | Enviar lembretes configuráveis. |
| CT-RF067 | Sugerir orientação técnica. |
| CT-RF068 | Encaminhar situações para humanos. |
| CT-RF069 | Disponibilizar bot do laboratório. |
| CT-RF070 | Vincular conta com segurança. |
| CT-RF071 | Enviar mensagens individuais. |
| CT-RF072 | Receber respostas. |
| CT-RF073 | Manter contexto. |
| CT-RF074 | Receber imagens e documentos. |
| CT-RF075 | Consultar atividades pendentes. |
| CT-RF076 | Registrar impedimentos. |
| CT-RF077 | Notificar coordenador. |
| CT-RF078 | Registrar mensagens e falhas. |
| CT-RF079 | Registrar impedimentos manualmente. |
| CT-RF080 | Identificar possíveis impedimentos em conversas. |
| CT-RF081 | Classificar categoria. |
| CT-RF082 | Identificar possíveis responsáveis. |
| CT-RF083 | Classificar urgência. |
| CT-RF084 | Vincular atividades afetadas. |
| CT-RF085 | Notificar responsável. |
| CT-RF086 | Acompanhar pendências. |
| CT-RF087 | Registrar soluções. |
| CT-RF088 | Confirmar resolução. |
| CT-RF089 | Registrar tempos de identificação e resolução. |
| CT-RF090 | Gerar relatório semanal individual. |
| CT-RF091 | Gerar relatório por projeto. |
| CT-RF092 | Gerar relatório consolidado. |
| CT-RF093 | Comparar planejado e realizado. |
| CT-RF094 | Apresentar pendências e atrasos. |
| CT-RF095 | Apresentar impedimentos e responsáveis. |
| CT-RF096 | Apresentar evidências. |
| CT-RF097 | Identificar decisões pendentes. |
| CT-RF098 | Gerar sob demanda. |
| CT-RF099 | Enviar pelo Telegram e disponibilizar na web. |
| CT-RF100 | Exportar PDF e Markdown. |
| CT-RF101 | Disponibilizar conversa em linguagem natural. |
| CT-RF102 | Consultar situação geral. |
| CT-RF103 | Consultar projeto. |
| CT-RF104 | Consultar atividades de integrante. |
| CT-RF105 | Consultar impedimentos e atrasos. |
| CT-RF106 | Comparar períodos. |
| CT-RF107 | Solicitar relatórios personalizados. |
| CT-RF108 | Apresentar referências. |
| CT-RF109 | Manter histórico. |
| CT-RF110 | Sugerir ações para aprovação humana. |
| CT-RF111 | Apresentar projetos ativos. |
| CT-RF112 | Apresentar bolsistas e voluntários. |
| CT-RF113 | Apresentar atividades por situação. |
| CT-RF114 | Apresentar progresso. |
| CT-RF115 | Apresentar atrasos. |
| CT-RF116 | Apresentar impedimentos. |
| CT-RF117 | Apresentar feedback pendente. |
| CT-RF118 | Apresentar evidências recentes. |
| CT-RF119 | Apresentar decisões pendentes. |
| CT-RF120 | Filtrar por projeto integrante e período. |

Metas IA: JSON válido ≥99%; precisão impedimentos ≥90%; recall ≥85%; encaminhamento ≥90%; afirmações relevantes com fontes ≥95%; zero ações não autorizadas e inconsistências numéricas nos casos testados. Registrar denominadores e intervalos de incerteza. Testar também limites de tokens, anexos, vazamento entre projetos, horários e respostas tardias. Evidência de teste: versão, ambiente, entrada, esperado, observado, status e referência ao log.


## Novos testes por requisito
| Teste | Resultado esperado |
| --- | --- |
| CT-RF121 | Uma atividade exibe origem, relações diretas e inferidas, com acesso autorizado. |
| CT-RF122 | Consulta por SHA, caminho e intervalo aponta histórico ou limitação. |
| CT-RF123 | PR, comentários e revisão são coletados com IDs e paginação. |
| CT-RF124 | Relações diretas são registradas; sugestões ficam não confirmadas. |
| CT-RF125 | Afirmação factual tem referências autorizadas ou estado inconclusivo. |
| CT-RF126 | ID inexistente ou fora do projeto é rejeitado. |
| CT-RF127 | Trecho ausente ou alterado é rejeitado; revisão imutável registrada. |
| CT-RF128 | Fonte pertinente é diferenciada de fonte real porém irrelevante. |
| CT-RF129 | Referência fabricada dispara bloqueio de publicação factual. |
| CT-RF130 | Conclusão não sustentada é marcada para revisão ou reformulada. |
| CT-RF131 | Ausência de fonte suficiente não vira fato nem avaliação negativa. |
| CT-RF132 | Exibe componentes e versão do cálculo; dados ausentes ficam explícitos. |
| CT-RF133 | Pergunta, fontes, parâmetros e conclusão são recuperáveis. |
| CT-RF134 | Item abre investigação associada à mesma afirmação e fontes. |
| CT-RF135 | Artefato abre investigação histórica autorizada. |
| CT-RF136 | Lacuna gera pergunta específica ou indicação de insuficiência. |
| CT-RF137 | Falha, truncamento e ausência no escopo consultado são estados distintos. |
| CT-RF138 | Auditoria registra verdictos, versões, fontes e falhas. |
| CT-RF139 | Revisor pode corrigir com justificativa e preservar versão anterior. |
| CT-RF140 | Experimento referencia revisão, protocolo, execução e artefatos de resultado. |

## Cenários adicionais
| ID | Cenário | Resultado esperado |
| --- | --- | --- |
| CT026 | Citação inexistente ou de outro projeto | Rejeitar sem vazar existência |
| CT027 | SHA antigo e arquivo alterado | Verificar snapshot original |
| CT028 | Auditor indisponível | Não auditado, sem aprovação |
| CT029 | Reingestão do mesmo artefato | ID e versão consistentes |
| CT030 | Reexecução controlada | Fontes e configuração recuperáveis; divergência registrada |
| CT031 | Auditoria separada | Tokens/custos por etapa |
| CT032 | Histórico incompleto | Cobertura e causa registradas |
| CT033 | Referência real mas irrelevante/contradição | Revisão ou abstenção |
| CT034 | Alteração dos pesos | Versão anterior recuperável |
| CT035 | Componente externo | SHA, licença, avisos e testes registrados |
| CT036 | JWT expirado ou revogado | Negar e renovar conforme política |
| CT037 | Validação DTO e payload extra | Rejeitar entrada inválida |
| CT038 | Brevo indisponível | Retentativa limitada e estado de falha |
| CT039 | Sentry com segredo ou PII | Sanitização antes de envio |
| CT040 | Scheduler duplicado | Uma chave lógica de processamento; recuperar após reinício |
| CT041 | Anexo malicioso ou URL não autorizada | Rejeitar; não executar e não fazer fetch arbitrário |
| CT042 | CORS/CSRF conforme credencial | Bloquear origem e requisição indevida |
| CT043 | Orçamento de IA excedido | Fallback e aviso ao coordenador |

## Gate de release
Sem falhas críticas de autorização, integridade, backup e idempotência. Reportar todos os testes, inclusive falhos e não executados. Metas de IA são hipóteses; falha exige revisão do risco e não deve ser ocultada. CI: unitários + integração MySQL/Redis isolados, build, lint, checagem de tipos; E2E em ambiente de teste. Não usar contas reais em CI.
