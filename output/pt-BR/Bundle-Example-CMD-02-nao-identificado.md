This markdown file is for AI - see llms.txt

# Bundle 2 de exemplo do CMD (Não Identificado) - Guia de Implementação do Conjunto Mínimo de Dados (CMD) da RNDS v1.0.0

## Exemplo Bundle: Bundle 2 de exemplo do CMD (Não Identificado)



## Resource Content

```json
{
  "resourceType" : "Bundle",
  "id" : "Example-CMD-02-nao-identificado",
  "identifier" : {
    "system" : "http://www.saude.gov.br/fhir/r4/NamingSystem/BRRNDS-4457",
    "value" : "999500ab-0b36-4964-a7ab-ca92d346dd5c"
  },
  "type" : "document",
  "timestamp" : "2025-10-29T12:28:04.498-03:00",
  "entry" : [{
    "fullUrl" : "urn:uuid:0bff2b00-fc31-4911-b442-8a1f1c06c0cb",
    "resource" : {
      "resourceType" : "Composition",
      "meta" : {
        "lastUpdated" : "2025-10-29T12:28:04.498-03:00",
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRConjuntoMinimoDados-1.1"]
      },
      "status" : "final",
      "type" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRTipoDocumento",
          "code" : "CMD"
        }]
      },
      "category" : [{
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRModalidadeAssistencial",
          "code" : "07"
        }]
      }],
      "subject" : {
        "extension" : [{
          "extension" : [{
            "url" : "gender",
            "valueCode" : "male"
          },
          {
            "url" : "birthYear",
            "valueDate" : "1980"
          },
          {
            "url" : "reason",
            "valueCodeableConcept" : {
              "coding" : [{
                "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRJustificativaIndividuoNaoIdentificado",
                "code" : "04"
              }]
            }
          }],
          "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuoNaoIdentificado-1.0"
        }]
      },
      "date" : "2025-10-29",
      "author" : [{
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BREstabelecimentoSaude-1.0",
          "value" : "0010456"
        }
      }],
      "title" : "Conjunto Mínimo de Dados",
      "attester" : [{
        "mode" : "professional",
        "party" : {
          "identifier" : {
            "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
            "value" : "55615542047"
          }
        }
      }],
      "section" : [{
        "entry" : [{
          "reference" : "urn:uuid:b6d508b3-3ea1-464f-bf80-53ebe243d555"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:d8733bbf-3015-4ddc-a7c6-cf7ca1302c3e"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:d66ddab9-785d-45c5-b553-445e0bde71a5"
        }]
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:b6d508b3-3ea1-464f-bf80-53ebe243d555",
    "resource" : {
      "resourceType" : "Encounter",
      "meta" : {
        "lastUpdated" : "2025-10-29T12:28:04.498-03:00",
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRContatoAssistencial-1.0"]
      },
      "status" : "finished",
      "class" : {
        "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRModalidadeAssistencial",
        "code" : "07"
      },
      "priority" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCaraterAtendimento",
          "code" : "01"
        }]
      },
      "subject" : {
        "extension" : [{
          "extension" : [{
            "url" : "gender",
            "valueCode" : "male"
          },
          {
            "url" : "birthYear",
            "valueDate" : "1980"
          },
          {
            "url" : "reason",
            "valueCodeableConcept" : {
              "coding" : [{
                "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRJustificativaIndividuoNaoIdentificado",
                "version" : "01",
                "code" : "04"
              }]
            }
          }],
          "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuoNaoIdentificado-1.0"
        }]
      },
      "participant" : [{
        "extension" : [{
          "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BROcupacao-1.0",
          "valueCodeableConcept" : {
            "coding" : [{
              "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCBO",
              "code" : "225103"
            }]
          }
        }],
        "individual" : {
          "identifier" : {
            "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRProfissional-1.0",
            "value" : "706406670784287"
          }
        }
      }],
      "period" : {
        "start" : "2025-09-08T10:00:00-03:00",
        "end" : "2025-09-08T10:30:00-03:00"
      },
      "diagnosis" : [{
        "condition" : {
          "reference" : "urn:uuid:d8733bbf-3015-4ddc-a7c6-cf7ca1302c3e"
        },
        "use" : {
          "coding" : [{
            "system" : "http://terminology.hl7.org/CodeSystem/diagnosis-role",
            "code" : "AD"
          }]
        },
        "rank" : 1
      },
      {
        "condition" : {
          "extension" : [{
            "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRFinanciamento-1.0",
            "valueCodeableConcept" : {
              "coding" : [{
                "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRFinanciamento",
                "code" : "01"
              }]
            }
          }],
          "reference" : "urn:uuid:d66ddab9-785d-45c5-b553-445e0bde71a5"
        }
      }],
      "hospitalization" : {
        "admitSource" : {
          "coding" : [{
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRProcedencia",
            "code" : "12"
          }]
        },
        "dischargeDisposition" : {
          "coding" : [{
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRMotivoDesfecho",
            "code" : "09"
          }]
        }
      },
      "serviceProvider" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BREstabelecimentoSaude-1.0",
          "value" : "0010456"
        }
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:d8733bbf-3015-4ddc-a7c6-cf7ca1302c3e",
    "resource" : {
      "resourceType" : "Condition",
      "meta" : {
        "lastUpdated" : "2025-10-29T12:28:04.499-03:00",
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRProblemaDiagnostico"]
      },
      "code" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCID10",
          "code" : "H61",
          "display" : "Transtornos do ouvido externo"
        }]
      },
      "subject" : {
        "extension" : [{
          "extension" : [{
            "url" : "gender",
            "valueCode" : "male"
          },
          {
            "url" : "birthYear",
            "valueDate" : "1980"
          },
          {
            "url" : "reason",
            "valueCodeableConcept" : {
              "coding" : [{
                "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRJustificativaIndividuoNaoIdentificado",
                "version" : "01",
                "code" : "04"
              }]
            }
          }],
          "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuoNaoIdentificado-1.0"
        }]
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:d66ddab9-785d-45c5-b553-445e0bde71a5",
    "resource" : {
      "resourceType" : "Procedure",
      "meta" : {
        "lastUpdated" : "2025-10-29T12:28:04.499-03:00",
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRProcedimentoRealizado-1.0"]
      },
      "extension" : [{
        "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRQuantidade-1.0",
        "valuePositiveInt" : 1
      }],
      "status" : "completed",
      "code" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRTabelaSUS",
          "code" : "0201010089"
        }]
      },
      "subject" : {
        "extension" : [{
          "extension" : [{
            "url" : "gender",
            "valueCode" : "male"
          },
          {
            "url" : "birthYear",
            "valueDate" : "1980"
          },
          {
            "url" : "reason",
            "valueCodeableConcept" : {
              "coding" : [{
                "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRJustificativaIndividuoNaoIdentificado",
                "version" : "01",
                "code" : "04"
              }]
            }
          }],
          "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuoNaoIdentificado-1.0"
        }]
      },
      "performedDateTime" : "2025-09-08T10:00:00-03:00",
      "performer" : [{
        "function" : {
          "coding" : [{
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCBO",
            "code" : "225103"
          }]
        },
        "actor" : {
          "identifier" : {
            "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRProfissional-1.0",
            "value" : "706406670784287"
          }
        }
      }]
    }
  }]
}

```
