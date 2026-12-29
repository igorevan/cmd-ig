This markdown file is for AI - see llms.txt

# Bundle 1 de exemplo do CMD (Identificado) - Guia de Implementação do Conjunto Mínimo de Dados (CMD) da RNDS v1.0.0

## Exemplo Bundle: Bundle 1 de exemplo do CMD (Identificado)



## Resource Content

```json
{
  "resourceType" : "Bundle",
  "id" : "Example-CMD-01-identificado",
  "identifier" : {
    "system" : "http://www.saude.gov.br/fhir/r4/NamingSystem/BRRNDS-4457",
    "value" : "a80dc299-06c6-4618-8e75-1380d3fda67a"
  },
  "type" : "document",
  "timestamp" : "2024-05-16T10:34:21.801-03:00",
  "entry" : [{
    "fullUrl" : "urn:uuid:9368ab34-e18e-4e49-8e63-5e3a8d803b4d",
    "resource" : {
      "resourceType" : "Composition",
      "meta" : {
        "lastUpdated" : "2024-05-16T10:34:21.801-03:00",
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
          "code" : "05"
        }]
      }],
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "06587682049"
        }
      },
      "date" : "2024-05-16",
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
            "value" : "58326664880"
          }
        }
      }],
      "section" : [{
        "entry" : [{
          "reference" : "urn:uuid:176838c4-334b-49e9-bf90-12ef54d17c8e"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:3521cb02-f2a9-472a-975c-0c0583b3017a"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:5b7bb66a-c1df-4fa6-a1c0-89474527ff75"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:f79b9ff7-5144-49db-9cab-7bf0df379102"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:82275aae-8e7c-483f-988d-f622ed202ab1"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:8557ab99-b5fc-4589-9c46-176083bbc233"
        }]
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:176838c4-334b-49e9-bf90-12ef54d17c8e",
    "resource" : {
      "resourceType" : "Encounter",
      "meta" : {
        "lastUpdated" : "2024-05-16T10:34:21.801-03:00",
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRContatoAssistencial-1.0"]
      },
      "status" : "finished",
      "class" : {
        "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRModalidadeAssistencial",
        "code" : "05"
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
          "value" : "06587682049"
        }
      },
      "participant" : [{
        "extension" : [{
          "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BROcupacao-1.0",
          "valueCodeableConcept" : {
            "coding" : [{
              "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCBO",
              "code" : "225125"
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
            "value" : "700501178672654"
          }
        }
      }],
      "period" : {
        "start" : "2023-05-22T00:00:00-03:00",
        "end" : "2023-05-23T00:00:00-03:00"
      },
      "diagnosis" : [{
        "condition" : {
          "reference" : "urn:uuid:3521cb02-f2a9-472a-975c-0c0583b3017a"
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
                "code" : "06"
              }]
            }
          }],
          "reference" : "urn:uuid:5b7bb66a-c1df-4fa6-a1c0-89474527ff75"
        }
      }],
      "hospitalization" : {
        "admitSource" : {
          "coding" : [{
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRProcedencia",
            "code" : "09"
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
    "fullUrl" : "urn:uuid:3521cb02-f2a9-472a-975c-0c0583b3017a",
    "resource" : {
      "resourceType" : "Condition",
      "meta" : {
        "lastUpdated" : "2024-05-16T10:34:21.802-03:00",
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRProblemaDiagnostico"]
      },
      "code" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCID10",
          "version" : "202305",
          "code" : "N162"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "06587682049"
        }
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:5b7bb66a-c1df-4fa6-a1c0-89474527ff75",
    "resource" : {
      "resourceType" : "Procedure",
      "meta" : {
        "lastUpdated" : "2024-05-16T10:34:21.802-03:00",
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRProcedimentoRealizado-1.0"]
      },
      "extension" : [{
        "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRQuantidade-1.0",
        "valuePositiveInt" : 1
      }],
      "identifier" : [{
        "type" : {
          "coding" : [{
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRTipoIdentificador",
            "code" : "AUTH"
          }]
        },
        "value" : "123467-M-01-02-987654-1234563-9"
      }],
      "status" : "completed",
      "code" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRTabelaSUS",
          "code" : "0702100030"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "06587682049"
        }
      },
      "performedDateTime" : "2023-05-22T00:00:00-03:00",
      "performer" : [{
        "function" : {
          "coding" : [{
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCBO",
            "code" : "225125"
          }]
        },
        "actor" : {
          "identifier" : {
            "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRProfissional-1.0",
            "value" : "700501178672654"
          }
        }
      }],
      "focalDevice" : [{
        "manipulated" : {
          "reference" : "urn:uuid:006ccadb-8e6f-498c-989f-bb2e7d1c9dff"
        }
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:006ccadb-8e6f-498c-989f-bb2e7d1c9dff",
    "resource" : {
      "resourceType" : "Device",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BROrtesesProtesesMateriais"]
      },
      "identifier" : [{
        "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRTabelaSUS",
        "value" : "0702100030"
      }],
      "lotNumber" : "2025C09M21D",
      "patient" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "06587682049"
        }
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:f79b9ff7-5144-49db-9cab-7bf0df379102",
    "resource" : {
      "resourceType" : "SupplyDelivery",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BREntregaSuprimentos"]
      },
      "identifier" : [{
        "system" : "http://www.saude.gov.br/fhir/r4/NamingSystem/BRNotaFiscal",
        "value" : "52625345675"
      }],
      "patient" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "06587682049"
        }
      },
      "suppliedItem" : {
        "itemReference" : {
          "reference" : "urn:uuid:006ccadb-8e6f-498c-989f-bb2e7d1c9dff",
          "type" : "Device"
        }
      },
      "supplier" : {
        "identifier" : {
          "system" : "https://saude.gov.br/fhir/sid/cnpj",
          "value" : "00026323000154"
        }
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:82275aae-8e7c-483f-988d-f622ed202ab1",
    "resource" : {
      "resourceType" : "Procedure",
      "meta" : {
        "lastUpdated" : "2024-05-16T10:34:21.802-03:00",
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRProcedimentoRealizado-1.0"]
      },
      "extension" : [{
        "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRQuantidade-1.0",
        "valuePositiveInt" : 1
      }],
      "identifier" : [{
        "type" : {
          "coding" : [{
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRTipoIdentificador",
            "code" : "AUTH"
          }]
        },
        "value" : "765431-E-10-20-345678-1987654-3"
      }],
      "status" : "completed",
      "code" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRTabelaSUS",
          "code" : "0702100056"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "06587682049"
        }
      },
      "performedDateTime" : "2023-05-22T00:00:00-03:00",
      "performer" : [{
        "function" : {
          "coding" : [{
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCBO",
            "code" : "225125"
          }]
        },
        "actor" : {
          "identifier" : {
            "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRProfissional-1.0",
            "value" : "700501178672654"
          }
        }
      }],
      "focalDevice" : [{
        "manipulated" : {
          "reference" : "urn:uuid:99d5aba6-6af5-4ca9-907b-4e881c745fa2"
        }
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:99d5aba6-6af5-4ca9-907b-4e881c745fa2",
    "resource" : {
      "resourceType" : "Device",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BROrtesesProtesesMateriais"]
      },
      "identifier" : [{
        "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRTabelaSUS",
        "value" : "0702100056"
      }],
      "lotNumber" : "2025C09M21D",
      "patient" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "06587682049"
        }
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:8557ab99-b5fc-4589-9c46-176083bbc233",
    "resource" : {
      "resourceType" : "SupplyDelivery",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BREntregaSuprimentos"]
      },
      "identifier" : [{
        "system" : "http://www.saude.gov.br/fhir/r4/NamingSystem/BRNotaFiscal",
        "value" : "52625345675"
      }],
      "patient" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "06587682049"
        }
      },
      "suppliedItem" : {
        "itemReference" : {
          "reference" : "urn:uuid:99d5aba6-6af5-4ca9-907b-4e881c745fa2",
          "type" : "Device"
        }
      },
      "supplier" : {
        "identifier" : {
          "system" : "https://saude.gov.br/fhir/sid/cnpj",
          "value" : "00026323000154"
        }
      }
    }
  }]
}

```
