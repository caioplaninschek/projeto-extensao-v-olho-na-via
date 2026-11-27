# Projeto de Extensão VI — Engenharia de Software (enunciado)

> Documento de origem: `PROJETO_DE_EXTENSAO_VI_-_ENGENHARIA_DE_SOFTWARE (2).pdf` — documento Word exportado em PDF, 4 páginas A4, Universidade Veiga de Almeida (UVA), "Curso CMP — Projeto de Extensão PE VI". Não é uma apresentação; a organização abaixo segue as páginas do PDF.

## Página 1 — Identificação, Descrição da atividade e Passos 1 a 4 (página 1 do PDF)

### Conteúdo em palavras

**Cabeçalho (repetido em todas as páginas):** "Curso CMP" / "Projeto de Extensão PE VI". **Rodapé:** "Universidade Veiga de Almeida - UVA" / "Página 1 de 4".

**Identificação do projeto (transcrição):**

- **Projeto de Extensão:** "PROJETO DE EXTENSÃO VI - ENGENHARIA DE SOFTWARE"
- **Disciplina Associada:** "ENGENHARIA DE SOFTWARE"
- **Curso:** "Engenharia de Software"
- Em destaque vermelho: "**ODS da ONU relacionada ao projeto (escolha do grupo):** https://brasil.un.org/pt-br/sdgs"

Ou seja, a ODS (Objetivo de Desenvolvimento Sustentável da ONU) não é fixada pelo enunciado: cada grupo escolhe a sua, usando o site indicado.

**DESCRIÇÃO DA ATIVIDADE (transcrição):**

> "O grupo deverá conduzir o processo completo de Engenharia de Requisitos para um sistema voltado a uma organização pública, ONG ou iniciativa social de sua escolha — exemplos: sistema de ouvidoria, plataforma de transparência, app de denúncia cidadã, sistema de gestão para entidade assistencial. O trabalho inclui elicitação, especificação, priorização e modelagem de requisitos. O grupo escolhe a ODS da ONU relacionada ao sistema."

Explicação: o trabalho é inteiramente de **Engenharia de Requisitos** (não pede implementação de software). O "cliente" deve ser uma organização pública, ONG ou iniciativa social escolhida pelo grupo; os quatro exemplos dados são apenas sugestões. As quatro atividades citadas — **elicitação, especificação, priorização e modelagem** — correspondem, respectivamente, aos Passos 2, 3–4, 5 e 6–7 descritos a seguir.

**PASSO A PASSO PARA EXECUÇÃO**

**PASSO 1 — ESCOLHER O SISTEMA E A ODS** (transcrição):

> "Reúnam e decidam qual sistema com impacto social vão especificar. Descrevam em 1 parágrafo: nome da organização, problema que enfrenta e como o sistema ajudará. Acessem https://brasil.un.org/pt-br/sdgs, escolham a ODS mais relacionada e escrevam uma justificativa de até 5 linhas."

O que entregar neste passo:

| Item | Exigência explícita |
|---|---|
| Descrição do sistema | **1 parágrafo** com: nome da organização; problema que enfrenta; como o sistema ajudará |
| ODS | a "mais relacionada", escolhida em https://brasil.un.org/pt-br/sdgs |
| Justificativa da ODS | **até 5 linhas** |

**PASSO 2 — REALIZAR A ELICITAÇÃO (ENTREVISTA FICTÍCIA)** (transcrição):

> "Simulem uma entrevista com um representante da organização (um integrante do grupo faz o papel de entrevistador, outro faz o papel de representante da organização). Realizem ao menos 8 perguntas e registrem as respostas. Esse roteiro de entrevista deve ser incluído no documento. As respostas servirão de base para os requisitos."

Explicação: a elicitação é feita por **entrevista simulada** (role-play entre dois integrantes). Exigências: **no mínimo 8 perguntas**, com as **respostas registradas**; o roteiro (perguntas + respostas) entra no documento final. As respostas são a base de onde devem sair os requisitos dos Passos 3 e 4 — por isso convém que cada requisito possa ser associado a algo dito na entrevista.

**PASSO 3 — ESPECIFICAR OS REQUISITOS FUNCIONAIS** (transcrição):

> "Com base na entrevista, listem ao menos 8 requisitos funcionais no formato obrigatório: RF01: O sistema deve [verbo no infinitivo] [objeto] [para quem/quando/como]. Exemplo: RF01: O sistema deve permitir que o cidadão registre uma reclamação de forma anônima. Cada requisito deve ser claro, verificável e único."

Estrutura do formato obrigatório:

| Parte | Conteúdo | No exemplo do enunciado |
|---|---|---|
| Identificador | `RF01`, `RF02`, … | RF01 |
| Início fixo | "O sistema deve" | O sistema deve |
| [verbo no infinitivo] | ação | permitir que … registre |
| [objeto] | sobre o que a ação incide | uma reclamação |
| [para quem/quando/como] | ator, momento ou modo | o cidadão / de forma anônima |

Exigências: **ao menos 8 RFs**; derivados da entrevista; cada um **claro, verificável e único**. (Interpretação didática: "verificável" = é possível testar se o sistema cumpre; "único" = sem duplicar outro requisito.)

**PASSO 4 — ESPECIFICAR OS REQUISITOS NÃO FUNCIONAIS** (início; continua na página 2) (transcrição):

> "Listem ao menos 4 requisitos não funcionais no formato obrigatório: RNF01: O sistema deve [propriedade de qualidade] [condição mensurável]. Exemplo: RNF01: O sistema deve responder a qualquer consulta em menos de 3 segundos. Cubra ao …"

### Elemento visual

**Visual decorativo:** logotipo "UVA" no cabeçalho (repetido em todas as páginas); sem relação didática explícita identificável no slide.

### Fonte indicada no material

Link https://brasil.un.org/pt-br/sdgs (página das ODS da ONU no Brasil), indicado como local para escolher a ODS. Identificado no PDF, não conferido diretamente.

## Página 2 — Passos 4 (fim) a 9 e Requisitos mínimos (página 2 do PDF)

### Conteúdo em palavras

**PASSO 4 (continuação):** "… menos 2 categorias diferentes (ex.: desempenho, segurança, usabilidade, disponibilidade)."

Resumo do Passo 4 completo:

| Item | Exigência explícita |
|---|---|
| Quantidade | **ao menos 4 RNFs** |
| Formato obrigatório | `RNF01: O sistema deve [propriedade de qualidade] [condição mensurável].` |
| Exemplo | "RNF01: O sistema deve responder a qualquer consulta em menos de 3 segundos." |
| Cobertura | **ao menos 2 categorias diferentes** (exemplos citados: desempenho, segurança, usabilidade, disponibilidade) |

Explicação: o ponto central é a **condição mensurável** — no exemplo, "em menos de 3 segundos" é um limite numérico que permite verificar o requisito. Um RNF sem medida (ex.: "ser rápido") não segue o formato pedido.

**PASSO 5 — PRIORIZAR OS REQUISITOS COM MoSCoW** (transcrição):

> "Classifiquem cada requisito funcional em uma das 4 categorias MoSCoW: Must have (deve ter — essencial para o sistema funcionar), Should have (deveria ter — importante, mas não crítico), Could have (poderia ter — desejável se houver tempo/orçamento), Won't have (não terá nesta versão — descartado para o MVP). Apresentem em uma tabela."

| Categoria MoSCoW | Tradução dada | Significado dado no enunciado |
|---|---|---|
| Must have | deve ter | essencial para o sistema funcionar |
| Should have | deveria ter | importante, mas não crítico |
| Could have | poderia ter | desejável se houver tempo/orçamento |
| Won't have | não terá nesta versão | descartado para o MVP |

Exigência: **cada** RF recebe exatamente uma categoria; o resultado é apresentado **em tabela**. (O enunciado manda priorizar os requisitos *funcionais*; não pede MoSCoW para os RNFs.)

**PASSO 6 — CRIAR O DIAGRAMA DE CASOS DE USO** (transcrição):

> "Usem Draw.io (app.diagrams.net — gratuito) para criar o Diagrama de Casos de Uso. Identifiquem ao menos 2 atores e ao menos 5 casos de uso correspondentes aos RFs 'Must have'. Exportem em PNG."

| Item | Exigência explícita |
|---|---|
| Ferramenta | Draw.io (app.diagrams.net — gratuito) |
| Atores | **ao menos 2** |
| Casos de uso | **ao menos 5**, correspondentes aos RFs "Must have" |
| Formato de exportação | **PNG** |

Interpretação didática: como os casos de uso devem corresponder aos RFs "Must have", na prática o grupo precisa ter RFs classificados como Must have em número suficiente para sustentar os 5 casos de uso (ver "Dúvidas e limites").

**PASSO 7 — MONTAR A MATRIZ DE RASTREABILIDADE** (transcrição):

> "Criem uma tabela simples relacionando: cada Requisito Funcional → Caso de Uso correspondente. Isso garante que todos os RFs 'Must have' estejam cobertos por ao menos um caso de uso."

Explicação: é uma tabela de duas colunas (RF → Caso de Uso). Cada RF aparece com o caso de uso que o realiza; a finalidade declarada é mostrar que **todos os RFs Must have** estão cobertos por **ao menos um** caso de uso. Forma possível (ilustrativa, não exigida literalmente):

| Requisito Funcional | Caso de Uso correspondente |
|---|---|
| RF01 | (nome do caso de uso) |
| RF02 | (nome do caso de uso) |
| … | … |

**PASSO 8 — MONTAR O DOCUMENTO FINAL** (transcrição):

> "Reúnam tudo em um documento de até 3 páginas contendo: nome do grupo e integrantes; descrição da organização e problema; roteiro de entrevista e respostas; lista de RFs e RNFs; tabela MoSCoW; Diagrama de Casos de Uso; matriz de rastreabilidade; ODS com justificativa. Salvem em PDF."

Exigências: **até 3 páginas**, salvo em **PDF**, com os 8 conteúdos listados (a lista detalhada e indexada de a) a h) está na página 3, em "Relatórios obrigatórios").

**PASSO 9 — POSTAR NO CANVAS** (transcrição):

> "TODOS os integrantes devem postar individualmente no CANVAS o documento PDF. Verifiquem se completaram os 5 desafios da disciplina."

Explicação: mesmo sendo trabalho em grupo, **cada integrante posta individualmente** o PDF no Canvas. O enunciado também lembra os "5 desafios da disciplina", que não são descritos neste documento.

**Requisitos mínimos** (início; continua na página 3) (transcrição):

- "Roteiro de entrevista fictícia com ao menos 8 perguntas e respostas."
- "Ao menos 8 requisitos funcionais no formato RF0X especificado."
- "Ao menos 4 requisitos não funcionais no formato RNF0X especificado."
- "Tabela de priorização MoSCoW para todos os requisitos funcionais."
- "Diagrama de Casos de Uso com ao menos 2 atores e 5 casos de uso."

### Elemento visual

**Visual decorativo:** logotipo "UVA" no cabeçalho; sem relação didática explícita identificável no slide.

### Fonte indicada no material

A página cita a ferramenta Draw.io (app.diagrams.net) como recurso de trabalho, não como referência bibliográfica. Nenhuma fonte bibliográfica indicada.

## Página 3 — Requisitos mínimos (fim), Relatórios obrigatórios e Critérios avaliativos (página 3 do PDF)

### Conteúdo em palavras

**Requisitos mínimos (continuação)** (transcrição):

- "Matriz de rastreabilidade RF → Caso de Uso."
- "Documento PDF de até 3 páginas com ODS escolhida e justificativa."

Lista completa dos requisitos mínimos (páginas 2–3), em ordem:

| # | Requisito mínimo | Passo relacionado |
|---|---|---|
| 1 | Roteiro de entrevista fictícia com ao menos 8 perguntas e respostas | Passo 2 |
| 2 | Ao menos 8 requisitos funcionais no formato RF0X especificado | Passo 3 |
| 3 | Ao menos 4 requisitos não funcionais no formato RNF0X especificado | Passo 4 |
| 4 | Tabela de priorização MoSCoW para todos os requisitos funcionais | Passo 5 |
| 5 | Diagrama de Casos de Uso com ao menos 2 atores e 5 casos de uso | Passo 6 |
| 6 | Matriz de rastreabilidade RF → Caso de Uso | Passo 7 |
| 7 | Documento PDF de até 3 páginas com ODS escolhida e justificativa | Passos 1 e 8 |

**Relatórios obrigatórios** (transcrição): "Relatório em PDF (máximo 3 páginas) contendo:"

- a) Nome do grupo e RA de cada integrante;
- b) Descrição da organização e problema abordado;
- c) Roteiro de entrevista fictícia (perguntas e respostas);
- d) Lista de requisitos funcionais (RF) e não funcionais (RNF);
- e) Tabela de priorização MoSCoW;
- f) Diagrama de Casos de Uso;
- g) Matriz de rastreabilidade RF → Caso de Uso;
- h) ODS escolhida (número e nome), link https://brasil.un.org/pt-br/sdgs e justificativa em até 5 linhas.

Explicação: esta é a estrutura que o relatório deve seguir, com os **índices a) a h)**. Dois detalhes que não aparecem no Passo 8 e são acrescentados aqui: em a), o **RA** de cada integrante; em h), a ODS com **número e nome** e a inclusão do **link** do site da ONU. Considerando o critério de penalidade abaixo ("falta de uso dos mesmos índices do enunciado"), é prudente usar exatamente esses índices e itens no relatório.

**CRITÉRIOS AVALIATIVOS** (transcrição, na ordem):

- "Atividade Avaliativa – Projeto de Extensão"
- "Data de publicação das atividades: **26-10-2026**" (em vermelho)
- "Data de entrega da atividade: **01-12-2026**" (linha inteira em vermelho)
- "As atividades serão avaliadas pela criatividade, completude e pelo detalhamento das informações contidas nas respostas."
- "Não serão aceitos os trabalhos enviados fora do prazo."
- "Não serão aceitos os trabalhos enviados por e-mail."
- "A falta de uso correto de pontuações e vírgulas, quando se aplicarem, implica na perda de 10% do valor da questão. A falta de uso dos mesmos índices do enunciado e a falta da mesma quantidade de itens na resposta, implicam na perda de pelo menos 10% da questão."
- "A atividade pode ser realizada em GRUPO, máximo de **5 a 8 pessoas**." (trecho "5 a 8 pessoas" em vermelho)
- "O código (caso exista) deve estar todo comentado e deverá ser postado no CANVAS no local indicado pelo professor de extensão, junto com todos os desafios."

Síntese dos prazos, critérios e penalidades:

| Aspecto | O que o enunciado diz |
|---|---|
| Publicação | 26-10-2026 |
| Entrega | 01-12-2026 |
| Critérios de avaliação | criatividade; completude; detalhamento das informações nas respostas |
| Pesos / pontuação | **não informados** no documento |
| Atraso | não aceito |
| Envio por e-mail | não aceito |
| Pontuação e vírgulas incorretas | perda de 10% do valor da questão |
| Não usar os mesmos índices do enunciado / não ter a mesma quantidade de itens | perda de **pelo menos** 10% da questão |
| Formação | grupo, "máximo de 5 a 8 pessoas" |
| Código | se existir: todo comentado, postado no Canvas no local indicado pelo professor de extensão, junto com todos os desafios |

### Elemento visual

**Visual decorativo:** logotipo "UVA" no cabeçalho; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Link https://brasil.un.org/pt-br/sdgs, no item h). Identificado no PDF, não conferido diretamente.

## Página 4 — Critérios avaliativos (fim) (página 4 do PDF)

### Conteúdo em palavras

Última linha dos critérios avaliativos, em vermelho e caixa alta (transcrição):

> "TODOS OS ALUNOS PRECISAM FAZER E ENTREGAR OS 5 DESAFIOS NO CANVAS."

Explicação: reforça o Passo 9 — a entrega é individual no Canvas e, além deste projeto, cada aluno deve entregar os 5 desafios da disciplina (não descritos neste documento). O restante da página está em branco.

### Elemento visual

**Visual decorativo:** logotipo "UVA" no cabeçalho; sem relação didática explícita identificável no slide.

## Referências citadas no material

- Nações Unidas Brasil — página dos Objetivos de Desenvolvimento Sustentável (ODS). Link: https://brasil.un.org/pt-br/sdgs. Autor, título exato da página e data de acesso: ausentes no PDF. Identificada no PDF, não conferida diretamente.
- Draw.io — app.diagrams.net (ferramenta indicada para o diagrama, descrita como "gratuito"; não é referência bibliográfica). Identificada no PDF, não conferida diretamente.

O documento não contém lista de referências bibliográficas.

## Dúvidas e limites

- **Pesos e pontuação:** o documento não informa pesos, nota máxima nem divisão de pontos entre os passos ou itens; as penalidades citam "o valor da questão", mas o enunciado não está dividido em questões numeradas — não está claro se "questão" se refere a cada item a)–h), a cada passo ou à atividade inteira.
- **Tamanho do grupo:** "máximo de 5 a 8 pessoas" é ambíguo (não fica claro se o máximo é 5, 8, ou se 5–8 é a faixa permitida). Convém confirmar com a professora.
- **"5 desafios da disciplina":** mencionados nos Passos 9 e na página 4, mas não descritos neste PDF.
- **Casos de uso × "Must have":** o Passo 6 pede ao menos 5 casos de uso "correspondentes aos RFs 'Must have'"; o enunciado não diz quantos RFs devem ser Must have nem se um caso de uso pode cobrir mais de um RF. A matriz (Passo 7) fala em "cada Requisito Funcional", mas a garantia declarada é só para os Must have.
- **Pequenas diferenças entre o Passo 8 e os "Relatórios obrigatórios":** o Passo 8 pede "nome do grupo e integrantes"; o item a) pede "Nome do grupo e RA de cada integrante". O item h) exige número e nome da ODS e o link, o que o Passo 8 não detalha. Seguir a lista a)–h) atende a ambos.
- **Limite de páginas:** "até 3 páginas" / "máximo 3 páginas" com todos os itens (incluindo entrevista de 8+ perguntas e o diagrama) exige texto compacto; o enunciado não define fonte, margens ou se capa conta como página.
