# LISA Evidence Engine
Núcleo TypeScript independente, inspirado no Understory; implementação própria ou adaptação seletiva condicionada à auditoria PT00-R01. NestJS fornece adaptadores e autorização. MVP: proveniência básica, citações, verificação literal/determinística, auditoria semântica, lacunas e revisão; investigação de linhas e proveniência experimental completa futuras.

## Contrato conceitual
- Artifact: id estável, projectId, kind (commit, PR, issue, review, CI, documento, mensagem, log), sourceKey, revision, locator, snapshotHash, collectedAt, coverageStatus, storageRef.
- Claim: id, projectId, text, kind (observado, declarado, inferido, desconhecido), citationIds, authorRunId, version.
- Citation: artifactId, revision, locator, quote opcional, offset/intervalo.
- AuditResult: claimId, deterministicVerdict, semanticVerdict, reason, sources, reviewer, model/promptVersion, timestamp.
- EvidenceGap: criterion, taskId, status, reason (ausente no recorte, falha, truncamento, sem permissão, insuficiente, contraditório).

## Pipeline de verificação
1. Coletar fontes autorizadas, preservar SHA/hash e revisão. Normalizar sem alterar o conteúdo original. Registrar paginação, truncamento, janela temporal, falhas e permissões.
2. Relacionar fontes por identificadores explícitos ou relações propostas; não assumir autoria por nome/email não confirmado.
3. Gerar afirmações atômicas e citações em JSON validado por Zod; separar declaração e observação.
4. DeterministicVerifier checa existência, autorização, versão, trecho literal com regra de normalização versionada e valores numéricos contra consultas oficiais; rejeitar fonte fabricada e vazamento entre projetos.
5. EvidenceAuditorAgent recebe só afirmação e fontes relevantes, julga sustentação (sustentada, parcial, contraditória, insuficiente). Um segundo processamento não garante independência estatística; testar modelos iguais e distintos.
6. Publicar fatos sustentados, sinalizar inferências e declarações, abster-se quando insuficiente, registrar decisão e encaminhar revisão crítica. Não transformar falta de GitHub em falta de trabalho.
7. Perguntar especificamente sobre lacunas ao integrante, respeitar limites, armazenar relato como declaração e repetir verificação.

## ERS — indicador experimental
ERS = 0,30V + 0,30S + 0,20C + 0,10T + 0,10K (componentes 0–100). V: proporção de referências válidas; S: proporção de afirmações com sustentação semântica; C: critérios de evidência cobertos / necessários; T: proporção de fontes com revisão e proveniência registradas; K: proporção de verificações de consistência aprovadas. Definir denominadores por tarefa/relatório, registrar amostra, fórmula e versão. Se denominador obrigatório zero ou auditor indisponível, exibir N/A e componentes conhecidos, não imputar 0 nem 100. Referência inválida, contradição crítica ou acesso proibido é gate impeditivo, independentemente do escore. Faixas propostas >=85 forte, 65–84,99 parcial, <65 insuficiente; precisam calibração. Não é probabilidade nem ranking de pessoas.

## Exemplo sintético
Claim: “firmware foi validado experimentalmente”. Fonte: diff que altera reconexão e log de compilação. Resultado: implementação observada, compilação observada, validação inconclusiva; solicitar protocolo, logs seriais e métricas. Um commit não comprova teste físico ou aceitação.
