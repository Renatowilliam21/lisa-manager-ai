# Casos de uso

## UC01 — Autenticar

- Ator: Usuário.
- Pré-condição: Credencial válida.
- Fluxo principal: Validar identidade e abrir sessão.
- Alternativa: Negar acesso inválido.
- Pós-condição: resultado registrado ou falha explícita, sem alteração indevida.

## UC02 — Cadastrar projeto

- Ator: Coordenador.
- Pré-condição: Sessão autorizada.
- Fluxo principal: Informar objetivos e datas; salvar.
- Alternativa: Validar campos.
- Pós-condição: resultado registrado ou falha explícita, sem alteração indevida.

## UC03 — Cadastrar integrante

- Ator: Coordenador.
- Pré-condição: Sessão autorizada.
- Fluxo principal: Criar perfil e convite.
- Alternativa: Impedir duplicidade.
- Pós-condição: resultado registrado ou falha explícita, sem alteração indevida.

## UC04 — Vincular integrante

- Ator: Coordenador.
- Pré-condição: Projeto e usuário existentes.
- Fluxo principal: Definir papel e vigência.
- Alternativa: Rejeitar vínculo inválido.
- Pós-condição: resultado registrado ou falha explícita, sem alteração indevida.

## UC05 — Criar atividade

- Ator: Coordenador.
- Pré-condição: Projeto ativo.
- Fluxo principal: Definir responsáveis prazo critérios; salvar; notificar.
- Alternativa: Enfileirar notificação em falha.
- Pós-condição: resultado registrado ou falha explícita, sem alteração indevida.

## UC06 — Definir entregáveis

- Ator: Coordenador.
- Pré-condição: Atividade existente.
- Fluxo principal: Definir artefatos e critérios.
- Alternativa: Solicitar campos faltantes.
- Pós-condição: resultado registrado ou falha explícita, sem alteração indevida.

## UC07 — Vincular GitHub

- Ator: Coordenador.
- Pré-condição: Instalação autorizada.
- Fluxo principal: Selecionar repositório e validar acesso.
- Alternativa: Registrar autorização ausente.
- Pós-condição: resultado registrado ou falha explícita, sem alteração indevida.

## UC08 — Sincronizar GitHub

- Ator: Sistema.
- Pré-condição: Repositório autorizado.
- Fluxo principal: Receber evento; deduplicar; coletar; persistir.
- Alternativa: Retentar respeitando limites.
- Pós-condição: resultado registrado ou falha explícita, sem alteração indevida.

## UC09 — Analisar evidências

- Ator: IA.
- Pré-condição: Evidências disponíveis.
- Fluxo principal: Relacionar alterações a critérios; citar fontes.
- Alternativa: Marcar informação insuficiente.
- Pós-condição: resultado registrado ou falha explícita, sem alteração indevida.

## UC10 — Iniciar acompanhamento

- Ator: Agendador.
- Pré-condição: Integrante ativo.
- Fluxo principal: Carregar contexto; perguntar; registrar respostas e resumo.
- Alternativa: Lembrar e marcar pendente.
- Pós-condição: resultado registrado ou falha explícita, sem alteração indevida.

## UC11 — Responder acompanhamento

- Ator: Integrante.
- Pré-condição: Conversa vinculada.
- Fluxo principal: Enviar relato e evidências.
- Alternativa: Aceitar resposta parcial.
- Pós-condição: resultado registrado ou falha explícita, sem alteração indevida.

## UC12 — Solicitar esclarecimentos

- Ator: IA.
- Pré-condição: Resposta ambígua.
- Fluxo principal: Perguntar sobre lacuna específica.
- Alternativa: Encerrar após limite configurado.
- Pós-condição: resultado registrado ou falha explícita, sem alteração indevida.

## UC13 — Registrar impedimento

- Ator: Integrante/IA.
- Pré-condição: Atividade identificada.
- Fluxo principal: Descrever problema e impacto.
- Alternativa: Solicitar confirmação.
- Pós-condição: resultado registrado ou falha explícita, sem alteração indevida.

## UC14 — Encaminhar impedimento

- Ator: IA.
- Pré-condição: Impedimento identificado.
- Fluxo principal: Classificar; sugerir responsável; validar regra; notificar.
- Alternativa: Encaminhar dúvida ao coordenador.
- Pós-condição: resultado registrado ou falha explícita, sem alteração indevida.

## UC15 — Resolver impedimento

- Ator: Responsável.
- Pré-condição: Impedimento aberto.
- Fluxo principal: Registrar solução e confirmar.
- Alternativa: Reabrir se persistir.
- Pós-condição: resultado registrado ou falha explícita, sem alteração indevida.

## UC16 — Submeter entregável

- Ator: Integrante.
- Pré-condição: Atividade atribuída.
- Fluxo principal: Anexar evidência e solicitar revisão.
- Alternativa: Manter pendente se incompleto.
- Pós-condição: resultado registrado ou falha explícita, sem alteração indevida.

## UC17 — Validar entregável

- Ator: Coordenador.
- Pré-condição: Entrega submetida.
- Fluxo principal: Revisar critérios; aprovar ou devolver.
- Alternativa: Registrar correções.
- Pós-condição: resultado registrado ou falha explícita, sem alteração indevida.

## UC18 — Gerar relatório semanal

- Ator: Sistema/IA.
- Pré-condição: Período definido.
- Fluxo principal: Calcular métricas; sintetizar; validar; armazenar; enviar.
- Alternativa: Gerar relatório convencional sem LLM.
- Pós-condição: resultado registrado ou falha explícita, sem alteração indevida.

## UC19 — Consultar via chat

- Ator: Coordenador.
- Pré-condição: Sessão autorizada.
- Fluxo principal: Identificar intenção; consultar ferramentas; responder com fontes.
- Alternativa: Explicitar ausência de dados.
- Pós-condição: resultado registrado ou falha explícita, sem alteração indevida.

## UC20 — Visualizar dashboard

- Ator: Coordenador.
- Pré-condição: Sessão autorizada.
- Fluxo principal: Calcular indicadores e filtrar.
- Alternativa: Exibir estado vazio.
- Pós-condição: resultado registrado ou falha explícita, sem alteração indevida.

## UC21 — Configurar acompanhamento

- Ator: Coordenador.
- Pré-condição: Projeto existente.
- Fluxo principal: Definir agenda limites e pausa.
- Alternativa: Rejeitar configuração inválida.
- Pós-condição: resultado registrado ou falha explícita, sem alteração indevida.

## UC22 — Vincular Telegram

- Ator: Integrante.
- Pré-condição: Sessão web.
- Fluxo principal: Gerar código único temporário; confirmar no bot.
- Alternativa: Expirar código.
- Pós-condição: resultado registrado ou falha explícita, sem alteração indevida.

## UC23 — Registrar evidência manual

- Ator: Integrante.
- Pré-condição: Atividade autorizada.
- Fluxo principal: Anexar arquivo ou link e metadados.
- Alternativa: Rejeitar arquivo inválido.
- Pós-condição: resultado registrado ou falha explícita, sem alteração indevida.

## UC24 — Consultar histórico

- Ator: Coordenador.
- Pré-condição: Projeto autorizado.
- Fluxo principal: Filtrar eventos e versões.
- Alternativa: Informar ausência de registros.
- Pós-condição: resultado registrado ou falha explícita, sem alteração indevida.

## UC25 — Consultar atividades no Telegram

- Ator: Integrante.
- Pré-condição: Conta vinculada.
- Fluxo principal: Consultar atividades próprias e retornar resumo.
- Alternativa: Solicitar vinculação.
- Pós-condição: resultado registrado ou falha explícita, sem alteração indevida.

## UC26 — Coletar e relacionar fontes (RF121,123–124,137)
Ator: sistema. Pré: autorização GitHub e escopo. Receber evento; deduplicar; coletar snapshot; associar por chave identificada; registrar nível de relação/cobertura. Alternativa: API falha, truncamento ou permissão revogada; registrar lacuna sem concluir ausência de trabalho. Pós: fontes versionadas.

## UC27 — Verificar e auditar afirmação (RF125–131,138)
Ator: sistema. Pré: afirmação candidata e conjunto de fontes autorizadas. Validar esquema, IDs, propriedade, trechos, números; submeter apenas fontes válidas a auditor semântico; classificar; persistir resultado. Alternativa: contradição, fonte irrelevante, timeout, orçamento excedido; marcar inconclusivo/não auditado e encaminhar crítica. Pós: apenas afirmações sustentadas aparecem como fatos.

## UC28 — Revisar conclusão (RF139)
Ator: coordenador/líder delegado. Pré: permissão de revisão. Abrir afirmação, fonte e auditoria; corrigir ou confirmar com justificativa; publicar versão revisada. Alternativa: fonte indisponível, solicitar novo material. Pós: histórico e autor preservados; não equivale a aprovação de entregável.

## UC29 — Esclarecer lacuna (RF132,136)
Ator: agente e integrante. Pré: atividade ativa e canal vinculado. Detectar critério sem evidência; formular pergunta específica; receber resposta; registrar como declaração; reavaliar. Alternativa: ausência de resposta ou limite atingido; manter lacuna. Pós: indicador de evidências recalculado quando aplicável.

## UC30 — Investigar histórico técnico/científico (RF122,133–135,140; futuro)
Ator: coordenador. Pré: fonte autorizada. Selecionar atividade, linha em revisão ou item do relatório; recuperar cadeia de commits/PRs/issues/experimentos; verificar citações; preservar consulta e conclusão. Alternativa: histórico incompleto; explicar cobertura. Pós: investigação versionada, sem alteração de código.
