# Bundle 4 de exemplo do CMD - Guia de Implementação do Conjunto Mínimo de Dados (CMD) da RNDS v1.0.0

## Exemplo Bundle: Bundle 4 de exemplo do CMD



## Resource Content

```json
{
  "resourceType" : "Bundle",
  "id" : "Example-CMD-04",
  "meta" : {
    "lastUpdated" : "2026-11-03T06:01:44.867-03:00"
  },
  "identifier" : {
    "system" : "http://www.saude.gov.br/fhir/r4/NamingSystem/BRRNDS-4457",
    "value" : "cd8ceab9-18ea-409a-b493-d6b544c1c827"
  },
  "type" : "document",
  "timestamp" : "2026-11-03T06:01:44.867-03:00",
  "entry" : [{
    "fullUrl" : "urn:uuid:612b899a-7797-4891-b04a-ab86630c0640-c0m1",
    "resource" : {
      "resourceType" : "Composition",
      "id" : "612b899a-7797-4891-b04a-ab86630c0640-c0m1",
      "meta" : {
        "lastUpdated" : "2026-11-03T06:01:44.867-03:00",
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
          "value" : "35480072870"
        }
      },
      "date" : "2026-11-03",
      "author" : [{
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BREstabelecimentoSaude-1.0",
          "value" : "8387443"
        }
      }],
      "title" : "Conjunto Mínimo de Dados",
      "attester" : [{
        "mode" : "professional",
        "party" : {
          "identifier" : {
            "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
            "value" : "49389093082"
          }
        }
      }],
      "section" : [{
        "entry" : [{
          "reference" : "Encounter/612b899a-7797-4891-b04a-ab86630c0640-c0m1-1"
        }]
      },
      {
        "entry" : [{
          "reference" : "Condition/612b899a-7797-4891-b04a-ab86630c0640-c0m1-2"
        }]
      },
      {
        "entry" : [{
          "reference" : "Procedure/612b899a-7797-4891-b04a-ab86630c0640-c0m1-5"
        }]
      },
      {
        "entry" : [{
          "reference" : "Procedure/612b899a-7797-4891-b04a-ab86630c0640-c0m1-6"
        }]
      },
      {
        "entry" : [{
          "reference" : "Procedure/612b899a-7797-4891-b04a-ab86630c0640-c0m1-7"
        }]
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:612b899a-7797-4891-b04a-ab86630c0640-c0m1-1",
    "resource" : {
      "resourceType" : "Encounter",
      "id" : "612b899a-7797-4891-b04a-ab86630c0640-c0m1-1",
      "meta" : {
        "lastUpdated" : "2026-11-03T06:01:44.867-03:00",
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
          "value" : "35480072870"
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
            "value" : "706202043918062"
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
            "value" : "706202043918062"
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
            "value" : "706202043918062"
          }
        }
      }],
      "period" : {
        "start" : "2026-08-28T00:00:00-03:00",
        "end" : "2026-08-28T00:00:00-03:00"
      },
      "diagnosis" : [{
        "condition" : {
          "reference" : "Condition/612b899a-7797-4891-b04a-ab86630c0640-c0m1-2"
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
          "reference" : "Condition/612b899a-7797-4891-b04a-ab86630c0640-c0m1-3"
        },
        "use" : {
          "coding" : [{
            "system" : "http://terminology.hl7.org/CodeSystem/diagnosis-role",
            "code" : "AD"
          }]
        },
        "rank" : 2
      },
      {
        "condition" : {
          "reference" : "Condition/612b899a-7797-4891-b04a-ab86630c0640-c0m1-4"
        },
        "use" : {
          "coding" : [{
            "system" : "http://terminology.hl7.org/CodeSystem/diagnosis-role",
            "code" : "AD"
          }]
        },
        "rank" : 2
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
          "reference" : "Procedure/612b899a-7797-4891-b04a-ab86630c0640-c0m1-5"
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
          "reference" : "Procedure/612b899a-7797-4891-b04a-ab86630c0640-c0m1-6"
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
          "reference" : "Procedure/612b899a-7797-4891-b04a-ab86630c0640-c0m1-7"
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
          "value" : "8387443"
        }
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:612b899a-7797-4891-b04a-ab86630c0640-c0m1-2",
    "resource" : {
      "resourceType" : "Condition",
      "id" : "612b899a-7797-4891-b04a-ab86630c0640-c0m1-2",
      "meta" : {
        "lastUpdated" : "2026-11-03T06:01:44.867-03:00",
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRProblemaDiagnostico"]
      },
      "code" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCID10",
          "version" : "202608",
          "code" : "M546"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "35480072870"
        }
      },
      "note" : [{
        "text" : "Dor na coluna torácica"
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:612b899a-7797-4891-b04a-ab86630c0640-c0m1-3",
    "resource" : {
      "resourceType" : "Condition",
      "id" : "612b899a-7797-4891-b04a-ab86630c0640-c0m1-3",
      "meta" : {
        "lastUpdated" : "2026-11-03T06:01:44.867-03:00",
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRProblemaDiagnostico"]
      },
      "code" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCID10",
          "version" : "202608",
          "code" : "R102"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "35480072870"
        }
      },
      "note" : [{
        "text" : "Dor pélvica e perineal"
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:612b899a-7797-4891-b04a-ab86630c0640-c0m1-4",
    "resource" : {
      "resourceType" : "Condition",
      "id" : "612b899a-7797-4891-b04a-ab86630c0640-c0m1-4",
      "meta" : {
        "lastUpdated" : "2026-11-03T06:01:44.867-03:00",
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRProblemaDiagnostico"]
      },
      "code" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCID10",
          "version" : "202608",
          "code" : "R10"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "35480072870"
        }
      },
      "note" : [{
        "text" : "Dor abdominal e pélvica"
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:612b899a-7797-4891-b04a-ab86630c0640-c0m1-5",
    "resource" : {
      "resourceType" : "Procedure",
      "id" : "612b899a-7797-4891-b04a-ab86630c0640-c0m1-5",
      "meta" : {
        "lastUpdated" : "2026-11-03T06:01:44.867-03:00",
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
          "code" : "0206010036"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "35480072870"
        }
      },
      "performedDateTime" : "2026-08-28T00:00:00-03:00",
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
            "value" : "706202043918062"
          }
        }
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:612b899a-7797-4891-b04a-ab86630c0640-c0m1-6",
    "resource" : {
      "resourceType" : "Procedure",
      "id" : "612b899a-7797-4891-b04a-ab86630c0640-c0m1-6",
      "meta" : {
        "lastUpdated" : "2026-11-03T06:01:44.867-03:00",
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
          "code" : "0206030037"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "35480072870"
        }
      },
      "performedDateTime" : "2026-08-28T00:00:00-03:00",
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
            "value" : "706202043918062"
          }
        }
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:612b899a-7797-4891-b04a-ab86630c0640-c0m1-7",
    "resource" : {
      "resourceType" : "Procedure",
      "id" : "612b899a-7797-4891-b04a-ab86630c0640-c0m1-7",
      "meta" : {
        "lastUpdated" : "2026-11-03T06:01:44.867-03:00",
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
          "code" : "0206030010"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "35480072870"
        }
      },
      "performedDateTime" : "2026-08-28T00:00:00-03:00",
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
            "value" : "706202043918062"
          }
        }
      }]
    }
  }]
}

```
