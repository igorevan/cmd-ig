This markdown file is for AI - see llms.txt

# Modelo de Informação - Guia de Implementação do Conjunto Mínimo de Dados (CMD) da RNDS v1.0.0

## Modelo de Informação

### Objetivo

O Conjunto Mínimo de Dados (CMD) da Atenção à Saúde é o documento público que reúne os dados clínicos e administrativos de cada contato assistencial em estabelecimentos de saúde públicos e privados do país. O CMD padroniza o registro dessas informações e contribui para reduzir a fragmentação dos dados entre os sistemas de informação em saúde.

### Marcos Legais

*  [Portaria GM/MS nº 11.952, de 13 de julho de 2026](https://www.in.gov.br/web/dou/-/portaria-gm/ms-n-11.952-de-13-de-julho-de-2026-718727333) 

### Modelo de Informação

O modelo de informação organiza os dados do CMD em seções e subseções. Para cada elemento, a tabela indica a quantidade de ocorrências permitidas, o tipo de dado, as terminologias aplicáveis e o mapeamento para o modelo computacional em FHIR.

*  **Nível** indica a posição do elemento na hierarquia. Um item de nível 2 pertence à seção de nível 1 que o antecede, e um item de nível 3 pertence ao item de nível 2 que o antecede. 
* **Ocorrência** indica o número mínimo e máximo de vezes que o elemento pode aparecer no bloco ao qual pertence.
*  **Seção/Item** identifica o bloco ou a informação a ser enviada. 
*  **Tipo de Dados** indica o formato do dado e, quando aplicável, a terminologia utilizada. 
*  **Conceito/Observações** apresenta a definição do elemento e orientações de preenchimento. 
*  **Mapeamento Computacional - FHIR** relaciona cada elemento do modelo de informação ao recurso ou campo correspondente em FHIR. A indicação `N/A` identifica os itens para os quais o modelo não apresenta mapeamento direto. 

### Blocos do Modelo de Informação

O modelo de informação do CMD reúne quatro blocos de dados sobre a identificação do indivíduo, o contato assistencial, os problemas ou diagnósticos avaliados e os procedimentos realizados.

| | | | | | |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [1..1] | Identificação do Indivíduo | Seção | Indivíduo: pessoa que recebe o atendimento registrado no contato assistencial. Todos os campos são de preenchimento obrigatório, exceto se o indivíduo não puder ser identificado durante o contato assistencial, sendo preenchida a justificativa da ausência do Cartão Nacional de Saúde (CNS) ou Cadastro de Pessoa Física (CPF). | `Composition.subject [(BRConjuntoMinimoDados-1.1)](StructureDefinition-BRConjuntoMinimoDados-1.1.md)``Encounter.subject [(BRContatoAssistencial-1.0)](StructureDefinition-BRContatoAssistencial-1.0.md)``Condition.subject [(BRProblemaDiagnostico)](StructureDefinition-BRProblemaDiagnostico.md)``Procedure.subject [(BRProcedimentoRealizado-1.0)](StructureDefinition-BRProcedimentoRealizado-1.0.md)``SupplyDelivery.patient [(BREntregaSuprimentos)](StructureDefinition-BREntregaSuprimentos.md)``Device.patient [(BROrtesesProtesesMateriais)](StructureDefinition-BROrtesesProtesesMateriais.md)` |
| 2 | [0..1] | Cartão Nacional de Saúde (CNS) ou Cadastro de Pessoa Física (CPF) | Número | Identificação unívoca dos usuários das ações e serviços de saúde, com atribuição de um número único válido em todo o território nacional. (Port. nº 940/GM/MS/2011) | `Composition.subject.identifier.value``Encounter.subject.identifier.value``Condition.subject.identifier.value``Procedure.subject.identifier.value``SupplyDelivery.patient.identifier.value``Device.patient.identifier.value` |
| 2 | [0..1] | Justificativa da impossibilidade de identificação do Indivíduo | Texto codificado | Razão pela qual não foi possível obter os dados de identificação do indivíduo no contato assistencial. (Port. nº 84/SAS/MS/1997 e Port. nº 02/SAS/SGEP/MS/2012) | `Composition.subject.extension.extension.valueCodeableConcept.coding.code``Encounter.subject.extension.extension.valueCodeableConcept.coding.code``Condition.subject.extension.extension.valueCodeableConcept.coding.code``Procedure.subject.extension.extension.valueCodeableConcept.coding.code``SupplyDelivery.patient.extension.extension.valueCodeableConcept.coding.code``Device.patient.extension.extension.valueCodeableConcept.coding.code` |
| 2 | [0..1] | Nome completo | Caracteres alfanuméricos |  | N/A |
| 2 | [0..1] | Nome completo da mãe | Caracteres alfanuméricos |  | N/A |
| 2 | [1..1] | Sexo | Texto codificado:* Masculino
* Feminino
* Ignorado
 |  | `Composition.subject.extension.extension.valueCode``Encounter.subject.extension.extension.valueCode``Condition.subject.extension.extension.valueCode``Procedure.subject.extension.extension.valueCode``SupplyDelivery.patient.extension.extension.valueCode``Device.patient.extension.extension.valueCode` |
| 2 | [0..1] | Raça/Cor | Texto codificado conforme IBGE:* Branca
* Preta
* Parda
* Amarela
* Indígena
* Sem Informação
 | Característica declarada pelas pessoas. (IBGE) | N/A |
| 2 | [1..1] | Data de nascimento | Data conforme ISO 8601 | Estima-se e informa-se apenas o ano de nascimento para contatos assistenciais de indivíduos sem identificação. | `Composition.subject.extension.extension.valueDate``Encounter.subject.extension.extension.valueDate``Condition.subject.extension.extension.valueDate``Procedure.subject.extension.extension.valueDate``SupplyDelivery.patient.extension.extension.valueDate``Device.patient.extension.extension.valueDate` |
| 2 | [0..1] | País de nascimento | Texto codificado conforme CNS | O CNS utiliza os mesmos códigos do IBGE. | N/A |
| 2 | [0..1] | Município de nascimento | Texto codificado conforme IBGE | Preenchido somente se o país de nascimento for o Brasil. | N/A |
| 2 | [0..1] | País de residência | Texto codificado conforme CNS | O CNS utiliza os mesmos códigos do IBGE. | N/A |
| 2 | [0..1] | Município de residência | Texto codificado conforme IBGE | Preenchido somente se o país de residência for o Brasil. | N/A |
| 2 | [0..1] | CEP de residência | Texto codificado conforme Correios | Preenchido somente se o país de residência for o Brasil. | N/A |
| 1 | [1..1] | Informações do Contato Assistencial | Seção |  | `Encounter [(BRContatoAssistencial-1.0)](StructureDefinition-BRContatoAssistencial-1.0.md)` |
| 2 | [1..1] | Estabelecimento de Saúde | Número do Cadastro Nacional de Estabelecimentos de Saúde (CNES) válido | Número de identificação no CNES do estabelecimento de saúde que realizou o contato assistencial | `Encounter.serviceProvider.identifier.value` |
| 2 | [1..1] | Dados da admissão | Subseção | Admissão: aceitação do indivíduo para assistência em um estabelecimento de saúde. (adaptado de Admissão do Paciente, DeCS) | N/A |
| 3 | [1..1] | Data da admissão | Data conforme ISO 8601 | Data da aceitação do indivíduo para início do contato assistencial. | `Encounter.period.start` |
| 3 | [1..1] | Procedência | Texto codificado | Identifica o serviço que encaminhou o indivíduo ou a sua iniciativa/de seu responsável na busca pelo acesso ao serviço de saúde. | `Encounter.hospitalization.admitSource.coding.code` |
| 3 | [1..1] | Modalidade assistencial | Texto codificado | Classifica os contatos assistenciais de acordo com as especificidades do modo, local e duração do atendimento. | `Composition.category.coding.code``Encounter.class.code` |
| 3 | [1..1] | Caráter do atendimento | Texto codificado | Identifica o contato assistencial de acordo com a prioridade de sua realização. | `Encounter.priority.coding.code` |
| 2 | [1..1] | Dados do desfecho | Subseção | Desfecho: conclusão do contato assistencial. | N/A |
| 3 | [1..1] | Motivo do desfecho | Texto codificado | Caracteriza o motivo de conclusão total ou parcial do contato assistencial. | `Encounter.hospitalization.dischargeDisposition.coding.code` |
| 3 | [0..1] | Data de desfecho | Data conforme ISO 8601 |  | `Encounter.period.end` |
| 2 | [1..1] | Identificação do Responsável pelo Registro | Número | Número no Cadastro de Pessoa Física (CPF) do responsável pelo registro das informações. | `Composition.attester.party.identifier.value` |
| 1 | [1..1] | Problema(s)/Diagnóstico(s) Avaliado(s) | Seção | Informações sobre a condição de saúde, lesão, deficiência ou qualquer outra questão que afete o bem-estar físico, mental ou social de um indivíduo identificadas em um contato assistencial. (adaptado do conceito de Problema/Diagnóstico do Clinical Knowledge Manager/OpenEHR). | `Condition [(BRProblemaDiagnostico)](StructureDefinition-BRProblemaDiagnostico.md)` |
| 2 | [1..N] | Terminologia que descreve o problema/diagnóstico | Texto codificado conforme OID | Identificador da terminologia que será utilizada para informar os problemas/diagnósticos avaliados. | `Condition.code.coding.system` |
| 3 | [1..1] | Versão da terminologia | Caracteres numéricos representando uma data em formato YYYYMMDD | Identificador da edição da terminologia utilizada para descrever o problema/diagnóstico no contato assistencial. | `Condition.code.coding.version` |
| 4 | [1..N] | Problema/Diagnóstico | Texto codificado por terminologia externa |  | `Condition.code.coding.code` |
| 5 | [1..1] | Indicador de presença na admissão | Texto Codificado:* Sim
* Não
* Desconhecido
 | Identifica se o problema/diagnóstico é previamente conhecido na admissão do indivíduo para o contato assistencial. | `Encounter.diagnosis.use.coding.code` |
| 5 | [1..1] | Categoria do diagnóstico | Texto Codificado:* Principal
* Secundário
 | Condição estabelecida após estudo de forma a esclarecer qual o mais importante ou principal motivo responsável pela demanda do contato assistencial. O diagnóstico principal reflete achados clínicos descobertos durante a permanência do indivíduo no estabelecimento de saúde, podendo, portanto, ser diferente do diagnóstico de admissão. (Port. nº 1.324/SAS/MS/2014). | `Encounter.diagnosis.rank` |
| 1 | [1..1] | Procedimento(s) Realizado(s) | Seção |  | `Procedure [(BRProcedimentoRealizado-1.0)](StructureDefinition-BRProcedimentoRealizado-1.0.md)` |
| 2 | [1..N] | Financiamento | Texto codificado | Terminologia que descreve o agente, instituição ou entidade responsável por custear as ações e serviços de saúde. | `Encounter.diagnosis.condition.extension.valueCodeableConcept.coding.code` |
| 3 | [1..N] | Terminologia que descreve o procedimento realizado | Texto codificado conforme OID | Identificador da terminologia que será utilizada para informar o(s) procedimento(s) realizado(s). | `Procedure.code.coding.system` |
| 4 | [1..1] | Versão da terminologia | Caracteres alfanuméricos representando uma data e uma letra ao final em formato YYYYMMDDL | Identificador da edição da terminologia utilizada para descrever o procedimento realizado. | `Procedure.code.coding.version` |
| 5 | [1..N] | Procedimento(s) realizado(s) | Texto codificado por terminologia externa | Ação de saúde realizada no indivíduo durante um contato assistencial. | `Procedure.code.coding.code` |
| 6 | [1..1] | Quantidade | Caracteres numéricos | Número de vezes que o procedimento foi realizado na data informada. | `Procedure.extension.valuePositiveInt` |
| 6 | [0..1] | CNPJ do Fornecedor da OPM | Caracteres numéricos | CNPJ do Fornecedor da OPM | `SupplyDelivery.supplier.identifier.value` |
| 6 | [0..1] | Número da Nota Fiscal | Caracteres numéricos | Número da Nota Fiscal | `SupplyDelivery.identifier.value` |
| 6 | [0..1] | Lote de Fabricação | Caracteres alfanuméricos | Lote de Fabricação | `Device.lotNumber` |
| 6 | [1..1] | Data da realização | Data conforme ISO 8601 | Data que o procedimento foi realizado. | `Procedure.performedDateTime` |
| 6 | [0..1] | Número de autorização | Caracteres alfanuméricos | Identificador da permissão para a realização de um procedimento. | `Procedure.identifier.value` |
| 6 | [1..N] | Classificação Brasileira de Ocupação/Ministério do Trabalho e Emprego (CBO/MTE) | Texto codificado conforme CBO/MTE | Atividade desempenhada pelo profissional que realizou o procedimento. | `Procedure.performer.function.coding.code` |
| 7 | [0..1] | CNS do profissional | Número do CNS | Número válido do CNS do profissional no CNES do estabelecimento de saúde ou do seu terceiro que identifica de forma unívoca o profissional que realizou o procedimento. | `Procedure.performer.actor.identifier.value` |
| 8 | [0..1] | Estabelecimento de saúde terceiro | Número de CNES | Número válido de um estabelecimento de saúde que identifica o serviço terceiro do estabelecimento de saúde do contato assistencial. | `Procedure.performer.onBehalfOf.identifier.value` |
| 8 | [0..1] | Equipe de saúde | Número do Identificador Nacional de Equipe (INE) | Número válido do INE no CNES do estabelecimento de saúde ou do terceiro que realizou o procedimento e que identifica um conjunto de profissionais de saúde destinado a um contato assistencial. | `Procedure.performer.extension.valueInteger` |

