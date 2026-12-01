<!-- Olho na Via - Desafio 3 - Relatório Final de Extensão: conteúdo. Fonte do texto que vai ao modelo da UVA. -->

# RESUMO

Este relatório apresenta o projeto de extensão Olho na Via, desenvolvido no componente curricular Projeto de Extensão V do curso de Ciência da Computação da Universidade Veiga de Almeida. O projeto aplica a engenharia de requisitos a um problema comum nas cidades brasileiras: o município responde pela sinalização de trânsito, mas contrata empresas por licitação para mantê-la e tem pouco controle sobre os prazos e a qualidade dos reparos. Para a Secretaria Municipal de Mobilidade Urbana de Ipê Dourado, município fictício, a equipe elaborou uma entrevista fictícia com uma representante da secretaria, especificou 12 requisitos funcionais e 5 requisitos não funcionais, priorizou os requisitos funcionais pelo método MoSCoW, modelou sete casos de uso e montou uma matriz de rastreabilidade entre requisitos e casos de uso. O produto final é a especificação de requisitos de um sistema web e móvel em que o cidadão comunica o defeito com foto e localização, o fiscal do contrato classifica a urgência, a ordem de serviço segue para a empresa responsável pela via e o reparo só é encerrado depois de comprovado com foto e aprovado pelo fiscal. A proposta se relaciona com os Objetivos de Desenvolvimento Sustentável 11 e 16, nas metas de segurança rodoviária, de instituições eficazes e de participação social. Como o sistema existe, por ora, como especificação, o impacto na comunidade é tratado como esperado. Os resultados mostram que todos os requisitos têm origem em uma resposta da entrevista, que todos os requisitos não funcionais têm condição mensurável e que os sete requisitos essenciais cobrem o ciclo completo, do aviso ao reparo aprovado. Como desdobramento, a especificação pode ser validada com uma secretaria de mobilidade real e com os cidadãos que a motivaram.

Palavras-chave: engenharia de requisitos; sinalização viária; fiscalização de contratos; ODS 11; extensão universitária.

# 1 INTRODUÇÃO

A sinalização de trânsito protege sobretudo quem anda a pé: uma faixa de pedestre apagada ou uma placa de “Pare” caída basta para expor quem atravessa a rua. A Organização Mundial da Saúde estima em 1,19 milhão o número anual de mortes no trânsito no mundo (World Health Organization, 2023b), das quais 23% são de pedestres (World Health Organization, 2023a). No Brasil, foram 37.150 óbitos no trânsito em 2024, segundo os dados do Ministério da Saúde consolidados pelo Observatório Nacional de Segurança Viária (Marques; Bastos, 2026).

Cabe aos órgãos executivos de trânsito dos municípios “implantar, manter e operar o sistema de sinalização” (Brasil, 1997, art. 24, III), e o órgão com circunscrição sobre a via responde “pela sua falta, insuficiência ou incorreta colocação” (Brasil, 1997, art. 90, § 1º). É comum, porém, que a prefeitura não execute esse serviço com equipe própria e contrate empresas por licitação, cada uma responsável por um conjunto de vias, porque o investimento em equipamentos e em equipe treinada é alto. A prefeitura passa a depender dessas empresas e, sem um registro organizado, tem dificuldade para saber se cada defeito foi corrigido no prazo do contrato e se o serviço ficou bom.

O projeto Olho na Via trata esse problema com as ferramentas da engenharia de requisitos, estudadas na disciplina de Engenharia de Software. A estratégia metodológica foi a de um estudo simulado, como permite o enunciado do projeto: a equipe criou Ipê Dourado, um município fictício de cerca de 400 mil habitantes com uma Secretaria Municipal de Mobilidade Urbana (SEMOB), e percorreu sobre esse cenário as etapas do processo de engenharia de requisitos apresentado em aula, da elicitação à documentação dos requisitos (Paulino, 2026, slide 28). O trabalho compreendeu uma entrevista fictícia com uma representante da secretaria, a especificação dos requisitos funcionais e não funcionais, a sua priorização pelo método MoSCoW, a modelagem de casos de uso e uma matriz de rastreabilidade.

O tema se justifica, antes de tudo, por quem ele protege: uma sinalização mal conservada atinge principalmente pedestres, crianças, idosos e pessoas com deficiência, que a meta 11.2 dos Objetivos de Desenvolvimento Sustentável (ODS) põe em evidência (Nações Unidas Brasil, [2026]). Além disso, a Lei nº 14.133/2021 exige que a execução do contrato seja acompanhada por fiscal, que “anotará em registro próprio todas as ocorrências relacionadas à execução do contrato” (Brasil, 2021, art. 117, § 1º). Um sistema que organiza esse registro ajuda a secretaria a cumprir uma obrigação que já tem.

O objetivo geral do projeto é especificar os requisitos de um sistema que permita à secretaria de mobilidade de um município fiscalizar a manutenção da sinalização viária feita por empresas contratadas, com a participação do cidadão. Os objetivos específicos são:

a) elicitar as necessidades da secretaria e do cidadão por meio de uma entrevista com uma representante da organização;
b) especificar requisitos funcionais claros e requisitos não funcionais com condição mensurável;
c) priorizar os requisitos funcionais pelo método MoSCoW;
d) modelar os requisitos essenciais em um diagrama de casos de uso;
e) garantir, por meio de uma matriz, que cada requisito funcional seja rastreável até um caso de uso;
f) relacionar a proposta aos ODS.

A entrega final é a especificação de requisitos do Olho na Via, reunida em um relatório com a descrição da organização e do problema, o roteiro da entrevista, a lista de requisitos, a priorização MoSCoW, o diagrama de casos de uso, a matriz de rastreabilidade e a justificativa do ODS. Não houve implementação: o produto é o documento que orientaria o desenvolvimento do sistema.

# 2 COMUNIDADE (EXTERNA)

A comunidade considerada no projeto é formada por dois grupos. O primeiro são os moradores de um município de médio porte que circulam a pé ou de carro e dependem da sinalização para se deslocar com segurança, em especial crianças a caminho da escola, idosos e pessoas com deficiência. O segundo é a secretaria municipal responsável pela sinalização, com os fiscais que acompanham os contratos de manutenção e o gestor que responde pelos resultados.

O contexto é o de Ipê Dourado, município fictício de cerca de 400 mil habitantes. Na entrevista fictícia que deu origem aos requisitos, a coordenadora de fiscalização da SEMOB descreve a situação: a manutenção da sinalização cabe a três empresas contratadas por licitação, cada uma responsável por um lote de vias (Norte, Centro e Sul); chegam cerca de 300 reclamações por mês, pela ouvidoria, por e-mail, pelas redes sociais e por ofícios de vereadores, quase sempre sem foto e com endereço vago; o encaminhamento à empresa é feito por e-mail e leva até 3 dias; e, como não consegue provar o atraso, a secretaria quase nunca aplica multa. O município, a secretaria e a entrevista são fictícios, como permite o enunciado do projeto, e não houve contato com uma comunidade real.

A escolha dessa comunidade parte da relevância do problema, já que a sinalização protege justamente os grupos mais vulneráveis no trânsito, e da familiaridade de um dos integrantes com o tema. Ele trabalha em uma empresa do setor de sinalização viária e conhece de perto a contratação desses serviços por licitação, o que permitiu construir um cenário fictício, mas verossímil. Os exemplos sugeridos no enunciado foram evitados porque tendiam a se repetir na turma, e o município foi inventado para que a proposta não se confundisse com serviços públicos reais que já existem.

# 3 DESENVOLVIMENTO

## 3.1 ETAPAS E PROCEDIMENTOS

O projeto seguiu dez etapas, registradas no cronograma entregue no Desafio 1. A primeira foi a definição do tema, em 26 de novembro de 2026: a SEMOB de Ipê Dourado e os ODS 11 e 16. Na mesma data, a equipe conferiu nas fontes oficiais o texto das metas dos ODS e o artigo da Lei nº 14.133/2021 sobre o fiscal do contrato, para não citar nada de memória.

A terceira etapa foi a entrevista fictícia, também em 26 de novembro. Caio Planinschek fez o papel de entrevistador, e Gabriel Santarello interpretou a representante da secretaria, Helena Duarte, personagem identificada como tal no relatório. O roteiro tem 10 perguntas, que cobrem como o problema chega hoje à secretaria, quem executa os reparos, como se decide a urgência, os prazos dos contratos, a comprovação do serviço, a queixa do cidadão, o uso pelo celular, a proteção dos dados pessoais e o que fica fora da primeira versão. Cada resposta traz ao menos um fato que pode virar requisito.

Ainda em 26 de novembro foram especificados os 12 requisitos funcionais e os 5 não funcionais, no formato pedido pelo enunciado. Em 27 de novembro, os requisitos funcionais foram priorizados pelo método MoSCoW, o diagrama de casos de uso foi desenhado no Draw.io, com quatro atores e sete casos de uso, e a matriz de rastreabilidade ligou cada requisito funcional a um caso de uso. Por fim, o relatório foi montado e revisado em 27 de novembro, e a postagem do relatório e dos desafios no Canvas está prevista para 1º de dezembro de 2026.

## 3.2 RELAÇÃO ENTRE O PROJETO E OS ODS

O texto a seguir foi produzido no Desafio 2.

O Olho na Via é um sistema web e móvel proposto para a Secretaria Municipal de Mobilidade Urbana (SEMOB) de Ipê Dourado, município fictício de cerca de 400 mil habitantes. A secretaria responde pela sinalização de trânsito da cidade, mas não executa os reparos: faixas, placas e tachões são mantidos por três empresas contratadas por licitação, e hoje a prefeitura não consegue saber se cada defeito foi corrigido no prazo do contrato. No sistema, o cidadão comunica o problema com foto e localização, o fiscal classifica a urgência, a ordem de serviço segue para a empresa responsável pela via e o reparo só é encerrado depois de comprovado com foto e aprovado pelo fiscal. A proposta se relaciona principalmente com o ODS 11 (Cidades e Comunidades Sustentáveis) e, de forma complementar, com o ODS 16 (Paz, Justiça e Instituições Eficazes).

A ligação com o ODS 11 está na meta 11.2, que prevê até 2030 o acesso a sistemas de transporte seguros e a melhoria da segurança rodoviária, “com especial atenção para as necessidades das pessoas em situação de vulnerabilidade, mulheres, crianças, pessoas com deficiência e idosos” (Nações Unidas Brasil, [2026], meta 11.2). Uma faixa de pedestre apagada ou uma placa de “Pare” caída põe em risco sobretudo os pedestres, entre eles crianças a caminho da escola, idosos e pessoas com deficiência. Com o Olho na Via, o aviso chega com o local exato, em vez de um endereço vago como “perto do mercado”, e a ordem de serviço vai direto para a empresa responsável pelo lote, sem os até 3 dias que o encaminhamento por e-mail consome hoje. O sistema também passa a contar os prazos do contrato (48 horas para casos urgentes, 5 dias úteis para prioridade alta e 15 dias corridos para os demais) e, como melhoria desejável, pode elevar automaticamente para urgente os avisos feitos a até 200 metros de escolas e hospitais, cabendo ao fiscal confirmar a classificação.

A relação com o ODS 16 está na gestão do contrato. A meta 16.6 pede “instituições eficazes, responsáveis e transparentes em todos os níveis” (Nações Unidas Brasil, [2026], meta 16.6), e hoje a SEMOB quase nunca aplica multa por atraso, porque não consegue provar quando o serviço foi pedido nem quando foi entregue. No Olho na Via, cada mudança de situação da ordem de serviço fica registrada com data e hora, sem possibilidade de alteração posterior; a empresa comprova o reparo com foto do local; e o gestor da secretaria acompanha, num painel, os prazos cumpridos e atrasados de cada contratada. Com esse registro, o fiscal passa a ter prova para exercer o papel que a Lei nº 14.133/2021 já lhe atribui no art. 117: acompanhar e fiscalizar a execução do contrato (Brasil, 2021).

A meta 16.7, que trata da tomada de decisão “responsiva, inclusiva, participativa e representativa” (Nações Unidas Brasil, [2026], meta 16.7), aparece na relação com o cidadão. Os avisos que ele registra passam a orientar onde a secretaria atua, e o próprio cidadão acompanha cada um pelo número de protocolo, sem precisar se identificar; se deixar um contato, é avisado quando o problema for resolvido. Hoje, sem nenhum retorno, a mesma faixa apagada chega a receber 10 reclamações.

## 3.3 DESAFIOS E MUDANÇAS DE ROTA

A etapa mais exigente foi a especificação dos requisitos não funcionais. Cada um precisava de uma condição mensurável, como pede a característica de requisito verificável vista em aula, segundo a qual deve ser “possível determinar se ele foi apropriadamente implementado” (Paulino, 2026, slide 14). Esses números tinham de sair da entrevista, e não de palpite: os 15 segundos de envio em uma conexão de 1 Mbit/s e o teste com 10 cidadãos derivam da resposta sobre o uso na rua, com internet móvel fraca. Nessa etapa ocorreu também a mudança de rota mais instrutiva: o RNF05, escrito de início como um alerta de atraso, descrevia, na verdade, uma função do sistema. Ele foi reescrito como registro de data e hora que não pode ser alterado (confiabilidade), e o destaque das ordens de serviço vencidas passou para o painel do RF09.

Outras mudanças vieram antes e depois dessa. O tema foi escolhido entre três candidatos (sinalização viária, banco de alimentos e pré-vestibular comunitário), evitando os exemplos do enunciado, que tendiam a se repetir na turma. O painel de prazos (RF09) passou a Must have porque a entrevistada o apontou como essencial. A meta 3.6 do ODS 3 foi retirada da justificativa porque o prazo dela terminou em 2020. E, no relatório de requisitos pedido pelo enunciado, o conflito entre a capa exigida pela ABNT e o limite de três páginas foi resolvido com capa mais três páginas, fonte de 11 pontos e o diagrama reduzido.

O principal desafio externo foi o tempo. O enunciado do projeto ficou disponível aos alunos em 29 de outubro, com entrega em 1º de dezembro, num semestre em que outras disciplinas concentraram entregas no mesmo intervalo; por isso, a execução do projeto se concentrou em 26 e 27 de novembro. No calendário de um dos integrantes, esse intervalo reuniu a exposição do projeto de Sistemas Embarcados em 27 de outubro, o trabalho de Compiladores em 16 de novembro, o trabalho e a apresentação de Engenharia de Software em 23 de novembro, com o material disponibilizado em 16 de novembro, a prova de Sistemas Embarcados em 24 de novembro e a de Compiladores em 30 de novembro.

## 3.4 APRENDIZAGENS

O caso do RNF05 ensinou a distinguir, na prática, o que é função do que é qualidade, pois mostrou que um requisito escrito como não funcional pode esconder uma ação do sistema. O projeto também deu sentido concreto ao rastreamento: ligar cada requisito a uma pergunta da entrevista e cada requisito Must have a um caso de uso permitiu fazer o que a aula apresenta como benefício dessa prática, isto é, verificar que todas as necessidades dos usuários foram atendidas e que não existe comportamento extra sem relação com um requisito (Paulino, 2026, slide 19). Com a priorização, a equipe passou a tratá-la como acordo de escopo: classificar a medição para pagamento e o inventário da sinalização da cidade como Won’t have deixou explícito o que esta versão não entrega.

Por fim, o projeto mostrou que um sistema pode dar meios para cumprir obrigações que já existem. A Lei nº 14.133/2021 já exige que o fiscal registre as ocorrências do contrato (Brasil, 2021, art. 117, § 1º), e o princípio da necessidade da Lei Geral de Proteção de Dados Pessoais (LGPD), que limita o tratamento de dados ao mínimo necessário para a sua finalidade (Brasil, 2018, art. 6º, III), justifica esconder da empresa os dados de quem fez o aviso.

## 3.5 TEORIA E PRÁTICA

A base teórica do projeto está nas três primeiras aulas de Engenharia de Software, que trataram de engenharia de requisitos, técnicas de entrevista e análise de cenário. A relação mais direta aparece na própria divisão dos requisitos. Em aula, os requisitos funcionais foram definidos como os que “especificam as funções que o sistema ou componente do sistema deve ser capaz de executar”, e os não funcionais, como os que especificam atributos como confiabilidade, segurança e desempenho (Paulino, 2026, slides 6-7). No Olho na Via, essa distinção separou o que o sistema faz, como registrar um aviso ou encaminhar a ordem de serviço, das qualidades com que deve fazê-lo, como o tempo de envio e a disponibilidade.

As qualidades de um bom requisito também orientaram a especificação. Entre os exemplos de requisito não verificável apresentados em aula está “O sistema deverá ser de fácil uso” (Paulino, 2026, slide 14). O RNF02 trata dessa mesma qualidade, mas a transforma em teste: em um grupo de 10 cidadãos sem treinamento, ao menos 9 devem concluir o registro de um aviso em até 1 minuto. As características de requisito priorizado e rastreável (Paulino, 2026, slide 15) aparecem no quadro de priorização MoSCoW e na matriz de rastreabilidade. E o caso de uso, definido em aula como “uma seqüência de transações em um sistema, que tem como finalidade prover um resultado de valor mensurável para um ator individual do sistema” (Paulino, 2026, slide 66), orientou os sete casos de uso do diagrama, cada um com um objetivo.

A entrevista seguiu as técnicas estudadas. Em aula, ela foi apresentada como boa para obter conhecimento do trabalho realizado e dos problemas (Paulino, 2026, slide 36), e a apostila de técnicas de entrevista recomenda levar uma lista das perguntas, fazer perguntas detalhadas e perguntar o ponto de vista de outros usuários (Fukuda, [199-?]). No projeto, o roteiro foi preparado com antecedência, cada pergunta pede um fato concreto, como prazos, volumes e procedimentos, e a pergunta 7 trata do ponto de vista do cidadão, que não participava da entrevista.

Por fim, a análise de cenário, apresentada como uma “visão integrada do futuro que visa contribuir para a tomada de decisões no presente” (Paulino, [2018], slide 3), aparece na comparação que atravessa o projeto entre a situação atual da secretaria, com reclamações sem foto, encaminhamento por e-mail e prazos que não podem ser provados, e a situação esperada com o sistema. Essa comparação orientou tanto a escolha dos requisitos quanto a descrição do impacto esperado, na seção 3.6.

## 3.6 IMPACTO NA COMUNIDADE EXTERNA

Como o sistema não foi implantado, o projeto não teve impacto direto sobre a comunidade. O que se pode descrever é o impacto esperado caso a especificação fosse desenvolvida e adotada por uma secretaria de mobilidade.

O cidadão poderia comunicar um defeito em cerca de um minuto, pelo celular e sem cadastro obrigatório, acompanhar o aviso pelo número de protocolo e, se deixasse um contato, ser avisado quando o problema fosse resolvido. Os pedestres mais vulneráveis seriam os mais beneficiados, já que os defeitos perto de escolas e hospitais tenderiam a ser tratados primeiro: a classificação de urgência passaria a seguir critérios definidos, e o prazo de 48 horas dos casos urgentes seria contado pelo sistema.

Na secretaria, o sistema eliminaria o encaminhamento por e-mail, que hoje consome até 3 dias e às vezes leva a ordem à empresa errada, e reduziria as reclamações repetidas, porque os avisos do mesmo tipo feitos a até 30 metros um do outro seriam agrupados. O efeito mais importante, porém, seria dar ao fiscal prova do cumprimento dos prazos: com cada mudança de situação registrada com data e hora e o reparo comprovado por foto, a secretaria poderia cobrar a empresa que atrasou e aplicar as penalidades do contrato. As próprias empresas contratadas ganhariam clareza, com ordens de serviço que já chegariam com foto, local e prazo e com critérios objetivos para a aprovação do reparo.

## 3.7 IMPACTO NOS AUTORES

No plano pessoal, o projeto reforçou que o trabalho em computação começa antes do código: nenhuma linha foi programada, e o resultado é uma especificação que outra equipe poderia usar para construir o sistema. Um dos integrantes trabalha em uma empresa do setor de sinalização viária e já conhecia a contratação desses serviços por licitação. Essa visão continuou a mesma; o projeto mostrou, porém, que há espaço real para melhorias no setor, sobretudo no registro dos prazos e na comprovação dos serviços.

No plano coletivo, o projeto reforçou que uma reclamação só produz efeito quando chega ao responsável com informação suficiente, como o local exato e uma foto, e que dar retorno a quem reclama é parte do serviço público.

# 4 RESULTADOS E DISCUSSÃO

## 4.1 RESULTADOS E LITERATURA

O projeto produziu uma especificação completa para a primeira versão do Olho na Via: 10 perguntas de entrevista, 12 requisitos funcionais, 5 requisitos não funcionais em cinco categorias (desempenho, usabilidade, disponibilidade, segurança e confiabilidade), a priorização MoSCoW, um diagrama com quatro atores e sete casos de uso e a matriz de rastreabilidade. O Quadro 1, na seção 4.2, resume esses números.

Quando comparados às qualidades de requisito apresentadas em aula (Paulino, 2026, slides 14-15), os resultados atendem às de requisito verificável, priorizado e rastreável. Os requisitos não funcionais são verificáveis porque cada um traz uma condição numérica, e os funcionais têm todos uma prioridade atribuída. A rastreabilidade vale nos dois sentidos, já que cada requisito tem origem em uma pergunta da entrevista e cada requisito funcional aponta para um caso de uso ou é declarado fora desta versão.

Os dados sobre o problema reforçam as prioridades da especificação. Os pedestres respondem por 23% das mortes no trânsito no mundo (World Health Organization, 2023a). No Brasil, em 2023, foram 5.662 pedestres entre os 34.881 óbitos no trânsito (Bastos; Eleuterio, 2025), cerca de 16% do total, segundo cálculo dos autores. Esses números sustentam a decisão de tratar como urgentes a faixa de pedestre apagada em frente a escola ou hospital e a placa de “Pare” caída. Sustentam também a melhoria desejável de elevar a urgência dos avisos feitos perto desses locais (RF10).

A especificação também está alinhada à legislação. O órgão de trânsito responde pela falta ou pela incorreta colocação da sinalização (Brasil, 1997, art. 90, § 1º), e o sistema lhe dá meios de saber onde a sinalização falta e de cobrar a correção. O fiscal deve anotar em registro próprio as ocorrências do contrato (Brasil, 2021, art. 117, § 1º), e o RNF05, com os casos de uso de registro e de avaliação do reparo, produz esse registro. O princípio da necessidade da LGPD (Brasil, 2018, art. 6º, III) está no RNF04, que esconde das empresas os dados pessoais de quem fez o aviso.

## 4.2 QUADROS DE RESULTADOS

Os Quadros 1 e 2 organizam os resultados da especificação.

Quadro 1 – Síntese da especificação do Olho na Via
<!-- larguras: 5 11 -->
| Elemento | Resultado |
|---|---|
| Perguntas da entrevista | 10 |
| Requisitos funcionais | 12 |
| Requisitos não funcionais | 5, em cinco categorias: desempenho, usabilidade, disponibilidade, segurança e confiabilidade |
| Priorização MoSCoW | 7 Must have, 2 Should have, 1 Could have e 2 Won’t have |
| Atores | 4: cidadão, fiscal do contrato, empresa contratada e gestor da SEMOB |
| Casos de uso | 7 |
| Matriz de rastreabilidade | 12 requisitos funcionais: 10 ligados a casos de uso e 2 fora desta versão |
Fonte: elaborado pelos autores (2026).

Quadro 2 – Priorização MoSCoW dos requisitos funcionais
<!-- larguras: 2 10 4 -->
| RF | Requisito | Prioridade |
|---|---|---|
| RF01 | Registrar aviso com foto e local | Must have |
| RF02 | Consultar aviso pelo protocolo | Must have |
| RF03 | Analisar e classificar a urgência | Must have |
| RF04 | Encaminhar ordem de serviço à empresa da via | Must have |
| RF05 | Registrar execução com foto | Must have |
| RF06 | Aprovar ou reprovar o reparo | Must have |
| RF07 | Notificar o cidadão | Should have |
| RF08 | Agrupar avisos repetidos | Should have |
| RF09 | Painel de prazos por empresa | Must have |
| RF10 | Urgência automática perto de escolas e hospitais | Could have |
| RF11 | Medição mensal para pagamento | Won’t have |
| RF12 | Inventário de toda a sinalização | Won’t have |
Fonte: elaborado pelos autores (2026).

O Quadro 2 mostra que os sete requisitos Must have formam o ciclo completo: registrar o aviso, acompanhá-lo, classificá-lo, encaminhar a ordem de serviço, registrar a execução, avaliar o reparo e acompanhar os prazos por empresa. Os requisitos Should have e Could have melhoram esse ciclo sem ser condição para ele, e os dois Won’t have deixam explícito o que fica para versões futuras.

## 4.3 REFLEXÃO SOBRE OS RESULTADOS

O principal resultado do projeto é a coerência entre as partes: o problema descrito na entrevista explica cada requisito, a prioridade de cada requisito se justifica por uma resposta, e os requisitos essenciais estão todos representados no diagrama. A limitação mais séria está na origem desses dados: a entrevista é fictícia, e os números que ela traz, como as 300 reclamações por mês e os prazos dos contratos, são plausíveis, mas não foram medidos. O processo visto em aula inclui a validação dos requisitos com os interessados (Paulino, 2026, slide 28), e essa etapa não foi feita, porque não houve interessados reais. A especificação está, portanto, pronta para ser discutida com uma secretaria de mobilidade, mas ainda não foi confirmada por uma.

## 4.4 REGISTRO VISUAL DO PRODUTO

Como o projeto não teve ação em campo (seção 2), não há registro fotográfico do processo nem de apresentação à comunidade, e o material do projeto não está publicado em ambiente online. O registro visual do produto é o diagrama de casos de uso, reproduzido na Figura 1.

Figura 1 – Diagrama de casos de uso do Olho na Via
![](Olho na Via - casos de uso.png){15cm}
Fonte: elaborado pelos autores (2026).

# 5 CONSIDERAÇÕES FINAIS

O projeto Olho na Via atingiu o objetivo de especificar os requisitos de um sistema para a fiscalização da manutenção da sinalização viária. A partir de uma entrevista fictícia, foram especificados 12 requisitos funcionais e 5 não funcionais; os funcionais foram priorizados, modelados em casos de uso e rastreados, e a proposta foi relacionada aos ODS 11 e 16. Os dois requisitos deixados de fora, a medição mensal para o pagamento das empresas e o inventário georreferenciado da sinalização da cidade, ficam para versões futuras, assim como um protótipo de telas que permita testar o registro de um aviso em até um minuto, como pede o RNF02.

Dentro do escopo definido, o projeto cumpriu o que se propôs: elicitar, especificar, priorizar e modelar os requisitos de um sistema real o bastante para ser desenvolvido. A extensão universitária, porém, rende o máximo quando há tempo para as etapas que dependem de outras pessoas: ouvir a comunidade de fato, validar a especificação com quem vai usar o sistema e voltar para apresentar o resultado. Essas etapas não se resolvem em poucas semanas, divididas com as entregas de outras disciplinas, e são o desdobramento natural do Olho na Via: com um calendário que as comporte, a especificação pode ser levada a uma secretaria de mobilidade real e testada com os fiscais e os cidadãos que motivaram o projeto.

# REFERÊNCIAS

BASTOS, Jorge Tiago; ELEUTERIO, Paloma. **Dados consolidados de óbitos no trânsito brasileiro**: 2023. [*S. l.*]: Observatório Nacional de Segurança Viária, 8 jan. 2025. Disponível em: https://onsv.github.io/analise-datasus-2023/datasus2023.html. Acesso em: 27 nov. 2026.

BRASIL. Lei nº 9.503, de 23 de setembro de 1997. Institui o Código de Trânsito Brasileiro. Brasília, DF: Presidência da República, 1997. Disponível em: https://www.planalto.gov.br/ccivil_03/leis/l9503compilado.htm. Acesso em: 27 nov. 2026.

BRASIL. Lei nº 13.709, de 14 de agosto de 2018. Lei Geral de Proteção de Dados Pessoais (LGPD). Brasília, DF: Presidência da República, 2018. Disponível em: https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm. Acesso em: 27 nov. 2026.

BRASIL. Lei nº 14.133, de 1º de abril de 2021. Lei de Licitações e Contratos Administrativos. Brasília, DF: Presidência da República, 2021. Disponível em: https://www.planalto.gov.br/ccivil_03/_ato2019-2022/2021/lei/l14133.htm. Acesso em: 27 nov. 2026.

FUKUDA, Fernando Hideo. **Técnicas de entrevistas**. [*S. l.*: *s. n.*], [199-?]. Apostila.

MARQUES, Ana Beatriz da Silva; BASTOS, Jorge Tiago. **Dados consolidados de óbitos no trânsito brasileiro**: 2024. [*S. l.*]: Observatório Nacional de Segurança Viária, 14 jan. 2026. Disponível em: https://onsv.github.io/analise-datasus-2024/datasus2024.html. Acesso em: 27 nov. 2026.

NAÇÕES UNIDAS BRASIL. **Objetivos de Desenvolvimento Sustentável**. Brasília, DF: Nações Unidas Brasil, [2026]. Disponível em: https://brasil.un.org/pt-br/sdgs. Acesso em: 27 nov. 2026.

PAULINO, Camilla Lobo. **Análise de cenário**. Rio de Janeiro: Universidade Veiga de Almeida, [2018]. Slides da disciplina Engenharia de Software.

PAULINO, Camilla Lobo. **Engenharia de requisitos**. Rio de Janeiro: Universidade Veiga de Almeida, 2026. Slides da disciplina Engenharia de Software.

WORLD HEALTH ORGANIZATION. **Despite notable progress, road safety remains urgent global issue**. Geneva: World Health Organization, 13 Dec. 2023a. Disponível em: https://www.who.int/news/item/13-12-2023-despite-notable-progress-road-safety-remains-urgent-global-issue. Acesso em: 27 nov. 2026.

WORLD HEALTH ORGANIZATION. **Global status report on road safety 2023**. Geneva: World Health Organization, 2023b. Disponível em: https://www.who.int/publications/i/item/9789240086517. Acesso em: 27 nov. 2026.
