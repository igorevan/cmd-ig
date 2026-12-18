# Bundle 5 de exemplo do CMD - Guia de Implementação do Conjunto Mínimo de Dados (CMD) da RNDS v1.0.0

## Exemplo Bundle: Bundle 5 de exemplo do CMD



## Resource Content

```json
{
  "resourceType" : "Bundle",
  "id" : "Example-CMD-05",
  "meta" : {
    "lastUpdated" : "2026-11-09T11:07:34.335-03:00"
  },
  "identifier" : {
    "system" : "http://www.saude.gov.br/fhir/r4/NamingSystem/BRRNDS-4457",
    "value" : "806a9fde-776f-4cb5-b00a-af8656ca1b43"
  },
  "type" : "document",
  "timestamp" : "2026-11-09T11:07:34.335-03:00",
  "entry" : [{
    "fullUrl" : "urn:uuid:41ed1311-dab9-42e8-9950-d243449dca4e-c0m1",
    "resource" : {
      "resourceType" : "Composition",
      "id" : "41ed1311-dab9-42e8-9950-d243449dca4e-c0m1",
      "meta" : {
        "lastUpdated" : "2026-11-09T11:07:34.335-03:00",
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
          "value" : "88080331120"
        }
      },
      "date" : "2026-11-09",
      "author" : [{
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BREstabelecimentoSaude-1.0",
          "value" : "8021252"
        }
      }],
      "title" : "Conjunto Mínimo de Dados",
      "attester" : [{
        "mode" : "professional",
        "party" : {
          "identifier" : {
            "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
            "value" : "16296434081"
          }
        }
      }],
      "section" : [{
        "entry" : [{
          "reference" : "Encounter/41ed1311-dab9-42e8-9950-d243449dca4e-c0m1-1"
        }]
      },
      {
        "entry" : [{
          "reference" : "Condition/41ed1311-dab9-42e8-9950-d243449dca4e-c0m1-2"
        }]
      },
      {
        "entry" : [{
          "reference" : "Procedure/41ed1311-dab9-42e8-9950-d243449dca4e-c0m1-3"
        }]
      },
      {
        "entry" : [{
          "reference" : "Procedure/41ed1311-dab9-42e8-9950-d243449dca4e-c0m1-4"
        }]
      },
      {
        "entry" : [{
          "reference" : "Procedure/41ed1311-dab9-42e8-9950-d243449dca4e-c0m1-5"
        }]
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:41ed1311-dab9-42e8-9950-d243449dca4e-c0m1-1",
    "resource" : {
      "resourceType" : "Encounter",
      "id" : "41ed1311-dab9-42e8-9950-d243449dca4e-c0m1-1",
      "meta" : {
        "lastUpdated" : "2026-11-09T11:07:34.335-03:00",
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
          "value" : "88080331120"
        }
      },
      "participant" : [{
        "extension" : [{
          "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BROcupacao-1.0",
          "valueCodeableConcept" : {
            "coding" : [{
              "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCBO",
              "code" : "225250"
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
            "value" : "709807077119999"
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
            "value" : "707407093006475"
          }
        }
      },
      {
        "extension" : [{
          "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BROcupacao-1.0",
          "valueCodeableConcept" : {
            "coding" : [{
              "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCBO",
              "code" : "225250"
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
            "value" : "709807077119999"
          }
        }
      }],
      "period" : {
        "start" : "2026-09-08T00:00:00-03:00",
        "end" : "2026-09-19T00:00:00-03:00"
      },
      "diagnosis" : [{
        "condition" : {
          "reference" : "Condition/41ed1311-dab9-42e8-9950-d243449dca4e-c0m1-2"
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
          "reference" : "Procedure/41ed1311-dab9-42e8-9950-d243449dca4e-c0m1-3"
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
          "reference" : "Procedure/41ed1311-dab9-42e8-9950-d243449dca4e-c0m1-4"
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
          "reference" : "Procedure/41ed1311-dab9-42e8-9950-d243449dca4e-c0m1-5"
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
          "value" : "8021252"
        }
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:41ed1311-dab9-42e8-9950-d243449dca4e-c0m1-2",
    "resource" : {
      "resourceType" : "Condition",
      "id" : "41ed1311-dab9-42e8-9950-d243449dca4e-c0m1-2",
      "meta" : {
        "lastUpdated" : "2026-11-09T11:07:34.335-03:00",
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRProblemaDiagnostico"]
      },
      "code" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCID10",
          "version" : "202609",
          "code" : "N95"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "88080331120"
        }
      },
      "note" : [{
        "text" : "Transtornos da menopausa e da perimenopausa"
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:41ed1311-dab9-42e8-9950-d243449dca4e-c0m1-3",
    "resource" : {
      "resourceType" : "Procedure",
      "id" : "41ed1311-dab9-42e8-9950-d243449dca4e-c0m1-3",
      "meta" : {
        "lastUpdated" : "2026-11-09T11:07:34.335-03:00",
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
          "code" : "0906010012"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "88080331120"
        }
      },
      "performedDateTime" : "2026-09-08T00:00:00-03:00",
      "performer" : [{
        "function" : {
          "coding" : [{
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCBO",
            "code" : "225250"
          }]
        },
        "actor" : {
          "identifier" : {
            "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRProfissional-1.0",
            "value" : "709807077119999"
          }
        }
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:41ed1311-dab9-42e8-9950-d243449dca4e-c0m1-4",
    "resource" : {
      "resourceType" : "Procedure",
      "id" : "41ed1311-dab9-42e8-9950-d243449dca4e-c0m1-4",
      "meta" : {
        "lastUpdated" : "2026-11-09T11:07:34.335-03:00",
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
          "code" : "0205020186"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "88080331120"
        }
      },
      "performedDateTime" : "2026-09-08T00:00:00-03:00",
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
            "value" : "707407093006475"
          }
        }
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:41ed1311-dab9-42e8-9950-d243449dca4e-c0m1-5",
    "resource" : {
      "resourceType" : "Procedure",
      "id" : "41ed1311-dab9-42e8-9950-d243449dca4e-c0m1-5",
      "meta" : {
        "lastUpdated" : "2026-11-09T11:07:34.335-03:00",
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
          "code" : "0205020186"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "88080331120"
        }
      },
      "performedDateTime" : "2026-09-08T00:00:00-03:00",
      "performer" : [{
        "function" : {
          "coding" : [{
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCBO",
            "code" : "225250"
          }]
        },
        "actor" : {
          "identifier" : {
            "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRProfissional-1.0",
            "value" : "709807077119999"
          }
        }
      }]
    }
  }]
}

```
