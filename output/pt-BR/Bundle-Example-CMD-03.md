# Bundle 3 de exemplo do CMD - Guia de Implementação do Conjunto Mínimo de Dados (CMD) da RNDS v1.0.0

## Exemplo Bundle: Bundle 3 de exemplo do CMD



## Resource Content

```json
{
  "resourceType" : "Bundle",
  "id" : "Example-CMD-03",
  "meta" : {
    "lastUpdated" : "2026-11-07T14:57:41.889-03:00"
  },
  "identifier" : {
    "system" : "http://www.saude.gov.br/fhir/r4/NamingSystem/BRRNDS-4457",
    "value" : "39393f72-1b31-4490-9d33-f44aa693a72a"
  },
  "type" : "document",
  "timestamp" : "2026-11-07T14:57:41.889-03:00",
  "entry" : [{
    "fullUrl" : "urn:uuid:1eb78dc6-9215-4eb6-9a03-a32a1955e097-c0m1",
    "resource" : {
      "resourceType" : "Composition",
      "id" : "1eb78dc6-9215-4eb6-9a03-a32a1955e097-c0m1",
      "meta" : {
        "lastUpdated" : "2026-11-07T14:57:41.889-03:00",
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
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "17265619846"
        }
      },
      "date" : "2026-11-07",
      "author" : [{
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BREstabelecimentoSaude-1.0",
          "value" : "8121346"
        }
      }],
      "title" : "Conjunto Mínimo de Dados",
      "attester" : [{
        "mode" : "professional",
        "party" : {
          "identifier" : {
            "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
            "value" : "88399232092"
          }
        }
      }],
      "section" : [{
        "entry" : [{
          "reference" : "Encounter/1eb78dc6-9215-4eb6-9a03-a32a1955e097-c0m1-1"
        }]
      },
      {
        "entry" : [{
          "reference" : "Condition/1eb78dc6-9215-4eb6-9a03-a32a1955e097-c0m1-2"
        }]
      },
      {
        "entry" : [{
          "reference" : "Procedure/1eb78dc6-9215-4eb6-9a03-a32a1955e097-c0m1-3"
        }]
      },
      {
        "entry" : [{
          "reference" : "Procedure/1eb78dc6-9215-4eb6-9a03-a32a1955e097-c0m1-4"
        }]
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:1eb78dc6-9215-4eb6-9a03-a32a1955e097-c0m1-1",
    "resource" : {
      "resourceType" : "Encounter",
      "id" : "1eb78dc6-9215-4eb6-9a03-a32a1955e097-c0m1-1",
      "meta" : {
        "lastUpdated" : "2026-11-07T14:57:41.889-03:00",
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
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "17265619846"
        }
      },
      "participant" : [{
        "extension" : [{
          "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BROcupacao-1.0",
          "valueCodeableConcept" : {
            "coding" : [{
              "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCBO",
              "code" : "225320"
            }]
          }
        }],
        "type" : [{
          "coding" : [{
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRResponsabilidadeParticipante",
            "code" : "solicitante"
          }]
        }],
        "individual" : {
          "identifier" : {
            "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRProfissional-1.0",
            "value" : "709105232232530"
          }
        }
      },
      {
        "extension" : [{
          "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BROcupacao-1.0",
          "valueCodeableConcept" : {
            "coding" : [{
              "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCBO",
              "code" : "225320"
            }]
          }
        }],
        "type" : [{
          "coding" : [{
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRResponsabilidadeParticipante",
            "code" : "solicitante"
          }]
        }],
        "individual" : {
          "identifier" : {
            "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRProfissional-1.0",
            "value" : "709105232232530"
          }
        }
      }],
      "period" : {
        "start" : "2026-10-08T00:00:00-03:00",
        "end" : "2026-10-08T00:00:00-03:00"
      },
      "diagnosis" : [{
        "condition" : {
          "reference" : "Condition/1eb78dc6-9215-4eb6-9a03-a32a1955e097-c0m1-2"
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
          "reference" : "Procedure/1eb78dc6-9215-4eb6-9a03-a32a1955e097-c0m1-3"
        }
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
          "reference" : "Procedure/1eb78dc6-9215-4eb6-9a03-a32a1955e097-c0m1-4"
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
            "code" : "01"
          }]
        }
      },
      "serviceProvider" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BREstabelecimentoSaude-1.0",
          "value" : "8121346"
        }
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:1eb78dc6-9215-4eb6-9a03-a32a1955e097-c0m1-2",
    "resource" : {
      "resourceType" : "Condition",
      "id" : "1eb78dc6-9215-4eb6-9a03-a32a1955e097-c0m1-2",
      "meta" : {
        "lastUpdated" : "2026-11-07T14:57:41.889-03:00",
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRProblemaDiagnostico"]
      },
      "code" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCID10",
          "version" : "202610",
          "code" : "Z00"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "17265619846"
        }
      },
      "note" : [{
        "text" : "Exame geral e investigação de pessoas sem queixas e sem diagnóstico relatado"
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:1eb78dc6-9215-4eb6-9a03-a32a1955e097-c0m1-3",
    "resource" : {
      "resourceType" : "Procedure",
      "id" : "1eb78dc6-9215-4eb6-9a03-a32a1955e097-c0m1-3",
      "meta" : {
        "lastUpdated" : "2026-11-07T14:57:41.889-03:00",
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
          "code" : "0206020015"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "17265619846"
        }
      },
      "performedDateTime" : "2026-10-08T00:00:00-03:00",
      "performer" : [{
        "function" : {
          "coding" : [{
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCBO",
            "code" : "225320"
          }]
        },
        "actor" : {
          "identifier" : {
            "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRProfissional-1.0",
            "value" : "709105232232530"
          }
        }
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:1eb78dc6-9215-4eb6-9a03-a32a1955e097-c0m1-4",
    "resource" : {
      "resourceType" : "Procedure",
      "id" : "1eb78dc6-9215-4eb6-9a03-a32a1955e097-c0m1-4",
      "meta" : {
        "lastUpdated" : "2026-11-07T14:57:41.889-03:00",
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
          "code" : "0206020031"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "17265619846"
        }
      },
      "performedDateTime" : "2026-10-08T00:00:00-03:00",
      "performer" : [{
        "function" : {
          "coding" : [{
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCBO",
            "code" : "225320"
          }]
        },
        "actor" : {
          "identifier" : {
            "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRProfissional-1.0",
            "value" : "709105232232530"
          }
        }
      }]
    }
  }]
}

```
