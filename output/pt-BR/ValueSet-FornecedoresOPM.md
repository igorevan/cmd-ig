# Fornecedores OPM - Guia de Implementação do Conjunto Mínimo de Dados (CMD) da RNDS v1.0.0

## ValueSet: Fornecedores OPM 

 **References** 

* [Entrega de Suprimentos](StructureDefinition-BREntregaSuprimentos.md)

### Definição lógica (CLD)

 

### Expansão

No Expansion for this valueset (Unknown Code System)

-------

 [Descrição do(s) quadro(s) acima](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "FornecedoresOPM",
  "language" : "pt-BR",
  "url" : "http://www.saude.gov.br/fhir/r4/ValueSet/FornecedoresOPM",
  "version" : "1.0.0",
  "name" : "FornecedoresOPM",
  "title" : "Fornecedores OPM",
  "status" : "active",
  "experimental" : false,
  "date" : "2025-09-20T00:00:00-03:00",
  "publisher" : "Ministério da Saúde do Brasil",
  "contact" : [{
    "name" : "Ministério da Saúde do Brasil",
    "telecom" : [{
      "system" : "url",
      "value" : "http://www.saude.gov.br"
    },
    {
      "system" : "email",
      "value" : "cgiis.datasus@saude.gov.br"
    }]
  }],
  "description" : "Fornecedores de órteses, próteses e materiais especiais",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "BR"
    }]
  }],
  "immutable" : false,
  "compose" : {
    "include" : [{
      "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRFornecedoresAnvisa"
    },
    {
      "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRTerceirosBrasil"
    },
    {
      "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRMantenedoras"
    },
    {
      "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BREstabelecimentosCNPJ"
    }]
  }
}

```
