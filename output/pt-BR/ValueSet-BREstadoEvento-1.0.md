# Estado do Evento - Guia de Implementação do Conjunto Mínimo de Dados (CMD) da RNDS v1.0.0

## ValueSet: Estado do Evento 

 **References** 

* [Procedimento Realizado](StructureDefinition-BRProcedimentoRealizado-1.0.md)

### Definição lógica (CLD)

 

### Expansão

-------

 [Descrição do(s) quadro(s) acima](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "BREstadoEvento-1.0",
  "language" : "pt-BR",
  "url" : "http://www.saude.gov.br/fhir/r4/ValueSet/BREstadoEvento-1.0",
  "version" : "1.0.0",
  "name" : "BREstadoEvento",
  "title" : "Estado do Evento",
  "status" : "active",
  "experimental" : false,
  "date" : "2020-04-07T12:14:07.8417018+00:00",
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
  "description" : "Identificação do estado de um evento.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "BR"
    }]
  }],
  "immutable" : false,
  "compose" : {
    "include" : [{
      "system" : "http://hl7.org/fhir/event-status",
      "concept" : [{
        "code" : "preparation",
        "display" : "Pré-procedimento"
      },
      {
        "code" : "in-progress",
        "display" : "Em andamento"
      },
      {
        "code" : "not-done",
        "display" : "Não Realizado"
      },
      {
        "code" : "on-hold",
        "display" : "Suspenso"
      },
      {
        "code" : "stopped",
        "display" : "Cancelado"
      },
      {
        "code" : "completed",
        "display" : "Completado"
      },
      {
        "code" : "unknown",
        "display" : "Desconhecido"
      },
      {
        "code" : "entered-in-error",
        "display" : "Entrada com erro"
      }]
    }]
  }
}

```
