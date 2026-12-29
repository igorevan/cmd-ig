This markdown file is for AI - see llms.txt

# Abstract - Guia de Implementação do Conjunto Mínimo de Dados (CMD) da RNDS v1.0.0

## Abstract

### Introduction

This Implementation Guide explains how to submit and manage records for Brazil's Minimum Health Care Data Set (*Conjunto Mínimo de Dados da Atenção à Saúde*, CMD) through the [National Health Data Network (RNDS)](https://www.gov.br/saude/pt-br/composicao/seidigi/rnds) using the [HL7 FHIR R4 standard](https://hl7.org/fhir/R4/). It is intended for state, municipal, and Federal District health authorities, healthcare organizations, software developers, and system integrators responsible for connecting local health information systems to the RNDS. 

### Contextualization

The RNDS is the Brazilian Ministry of Health's platform for the secure exchange of health information. The CMD defines a common set of clinical and administrative data for each healthcare encounter in Brazil. It covers public and private facilities, including those outside Brazil's Unified Health System (SUS).

Each CMD record identifies the healthcare facility and the person responsible for the record. It includes the patient's identifier or, if the patient cannot be identified during the encounter, a coded reason for its absence. The record describes the type and urgency of care, admission details, the outcome of the encounter, the problems or diagnoses assessed, and the procedures performed. It also records funding sources and the roles of the professionals who performed the procedures.

The computational model represents each CMD record as a FHIR document Bundle. Its first resource, Composition, references an Encounter for the visit or stay, Condition resources for the problems or diagnoses assessed, and Procedure resources for the procedures performed. When applicable, SupplyDelivery and Device resources document the supply of orthoses, prostheses, and other medical materials used in a procedure.

The guide provides FHIR profiles, terminology bindings, and examples that implementers can use to validate records for both identified and unidentified patients. By giving outpatient and inpatient services a common way to report encounters, the CMD helps reduce fragmentation across information systems. Health authorities can use these data to compare service use across facilities and regions, plan services, and evaluate healthcare delivery.

