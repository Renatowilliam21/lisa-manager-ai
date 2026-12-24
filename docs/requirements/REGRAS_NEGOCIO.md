# Regras de negócio

| ID | Regra |
| --- | --- |
| RN001 | Integrante pode participar de múltiplos projetos |
| RN002 | Projeto pode ter múltiplos repositórios |
| RN003 | Atividade pertence a um projeto |
| RN004 | Atividade pode ter múltiplos responsáveis |
| RN005 | Atividade exige descrição e critérios de conclusão |
| RN006 | Conclusão declarada não implica aprovação |
| RN007 | Ausência de commits não significa ausência de trabalho |
| RN008 | Aceitar evidências não relacionadas a código |
| RN009 | Preservar histórico de prazos |
| RN010 | IA não altera prazos oficiais |
| RN011 | Impedimento tem responsável ou indicação de indefinição |
| RN012 | Verificar impedimentos antes de interpretar atrasos |
| RN013 | Separar falta de feedback de falta de progresso |
| RN014 | Relatório informa período |
| RN015 | Relatório explicita dados insuficientes |
| RN016 | Respeitar horários e limites |
| RN017 | IA não exclui evidências |
| RN018 | Canceladas não contam como atrasadas |
| RN019 | Coordenador pode suspender acompanhamento |
| RN020 | IA não decide sobre bolsas |
| RN021 | Repositórios privados exigem autorização |
| RN022 | Preservar referências originais |
| RN023 | Evidência pode vincular múltiplas atividades |
| RN024 | Auditar execuções relevantes |
| RN025 | Desativação preserva histórico conforme retenção |

Estados: planejada → atribuída → em andamento → em validação → concluída. Impedida e em correção permitem retorno à execução; cancelamento autorizado antes da conclusão. Atraso é indicador independente. Aprovação exclusivamente humana.

## Complementos normativos da v0.2.0
- RN026: referência inválida ou fora do escopo nunca sustenta uma conclusão.
- RN027: ausência, truncamento, falha de coleta e fonte contraditória são estados diferentes.
- RN028: auditoria indisponível não é aprovação; revisão humana preserva histórico.
- RN029: confiabilidade de evidência não é nota de desempenho pessoal.
- RN030: alteração de fonte exige novo snapshot, sem sobrescrever evidência anterior.
- RN031: dados externos não autorizam ferramentas, comandos ou mensagens.
- RN032: e-mail e Telegram são canais optativos configurados; não duplicar avisos sem motivo.
- RN033: entregável exige aprovação humana independentemente da auditoria.
