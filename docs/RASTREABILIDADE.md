# Rastreabilidade

| Domínio | RF | PT |
| --- | --- | --- |
| Identidade | RF001–RF006 | PT01 |
| Projetos | RF007–RF016 | PT02 |
| Atividades | RF017–RF030 | PT03 |
| GitHub | RF031–RF042 | PT04 |
| Evidências | RF043–RF053 | PT05 |
| Acompanhamento | RF054–RF068 | PT07 |
| Telegram | RF069–RF078 | PT06 |
| Impedimentos | RF079–RF089 | PT08 |
| Relatórios | RF090–RF100 | PT09 |
| Chat | RF101–RF110 | PT10 |
| Dashboard | RF111–RF120 | PT10 |

Backlog mapeia cada RF ao teste CT-RF correspondente. RNF e regras serão associados a casos concretos durante detalhamento de cada PT. Não representa cobertura executada.


## Novos requisitos
| RF | PT | Escopo | Teste | UC |
| --- | --- | --- | --- | --- |
| RF121 | PT05 | MVP | CT-RF121 | UC26 |
| RF122 | F01 | Futuro | CT-RF122 | UC30 |
| RF123 | PT04 | MVP | CT-RF123 | UC26 |
| RF124 | PT05 | MVP | CT-RF124 | UC26 |
| RF125 | PT05 | MVP | CT-RF125 | UC27 |
| RF126 | PT05 | MVP | CT-RF126 | UC27 |
| RF127 | PT05 | MVP | CT-RF127 | UC27 |
| RF128 | PT05 | MVP | CT-RF128 | UC27 |
| RF129 | PT05 | MVP | CT-RF129 | UC27 |
| RF130 | PT05 | MVP | CT-RF130 | UC27 |
| RF131 | PT05 | MVP | CT-RF131 | UC27 |
| RF132 | PT05 | MVP | CT-RF132 | UC29 |
| RF133 | F01 | Futuro | CT-RF133 | UC30 |
| RF134 | F01 | Futuro | CT-RF134 | UC30 |
| RF135 | F01 | Futuro | CT-RF135 | UC30 |
| RF136 | PT07 | MVP | CT-RF136 | UC29 |
| RF137 | PT05 | MVP | CT-RF137 | UC26 |
| RF138 | PT05 | MVP | CT-RF138 | UC27 |
| RF139 | PT05 | MVP | CT-RF139 | UC28 |
| RF140 | F02 | Futuro | CT-RF140 | UC30 |

RF001–120: BL e CT-RF de mesmo número. RNF001–040: procedimentos próprios no catálogo RNF; RNF041–050: CT026–035 respectivamente. RN001–033: transições, autorização, evidências, relatório e notificações; revisar regras aplicáveis em cada PR. A rastreabilidade é documental, não cobertura executada.


## Matriz de cobertura por casos de uso originais
| RF | UC | PT |
| --- | --- | --- |
| RF001–006 | UC01, UC03 | PT01 |
| RF007–016 | UC02–04, UC21, UC24 | PT02 |
| RF017–030 | UC05–06, UC16–17 | PT03 |
| RF031–042 | UC07–08 | PT04 |
| RF043–053 | UC09, UC23 | PT05 |
| RF054–068 | UC10–12, UC21 | PT07 |
| RF069–078 | UC11, UC22, UC25 | PT06 |
| RF079–089 | UC13–15 | PT08 |
| RF090–100 | UC18 | PT09 |
| RF101–110 | UC19 | PT10 |
| RF111–120 | UC20 | PT10 |

## Verificação transversal
| RNF | PT de implementação / validação primária |
| --- | --- |
| RNF001–003 | PT07, PT10, PT11 |
| RNF004–008 | PT00, PT11, PT12 |
| RNF009–016 | PT00, PT01, PT04, PT06, PT11 |
| RNF017–022 | PT00, PT04, PT06, PT11 |
| RNF023–028 | PT00, PT11 |
| RNF029–034 | PT05, PT07, PT09, PT10, PT11 |
| RNF035–039 | PT00, PT05, PT07, PT11 |
| RNF040 | PT06, PT07 |
| RNF041–049 | PT05, PT11 |
| RNF050 | PT00-R01, PT00, PT13 |

Toda mudança deve indicar RF/RNF/RN, UC, BL, PT e CT aplicáveis no PR. Passagem exige teste com link de evidência. A tabela define cobertura esperada de domínio, não execução.
