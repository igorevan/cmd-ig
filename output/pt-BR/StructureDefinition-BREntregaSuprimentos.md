This markdown file is for AI - see llms.txt

# Entrega de Suprimentos - Guia de Implementação do Conjunto Mínimo de Dados (CMD) da RNDS v1.0.0

## Perfil de recurso: Entrega de Suprimentos 

**Usos:**

* Refere a este Perfil: [Conjunto Mínimo de Dados (CMD)](StructureDefinition-BRConjuntoMinimoDados-1.1.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/br.gov.saude.cmd.fhir|current/StructureDefinition/StructureDefinition-BREntregaSuprimentos.json)

### Visões formais do conteúdo do perfil

 [Descrição de perfis, diferenciais, instantâneos e suas representações](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabela de elementos-chave](#tabs-key) 
*  [Tabela diferencial](#tabs-diff) 
*  [Tabela de instantâneos](#tabs-snap) 
*  [Estatísticas/Referências](#tabs-summ) 
*  [Todas](#tabs-all) 

#### Terminologia Ligações

#### Restrições

Esta estrutura deriva de [SupplyDelivery](http://hl7.org/fhir/R4/supplydelivery.html) 

#### Terminologia Ligações (Diferencial)

#### Terminologia Ligações

#### Restrições

Esta estrutura deriva de [SupplyDelivery](http://hl7.org/fhir/R4/supplydelivery.html) 

 **Visão de Elementos-Chave** 

#### Terminologia Ligações

#### Restrições

 **Visão Diferencial** 

Esta estrutura deriva de [SupplyDelivery](http://hl7.org/fhir/R4/supplydelivery.html) 

#### Terminologia Ligações (Diferencial)

 **Visão CompletaView** 

#### Terminologia Ligações

#### Restrições

Esta estrutura deriva de [SupplyDelivery](http://hl7.org/fhir/R4/supplydelivery.html) 

 

Outras representações do perfil: [CSV](../StructureDefinition-BREntregaSuprimentos.csv), [Excel](../StructureDefinition-BREntregaSuprimentos.xlsx), [Schematron](../StructureDefinition-BREntregaSuprimentos.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "BREntregaSuprimentos",
  "meta" : {
    "lastUpdated" : "2026-09-23T09:57:15-03:00"
  },
  "language" : "pt-BR",
  "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BREntregaSuprimentos",
  "version" : "1.0.0",
  "name" : "BREntregaSuprimentos",
  "title" : "Entrega de Suprimentos",
  "status" : "active",
  "experimental" : false,
  "date" : "2025-09-21T00:00:00-03:00",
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
  "description" : "Record of delivery of what is supplied.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "BR"
    }]
  }],
  "fhirVersion" : "4.0.1",
  "mapping" : [{
    "identity" : "workflow",
    "uri" : "http://hl7.org/fhir/workflow",
    "name" : "Workflow Pattern"
  },
  {
    "identity" : "rim",
    "uri" : "http://hl7.org/v3",
    "name" : "RIM Mapping"
  },
  {
    "identity" : "v2",
    "uri" : "http://hl7.org/v2",
    "name" : "HL7 v2 Mapping"
  },
  {
    "identity" : "w5",
    "uri" : "http://hl7.org/fhir/fivews",
    "name" : "FiveWs Pattern Mapping"
  }],
  "kind" : "resource",
  "abstract" : false,
  "type" : "SupplyDelivery",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/SupplyDelivery",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "SupplyDelivery",
      "path" : "SupplyDelivery"
    },
    {
      "id" : "SupplyDelivery.identifier",
      "path" : "SupplyDelivery.identifier",
      "min" : 1,
      "max" : "1"
    },
    {
      "id" : "SupplyDelivery.identifier.system",
      "path" : "SupplyDelivery.identifier.system",
      "min" : 1,
      "fixedUri" : "http://www.saude.gov.br/fhir/r4/NamingSystem/BRNotaFiscal"
    },
    {
      "id" : "SupplyDelivery.identifier.value",
      "path" : "SupplyDelivery.identifier.value",
      "min" : 1
    },
    {
      "id" : "SupplyDelivery.patient",
      "path" : "SupplyDelivery.patient",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "SupplyDelivery.patient.extension",
      "path" : "SupplyDelivery.patient.extension",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "url"
        }],
        "rules" : "open"
      }
    },
    {
      "id" : "SupplyDelivery.patient.extension:unidentifiedPatient",
      "path" : "SupplyDelivery.patient.extension",
      "sliceName" : "unidentifiedPatient",
      "short" : "Dados do Indivíduo Não Identificado",
      "type" : [{
        "code" : "Extension",
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuoNaoIdentificado-1.0"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "SupplyDelivery.patient.extension:unidentifiedPatient.extension",
      "path" : "SupplyDelivery.patient.extension.extension",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "url"
        }],
        "rules" : "open"
      },
      "min" : 3
    },
    {
      "id" : "SupplyDelivery.patient.extension:unidentifiedPatient.extension:gender",
      "path" : "SupplyDelivery.patient.extension.extension",
      "sliceName" : "gender",
      "mustSupport" : true
    },
    {
      "id" : "SupplyDelivery.patient.extension:unidentifiedPatient.extension:birthYear",
      "path" : "SupplyDelivery.patient.extension.extension",
      "sliceName" : "birthYear",
      "mustSupport" : true
    },
    {
      "id" : "SupplyDelivery.patient.extension:unidentifiedPatient.extension:reason",
      "path" : "SupplyDelivery.patient.extension.extension",
      "sliceName" : "reason",
      "mustSupport" : true
    },
    {
      "id" : "SupplyDelivery.patient.identifier.system",
      "path" : "SupplyDelivery.patient.identifier.system",
      "min" : 1
    },
    {
      "id" : "SupplyDelivery.patient.identifier.value",
      "path" : "SupplyDelivery.patient.identifier.value",
      "min" : 1
    },
    {
      "id" : "SupplyDelivery.suppliedItem",
      "path" : "SupplyDelivery.suppliedItem",
      "min" : 1
    },
    {
      "id" : "SupplyDelivery.suppliedItem.item[x]",
      "path" : "SupplyDelivery.suppliedItem.item[x]",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BROrtesesProtesesMateriais"]
      }]
    },
    {
      "id" : "SupplyDelivery.supplier",
      "path" : "SupplyDelivery.supplier",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRPessoaJuridicaProfissionalLiberal-1.0"]
      }]
    },
    {
      "id" : "SupplyDelivery.supplier.identifier",
      "path" : "SupplyDelivery.supplier.identifier",
      "min" : 1,
      "max" : "1"
    },
    {
      "id" : "SupplyDelivery.supplier.identifier.system",
      "path" : "SupplyDelivery.supplier.identifier.system",
      "min" : 1,
      "fixedUri" : "https://saude.gov.br/fhir/sid/cnpj"
    },
    {
      "id" : "SupplyDelivery.supplier.identifier.value",
      "path" : "SupplyDelivery.supplier.identifier.value",
      "min" : 1,
      "binding" : {
        "strength" : "required",
        "description" : "Fornecedores de OPM",
        "valueSet" : "http://www.saude.gov.br/fhir/r4/ValueSet/FornecedoresOPM"
      }
    }]
  }
}

```
