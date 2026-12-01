# Olho na Via: documento-mestre do Projeto de Extensão V

> Documento de trabalho. As seções a) a h) viram o relatório em PDF (até 3 páginas). Os apêndices "Origem dos requisitos" e "Fontes conferidas" são controle interno e não vão para o PDF.

**Projeto de Extensão V · Disciplina associada: Engenharia de Software · Universidade Veiga de Almeida (UVA)**

## a) Nome do grupo e RA de cada integrante

**Grupo:** Olho na Via. **Integrantes (RA):** Caio Parada Oliveira Planinschek (1240205596), Cauã Manuel Proença de Andrade (1240109764), Emanuell Carvalho Pires (1250200198), Felipe Valentim Gabry (1240114958), Gabriel Albuquerque Varela Santarello (1240110815), Igor Rocha Lobato (1240114118) e João Victor Berçot Chabudet Cabral (1240108001).

## b) Descrição da organização e problema abordado

A Secretaria Municipal de Mobilidade Urbana (SEMOB) de Ipê Dourado, município fictício de cerca de 400 mil habitantes, responde pela sinalização de trânsito da cidade, mas não executa os serviços: a pintura de faixas, a troca de placas e a reposição de tachões são feitas por empresas contratadas por licitação, cada uma responsável por um lote de vias, porque o investimento em equipamentos e em equipe treinada é alto demais para a prefeitura. Por isso, a secretaria depende dessas empresas e enxerga pouco do que acontece na rua: os defeitos chegam pela ouvidoria, por e-mail, pelas redes sociais ou depois de um acidente, sem foto nem localização exata, e não há como provar se a empresa cumpriu o prazo do contrato nem se o reparo ficou bom. O Olho na Via é um sistema web e móvel em que o cidadão comunica o problema com foto e localização, o fiscal do contrato analisa o aviso e classifica a urgência, a ordem de serviço segue automaticamente para a empresa responsável pela via e o reparo só é encerrado depois de comprovado com foto e aprovado pelo fiscal, o que dá à prefeitura controle sobre os prazos e dá ao cidadão o retorno que hoje ele não recebe.

## c) Roteiro de entrevista fictícia (perguntas e respostas)

**Entrevistador:** Caio Planinschek. **Representante da organização:** Gabriel Santarello, no papel de Helena Duarte (personagem fictícia), coordenadora de Fiscalização de Sinalização da SEMOB.

**P1. Como os problemas de sinalização chegam hoje à secretaria?**
R1. Pela ouvidoria, por e-mail, pelas redes sociais e por ofícios de vereadores. São cerca de 300 reclamações por mês, quase sempre sem foto e com endereço vago, como “perto do mercado”. Muitas vezes só sabemos do problema depois de um acidente.

**P2. Quem executa os reparos?**
R2. Três empresas contratadas por licitação, cada uma responsável por um lote de vias: Norte, Centro e Sul. A prefeitura não tem equipamento nem equipe treinada; o nosso papel é fiscalizar.

**P3. Como é feito o encaminhamento para as empresas?**
R3. Um servidor lê a reclamação, descobre em que lote fica a rua e manda um e-mail para a empresa. Isso leva até 3 dias e, às vezes, a ordem vai para a empresa errada.

**P4. Como vocês decidem o que é urgente?**
R4. Faixa de pedestre apagada na frente de escola ou hospital e placa de “Pare” caída são urgentes. Defeitos em vias de grande fluxo têm prioridade alta, e o resto é normal. Hoje essa decisão depende de quem lê a reclamação.

**P5. Que prazos os contratos estabelecem?**
R5. São 48 horas para casos urgentes, 5 dias úteis para prioridade alta e 15 dias corridos para os normais, contados a partir da ordem de serviço. Como não conseguimos provar o atraso, quase nunca aplicamos multa.

**P6. Como vocês confirmam que o serviço foi feito?**
R6. A empresa manda uma planilha no fim do mês, e o fiscal só consegue visitar uma parte dos locais. Queremos foto do depois, com local, data e hora, e poder reprovar um reparo malfeito.

**P7. O que mais incomoda o cidadão?**
R7. Ficar sem retorno. Ele reclama e nunca sabe se alguém viu, então a mesma faixa apagada recebe 10 reclamações. Precisamos de um número de protocolo, de um aviso quando o problema for resolvido e de juntar as reclamações repetidas do mesmo local.

**P8. Como o cidadão e os fiscais vão usar o sistema?**
R8. Quase sempre pelo celular, na rua, com internet móvel fraca. O cidadão desiste se demorar: tem que levar cerca de um minuto, sem cadastro longo. E o sistema precisa funcionar também à noite e nos fins de semana, quando acontecem muitos acidentes.

**P9. Que cuidados vocês esperam com os dados pessoais?**
R9. A empresa contratada não pode ver o nome nem o telefone de quem avisou, só o problema e o local. A identificação fica só com a secretaria, por causa da Lei Geral de Proteção de Dados (LGPD), e o cidadão precisa poder acompanhar o aviso sem se identificar.

**P10. O que fica fora desta primeira versão?**
R10. O cálculo da medição para pagar as empresas e o inventário de toda a sinalização da cidade ficam para depois. O essencial agora é o ciclo do aviso até o reparo aprovado e um painel para o gestor da secretaria acompanhar os prazos de cada empresa. Se der tempo, seria bom o sistema subir sozinho a urgência perto de escolas e hospitais.

## d) Lista de requisitos funcionais (RF) e não funcionais (RNF)

**Requisitos funcionais**

RF01: O sistema deve permitir que o cidadão registre um aviso de sinalização danificada com foto, tipo de problema e localização no mapa, com nome e telefone opcionais.
RF02: O sistema deve permitir que o cidadão consulte a situação do aviso pelo número de protocolo gerado no registro, sem precisar se identificar.
RF03: O sistema deve permitir que o fiscal analise o aviso pela foto e pela localização e classifique a urgência como urgente, alta ou normal.
RF04: O sistema deve gerar a ordem de serviço e encaminhá-la automaticamente à empresa contratada responsável pelo lote da via assim que o fiscal classificar a urgência.
RF05: O sistema deve permitir que a empresa contratada registre a execução do reparo com foto do serviço concluído, com localização, data e hora gravadas automaticamente.
RF06: O sistema deve permitir que o fiscal aprove ou reprove o reparo registrado, devolvendo à empresa a ordem de serviço reprovada.
RF07: O sistema deve notificar o cidadão quando o aviso dele for resolvido, caso ele tenha informado um contato.
RF08: O sistema deve agrupar em um único aviso os registros do mesmo tipo de problema feitos a até 30 metros de distância um do outro.
RF09: O sistema deve exibir ao gestor da SEMOB um painel com os prazos cumpridos e atrasados de cada empresa contratada, destacando as ordens de serviço vencidas.
RF10: O sistema deve elevar para urgente os avisos registrados a até 200 metros de escolas e hospitais, cabendo ao fiscal confirmar a classificação.
RF11: O sistema deve calcular a medição mensal dos serviços para o pagamento das empresas contratadas.
RF12: O sistema deve manter o inventário georreferenciado de toda a sinalização da cidade.

**Requisitos não funcionais**

RNF01: O sistema deve comprimir a foto para até 1 MB e concluir o envio do aviso em no máximo 15 segundos em conexão móvel de 1 Mbit/s (desempenho).
RNF02: O sistema deve permitir que, em teste com 10 cidadãos sem treinamento, ao menos 9 concluam o registro de um aviso em até 1 minuto (usabilidade).
RNF03: O sistema deve permanecer disponível em 99,5% do tempo de cada mês, inclusive à noite e nos fins de semana (disponibilidade).
RNF04: O sistema deve ocultar das empresas contratadas 100% dos dados pessoais de quem registrou o aviso, restringindo esses dados aos servidores da SEMOB (segurança).
RNF05: O sistema deve registrar a data e a hora de cada mudança de situação da ordem de serviço com precisão de 1 minuto, sem permitir alteração posterior (confiabilidade).

## e) Tabela de priorização MoSCoW

| RF | Requisito | MoSCoW | Justificativa |
|---|---|---|---|
| RF01 | Registrar aviso com foto e local | Must have | Sem o aviso, o ciclo não começa (P1). |
| RF02 | Consultar aviso pelo protocolo | Must have | É a principal queixa do cidadão (P7). |
| RF03 | Analisar e classificar a urgência | Must have | Define o prazo do contrato (P4, P5). |
| RF04 | Encaminhar ordem de serviço à empresa da via | Must have | Elimina o atraso e o erro do e-mail (P3). |
| RF05 | Registrar execução com foto | Must have | Comprova o serviço (P6). |
| RF06 | Aprovar ou reprovar o reparo | Must have | Dá poder de fiscalização (P6). |
| RF07 | Notificar o cidadão | Should have | Importante, mas o protocolo já permite consultar a situação (P7). |
| RF08 | Agrupar avisos repetidos | Should have | Reduz retrabalho, sem impedir o uso (P7). |
| RF09 | Painel de prazos por empresa | Must have | Essencial segundo a coordenação (P10). |
| RF10 | Urgência automática perto de escolas e hospitais | Could have | Desejável “se der tempo” (P10). |
| RF11 | Medição mensal para pagamento | Won't have | Fora desta versão (P10). |
| RF12 | Inventário de toda a sinalização | Won't have | Fora desta versão (P10). |

## f) Diagrama de Casos de Uso

![Diagrama de Casos de Uso do Olho na Via](Olho%20na%20Via%20-%20casos%20de%20uso.png)

## g) Matriz de rastreabilidade RF → Caso de Uso

| Requisito funcional | Caso de uso correspondente |
|---|---|
| RF01 | UC01 Registrar aviso |
| RF02 | UC02 Acompanhar aviso |
| RF03 | UC03 Classificar aviso |
| RF04 | UC04 Encaminhar ordem de serviço |
| RF05 | UC05 Registrar execução do reparo |
| RF06 | UC06 Avaliar reparo |
| RF07 | UC02 Acompanhar aviso |
| RF08 | UC01 Registrar aviso |
| RF09 | UC07 Acompanhar prazos por empresa |
| RF10 | UC03 Classificar aviso |
| RF11 | Fora desta versão (Won't have) |
| RF12 | Fora desta versão (Won't have) |

## h) ODS escolhidas (número e nome), link e justificativa em até 5 linhas

**ODS 11: Cidades e Comunidades Sustentáveis** (principal) e **ODS 16: Paz, Justiça e Instituições Eficazes** (complementar). Link: https://brasil.un.org/pt-br/sdgs

O Olho na Via contribui para a meta 11.2 (transporte seguro e segurança rodoviária, com atenção a crianças, idosos e pessoas com deficiência), porque ajuda a cobrar o reparo da sinalização no prazo do contrato, e para a meta 16.6 (instituições eficazes e transparentes), porque registra cada reparo com data, hora e foto.

---

## Apêndice interno: Origem dos requisitos

| Requisito | Pergunta de origem |
|---|---|
| RF01 | P1, P8 |
| RF02 | P7, P9 |
| RF03 | P4 |
| RF04 | P2, P3 |
| RF05 | P6 |
| RF06 | P6 |
| RF07 | P7 |
| RF08 | P7 |
| RF09 | P10 |
| RF10 | P4, P10 |
| RF11 | P10 |
| RF12 | P10 |
| RNF01 | P8 |
| RNF02 | P8 |
| RNF03 | P8 |
| RNF04 | P9 |
| RNF05 | P5, P6 |

## Apêndice interno: Fontes conferidas (acesso em 27/11/2026)

- **ODS 11** (https://brasil.un.org/pt-br/sdgs/11): nome "Cidades e comunidades sustentáveis". Meta 11.2, literal: "Até 2030, proporcionar o acesso a sistemas de transporte seguros, acessíveis, sustentáveis e a preço acessível para todos, melhorando a segurança rodoviária por meio da expansão dos transportes públicos, com especial atenção para as necessidades das pessoas em situação de vulnerabilidade, mulheres, crianças, pessoas com deficiência e idosos".
- **ODS 3** (https://brasil.un.org/pt-br/sdgs/3): nome "Saúde e Bem-Estar". Meta 3.6, literal: "Até 2020, reduzir pela metade as mortes e os ferimentos globais por acidentes em estradas". O prazo da meta já passou; por isso ela ficou fora do item h) (decisão de 27/11, também para caber nas 5 linhas).
- **ODS 16** (https://brasil.un.org/pt-br/sdgs/16, acesso em 01/12/2026): nome "Paz, Justiça e Instituições Eficazes". Meta 16.6, literal: "Desenvolver instituições eficazes, responsáveis e transparentes em todos os níveis". Entrou no item h) como ODS complementar em 01/12, para alinhar o relatório ao Desafio 2.
- **Lei 14.133/2021, art. 117** (planalto.gov.br): "A execução do contrato deverá ser acompanhada e fiscalizada por 1 (um) ou mais fiscais do contrato", representantes da Administração especialmente designados; § 1º: "O fiscal do contrato anotará em registro próprio todas as ocorrências relacionadas à execução do contrato". Sustenta o ator "Fiscal do contrato". Não citado no relatório, para economizar espaço.
