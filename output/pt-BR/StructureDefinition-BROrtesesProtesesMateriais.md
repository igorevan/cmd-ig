This markdown file is for AI - see llms.txt

# Órteses, Próteses e Materiais - Guia de Implementação do Conjunto Mínimo de Dados (CMD) da RNDS v1.0.0

## Perfil de recurso: Órteses, Próteses e Materiais 

**Usos:**

* Refere a este Perfil: [Entrega de Suprimentos](StructureDefinition-BREntregaSuprimentos.md) and [Procedimento Realizado](StructureDefinition-BRProcedimentoRealizado-1.0.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/br.gov.saude.cmd.fhir|current/StructureDefinition/StructureDefinition-BROrtesesProtesesMateriais.json)

### Visões formais do conteúdo do perfil

 [Descrição de perfis, diferenciais, instantâneos e suas representações](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabela de elementos-chave](#tabs-key) 
*  [Tabela diferencial](#tabs-diff) 
*  [Tabela de instantâneos](#tabs-snap) 
*  [Estatísticas/Referências](#tabs-summ) 
*  [Todas](#tabs-all) 

#### Terminologia Ligações

#### Restrições

Esta estrutura deriva de [Device](http://hl7.org/fhir/R4/device.html) 

#### Terminologia Ligações (Diferencial)

#### Terminologia Ligações

#### Restrições

Esta estrutura deriva de [Device](http://hl7.org/fhir/R4/device.html) 

 **Visão de Elementos-Chave** 

#### Terminologia Ligações

#### Restrições

 **Visão Diferencial** 

Esta estrutura deriva de [Device](http://hl7.org/fhir/R4/device.html) 

#### Terminologia Ligações (Diferencial)

 **Visão CompletaView** 

#### Terminologia Ligações

#### Restrições

Esta estrutura deriva de [Device](http://hl7.org/fhir/R4/device.html) 

 

Outras representações do perfil: [CSV](../StructureDefinition-BROrtesesProtesesMateriais.csv), [Excel](../StructureDefinition-BROrtesesProtesesMateriais.xlsx), [Schematron](../StructureDefinition-BROrtesesProtesesMateriais.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "BROrtesesProtesesMateriais",
  "meta" : {
    "lastUpdated" : "2026-09-23T09:57:15-03:00"
  },
  "language" : "pt-BR",
  "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BROrtesesProtesesMateriais",
  "version" : "1.0.0",
  "name" : "BROrtesesProtesesMateriais",
  "title" : "Órteses, Próteses e Materiais",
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
  "description" : "A type of a manufactured item that is used in the provision of healthcare without being substantially changed through that activity. The device may be a medical or non-medical device.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "BR"
    }]
  }],
  "purpose" : "Allows institutions to track their devices.",
  "fhirVersion" : "4.0.1",
  "mapping" : [{
    "identity" : "rim",
    "uri" : "http://hl7.org/v3",
    "name" : "RIM Mapping"
  },
  {
    "identity" : "w5",
    "uri" : "http://hl7.org/fhir/fivews",
    "name" : "FiveWs Pattern Mapping"
  },
  {
    "identity" : "udi",
    "uri" : "http://fda.gov/UDI",
    "name" : "UDI Mapping"
  }],
  "kind" : "resource",
  "abstract" : false,
  "type" : "Device",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Device",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Device",
      "path" : "Device"
    },
    {
      "id" : "Device.identifier",
      "path" : "Device.identifier",
      "max" : "1"
    },
    {
      "id" : "Device.identifier.system",
      "path" : "Device.identifier.system",
      "min" : 1,
      "fixedUri" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRTabelaSUS"
    },
    {
      "id" : "Device.identifier.value",
      "path" : "Device.identifier.value",
      "min" : 1,
      "binding" : {
        "strength" : "required",
        "description" : "Classificações Nacionais de Procedimentos",
        "valueSet" : "http://www.saude.gov.br/fhir/r4/ValueSet/BRProcedimentosNacionais-1.0"
      }
    },
    {
      "id" : "Device.lotNumber",
      "path" : "Device.lotNumber",
      "min" : 1
    },
    {
      "id" : "Device.patient",
      "path" : "Device.patient",
      "min" : 1,
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Device.patient.extension",
      "path" : "Device.patient.extension",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "url"
        }],
        "rules" : "open"
      }
    },
    {
      "id" : "Device.patient.extension:unidentifiedPatient",
      "path" : "Device.patient.extension",
      "sliceName" : "unidentifiedPatient",
      "short" : "Dados do Indivíduo Não Identificado",
      "type" : [{
        "code" : "Extension",
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuoNaoIdentificado-1.0"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Device.patient.extension:unidentifiedPatient.extension",
      "path" : "Device.patient.extension.extension",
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
      "id" : "Device.patient.extension:unidentifiedPatient.extension:gender",
      "path" : "Device.patient.extension.extension",
      "sliceName" : "gender",
      "mustSupport" : true
    },
    {
      "id" : "Device.patient.extension:unidentifiedPatient.extension:birthYear",
      "path" : "Device.patient.extension.extension",
      "sliceName" : "birthYear",
      "mustSupport" : true
    },
    {
      "id" : "Device.patient.extension:unidentifiedPatient.extension:reason",
      "path" : "Device.patient.extension.extension",
      "sliceName" : "reason",
      "mustSupport" : true
    },
    {
      "id" : "Device.patient.identifier.system",
      "path" : "Device.patient.identifier.system",
      "min" : 1
    },
    {
      "id" : "Device.patient.identifier.value",
      "path" : "Device.patient.identifier.value",
      "min" : 1
    }]
  }
}

```
