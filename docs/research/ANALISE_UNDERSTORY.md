# Understory — análise documental e matriz de reutilização
Fontes indicadas e consultadas em turnos anteriores: [GitHub](https://github.com/maricastroc/understory), [site](https://understory.marianacastro.dev/), documentação do núcleo e avaliação no repositório. Esta versão consolida as propostas anteriores, não realiza nova auditoria nem executa Understory. SHA e licença da revisão efetivamente reutilizada ainda não verificados nesta entrega. A documentação anterior relata licença MIT, núcleo TypeScript, AI SDK/Zod e avaliação; confirmar arquivos reais antes de transcrever ou adaptar.

| Candidato (caminho relatado anteriormente) | Aproveitamento | Verificação pendente |
| --- | --- | --- |
| packages/core / collect/ | coleta e contexto | imports, API GitHub, autorização e paginação |
| verify.ts | validade de citações | contrato, comparação e casos negativos |
| quote.ts | verificação textual | normalização, limites, snapshot |
| entail.ts | suporte semântico | prompts, modelo, casos contrários |
| synthesize.ts | síntese de evidências | saída estruturada e limites |
| collect/code-context.ts | contexto de código | SHA, histórico, tamanho |
| collect/github/context.ts | revisão, issue, PR | campos/permissões, GraphQL |
| eval/ | regressão e baseline | licença dos dados, métricas, casos e execução |
| scripts/dig.ts | investigação CLI | compatibilidade e segurança |
| apps/extension/ | estudo futuro | fora do MVP |

A: instância separada para estudo isolado; B: núcleo TypeScript adaptado; C: implementação própria com os conceitos. Recomendação: A apenas para avaliação; B/C após teste e verificação de licença. Não reutilizar interface Next.js, autenticação ou esquema PostgreSQL. Não enviar dados privados do LISA a site público. Registrar no THIRD_PARTY_NOTICES cada componente efetivamente usado, SHA, licença e autoria; não atribuir contribuição alheia como original. O agente do LISA combina evidências com perguntas aos integrantes e aprovação humana, finalidade distinta. Originalidade científica ainda requer revisão bibliográfica.

A conversa anterior relatou um conjunto de 36 casos e um exemplo de 19/56 julgamentos errôneos de pertinência em controles; esses números são referências documentais a confirmar no PT00-R01, não resultados do LISA. Não usar como benchmark universal. Testar fonte real porém irrelevante, truncamento, histórico ausente, afirmação contraditória, auditor indisponível e citações inventadas.
