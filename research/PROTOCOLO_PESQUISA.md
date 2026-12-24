# Protocolo científico preliminar

Pergunta: agentes orientados por evidências reduzem esforço de coordenação e melhoram acompanhamento? Questões secundárias: qualidade de feedback, confiabilidade de relatórios, identificação de impedimentos, custo/latência e experiência.

## Desenho
A: manual; B: questionário fixo; C: agente contextual; D: agentes com evidências. Com 16 integrantes, considerar medidas repetidas e ordem contrabalançada; controlar projeto, complexidade, período e aprendizagem. Comparação C/D combina mudanças de evidência e arquitetura; incluir ablação com agente único + evidências para isolar efeito multiagente. Não afirmar causalidade sem desenho adequado.

## Métricas
Tempo de coordenação em minutos/semana; taxa de resposta; completude por rubrica; tempo de identificação e resolução; precisão, recall, F1; afirmações sustentadas por fonte; custo e tokens; latência p50/p95; SUS; falhas. Construir referência humana independente, dupla revisão quando possível e adjudicação. Reportar denominadores, dados ausentes, efeitos e incerteza; evitar tratar medidas repetidas como independentes.

## Ética e dados
Consultar instância ética competente antes de coleta para pesquisa; participação voluntária sem efeito sobre bolsa ou avaliação. Separar operação institucional de pesquisa; definir base legal, informação aos participantes, acesso, retenção, anonimização e política de envio a provedores externos. Não publicar conversas, código privado ou identificadores. Dados sintéticos para desenvolvimento.

## Registro
Versionar protocolo, dataset autorizado, prompts, modelos, parâmetros, hashes, ambiente, resultados brutos permitidos e scripts. Distinguir planejado de observado. Não há resultados experimentais nesta versão.

## Atualização v0.2.0
Separar dois estudos: (1) eficiência do acompanhamento no laboratório (A manual, B questionário, C contextual, D agentes + evidências; ablação agente único + evidências); (2) verificação de afirmações em corpus controlado. Understory como baseline apenas para tarefas comparáveis de código. Não é baseline direto de gestão de pessoas. Métricas e critérios pré-registrados; conjunto de desenvolvimento separado de teste; duas revisões humanas quando possível, adjudicação, concordância e análise de erros. Nenhum resultado observado.
