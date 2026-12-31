# Awesome HealthTech Engineering

Kuratierte Ressourcenliste für klinische Interoperabilität, Systemarchitektur und Software-Engineering im Gesundheitswesen.

_Letzte inhaltliche Kuratierung: Dezember 2026_

## Inhaltsverzeichnis

- [Standards & Spezifikationen](#standards--spezifikationen)
  - [Deutschland & Europa](#deutschland--europa-mii-kbv-gematik)
- [Open Source Tooling](#open-source-tooling)
- [Conformance Testing & Compliance](#conformance-testing--compliance)
- [Clinical Decision Support & Analytics](#clinical-decision-support--analytics)
- [Cloud Health Data Services](#cloud-health-data-services)
- [Security & Identity](#security--identity)
- [Resilience & System-Architektur](#resilience--system-architektur)
- [Regulierung & Compliance](#regulierung--compliance)
- [Community & Austausch](#community--austausch)
- [Learning Resources](#learning-resources)

## Standards & Spezifikationen

- [FHIR (HL7)](https://hl7.org/fhir/) — Standard für klinischen Datenaustausch (R4 weit verbreitet; R5 aktuelle veröffentlichte Version laut HL7-Versionshistorie; R4B vorhanden)
- [DICOM PS3.x (NEMA)](https://www.dicomstandard.org/) — Mehrteiliger Bildgebungs-Standard (aktuelle PS3.x-Fassung)
- [HL7 v2](https://www.hl7.org/implement/standards/product_brief.cfm?product_id=185) — Legacy-Nachrichtenformat, weiterhin dominant im Klinik-Alltag
- [IHE Integration Profiles](https://www.ihe.net/resources/technical_frameworks/) — Profile für geräteübergreifende Workflows
- [SNOMED CT](https://www.snomed.org/) — Klinische Terminologie
- [LOINC](https://loinc.org/) — Labordaten-Codierung
- [ICD-11 (WHO)](https://icd.who.int/) — Diagnoseklassifikation
- [GS1 Healthcare GTIN](https://www.gs1.org/healthcare) — Medizinprodukte-Identifikation

### Deutschland & Europa (MII, KBV, gematik)

- [HL7 Deutschland (FHIR DE)](https://hl7.de/) — Deutsche HL7/FHIR-Community und Basisprofile
- [Medizininformatik-Initiative (MII)](https://www.medizininformatik-initiative.de/de) — Nationale Initiative für klinische Forschungsdaten/Interoperabilität
- [MII Kerndatensatz / FHIR-Module (GitHub)](https://github.com/medizininformatik-initiative) — Offizielle MII-FHIR-Profile und Implementierungsartefakte
- [gematik (GitHub)](https://github.com/gematik) — Offizielle Spezifikationen/Referenzartefakte (u. a. ePA, TI, E-Rezept-Umfeld)
- [International Patient Summary (HL7 IPS)](https://hl7.org/fhir/uv/ips/) — FHIR-Implementation-Guide für internationale Patientensummaries

## Open Source Tooling

### DICOM

- [dcm4chee](https://github.com/dcm4che/dcm4chee-arc-light) — Enterprise PACS Archive (Java, J2EE)
- [Orthanc](https://www.orthanc-server.com/) — Leichtgewichtiger DICOM-Server (C++, REST-API)
- [pydicom](https://github.com/pydicom/pydicom) — Pure-Python DICOM-Bibliothek
- [fo-dicom](https://github.com/fo-dicom/fo-dicom) — .NET DICOM-Bibliothek
- [DCMTK](https://dicom.offis.de/dcmtk.php.en) — C++ DICOM-Toolkit (Referenzimplementierung)
- [OHIF Viewer](https://github.com/OHIF/Viewers) — Zero-footprint DICOM-Viewer (Web)
- [Cornerstone3D](https://github.com/cornerstonejs/cornerstone3D) — 3D-Rendering medizinischer Bilder im Browser
- [dicomweb-server (Microsoft)](https://github.com/microsoft/dicom-server) — DICOMweb-konformer Server für Azure

### FHIR Server & Plattformen

- [HAPI FHIR](https://hapifhir.io/) — Java FHIR Server + Client (Referenz)
- [Medplum](https://github.com/medplum/medplum) — FHIR CDR mit React SDK, Auth und gehosteter Option
- [LinuxForHealth FHIR Server](https://github.com/LinuxForHealth/FHIR) — Cloud-native FHIR Server mit Bulk-Data-Support (IBM-originiert)
- [Aidbox](https://github.com/Aidbox) — FHIR Server + CDR von Health Samurai (PostgreSQL, Subscriptions)
- [b.well FHIR Server (icanbwell)](https://github.com/icanbwell/fhir-server) — MongoDB-basierter FHIR Server (MIT, aktiv)
- [FHIR .NET API](https://github.com/FirelyTeam/firely-net-sdk) — .NET SDK (Firely)
- [SUSHI](https://github.com/FHIR/sushi) — FHIR Shorthand → StructureDefinition Compiler
- [fhirpath.js](https://github.com/HL7/fhirpath.js) — FHIRPath für JavaScript
- [FHIR Validator](https://github.com/hapifhir/org.hl7.fhir.core) — Offizieller FHIR R4 Validator

### FHIR Client SDKs

- [FHIR.js](https://github.com/FHIR/fhir.js) — JavaScript/TypeScript Client (archiviert, historisch)
- [fhirclient (Python)](https://github.com/smart-on-fhir/client-py) — SMART on FHIR Python Client
- [Android FHIR SDK](https://github.com/ohs-foundation/android-fhir) — FHIR SDK für Android / Structured Data Capture (Open Health Stack)
- [FHIR Swift](https://github.com/smart-on-fhir/Swift-FHIR) — iOS / macOS Client

### Interoperabilitäts-Engines

- [Mirth Connect](https://github.com/nextgenhealthcare/connect) — HL7 v2/v3 + FHIR Integration Engine (Java)
- [Apache Camel](https://camel.apache.org/components/next/fhir-component.html) — FHIR-Komponente für Routing
- [OpenHIM](https://openhim.org/) — Open Source Health Information Mediator
- [Microsoft FHIR-Converter](https://github.com/microsoft/FHIR-Converter) — HL7 v2 → FHIR Konvertierung
- [Azure Health Data Services Toolkit](https://github.com/microsoft/azure-health-data-services-toolkit) — Middleware für HL7/FHIR-Ingestion-Pipelines
- [Metriport](https://github.com/metriport) — Universelle API für den Austausch von Gesundheitsdaten
- [hl7apy](https://github.com/crs4/hl7apy) — Python-Bibliothek zum Parsen, Validieren und Erstellen von HL7 v2-Nachrichten

### Semantische Interoperabilität

- [Snowstorm](https://github.com/IHTSDO/snowstorm) — Offizieller SNOMED CT Terminologie-Server (SNOMED International, Elasticsearch-basiert)

### Testdaten

- [Imaging Data Commons (IDC)](https://imaging.datacommons.cancer.gov/) — 50M+ anonymisierte DICOM-Studien (NCI)
- [MIMIC-CXR](https://physionet.org/content/mimic-cxr/2.0.0/) — 377k Röntgenbilder (MIT)
- [Synthea](https://github.com/synthetichealth/synthea) — Synthetische FHIR-Patientendaten
- [FHIR Sample Data (Microsoft)](https://github.com/microsoft/fhir-server-samples) — Beispiel-Ressourcen für Dev/Test (archiviert, historisch)
- [RSNA DICOM Sample Images](https://www.rsna.org/education/ai-resources-and-training/ai-image-challenge) — Radiologische Beispieldatensätze

## Conformance Testing & Compliance

- [Inferno Framework](https://github.com/inferno-framework/inferno-core) — Open-Source-Framework für FHIR-/ONC-Konformitätstests (Apache-2.0)
- [Crucible](https://github.com/fhir-crucible/crucible) — FHIR Server Test-Harness (archiviert, historisch)
- [Touchstone](https://touchstone.aegis.net) — Kommerzielles Konformitätstesting (Referenz)

## Clinical Decision Support & Analytics

- [CQL Engine](https://github.com/cqframework/clinical_quality_language) — Clinical Quality Language Ausführungs-Engine
- [SQL on FHIR v2 (IG)](https://github.com/HL7/sql-on-fhir) — Analytische SQL-Views/Queries auf FHIR-Daten (HL7 IG, Draft/aktiv)
- [cds-hooks](https://github.com/cds-hooks) — Clinical Decision Support Hooks (Spezifikation + Referenz)

## Cloud Health Data Services

- [AWS HealthLake](https://aws.amazon.com/healthlake) — Verwalteter FHIR-Datenspeicher
- [Azure Health Data Services](https://azure.microsoft.com/en-us/products/health-data-services) — Verwalteter FHIR + DICOM + MedTech Service
- [Google Healthcare API](https://cloud.google.com/healthcare-api) — Verwalteter FHIR-, DICOM- und HL7v2-Service
- [fhir-works-on-aws](https://github.com/awslabs/fhir-works-on-aws-deployment) — Historische AWS-FHIR-Server-Referenz (archiviert; für neue Projekte AWS HealthLake prüfen)

## Security & Identity

- [Keycloak](https://github.com/keycloak/keycloak) — Identity & Access Management (SMART on FHIR via Health Samurai Plugin)
- [SMART App Launch (HL7 IG)](https://github.com/HL7/smart-app-launch) — SMART-on-FHIR-Implementation-Guide / App-Launch-Framework (siehe auch hl7.org/fhir/smart-app-launch/)

## Resilience & System-Architektur

- [Resilience4j](https://resilience4j.readme.io/) — Circuit Breaker + Retry für Java (Vorbild für Nicht-Java-Implementierungen)
- [dicom-fhir-resilient-bridge](https://github.com/xxxn3m3s1sxxx/dicom-fhir-resilient-bridge) — DICOM Directory Watcher → FHIR mit Circuit Breaker, Retry-Policy und 162 Tests (Python)
- [Cloud Design Patterns (Azure)](https://learn.microsoft.com/en-us/azure/architecture/patterns/) — Circuit Breaker, Retry, Queue-Based Load Leveling
- [Stoplight Spectral](https://github.com/stoplightio/spectral) — API Style-Guide Linter für FHIR-REST-konforme APIs

## Regulierung & Compliance

- [Medizinprodukteverordnung (MDR) 2017/745](https://eur-lex.europa.eu/eli/reg/2017/745/oj) — EU-Regulierung für medizinische Software
- [IEC 62304](https://www.iso.org/standard/75485.html) — Software-Lebenszyklus für Medizinprodukte
- [HIPAA Security Rule (45 CFR 164)](https://www.hhs.gov/hipaa/for-professionals/security/index.html) — USA: Sicherheitsanforderungen für Patientendaten
- [DSGVO / GDPR Art. 17](https://gdpr-info.eu/art-17-gdpr/) — Recht auf Löschung ("Right to Erasure")
- [BfArM DiGA-Leitfaden](https://www.bfarm.de/DE/Medizinprodukte/Aufgaben/DiGA/_node.html) — Digitale Gesundheitsanwendungen (Deutschland)
- [NIST SP 800-53](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — Security Controls für Informationssysteme

## Community & Austausch

- [FHIR Zulip Chat](https://chat.fhir.org/) — Offizieller HL7-Diskussionskanal (aktivste Community)
- [HL7 Europe](https://www.hl7europe.org/) — Interoperabilitäts-Standardisierung in Europa
- [DICOM Newsgroup](https://groups.google.com/g/comp.protocols.dicom) — Mailingliste (USENET-Ära, aber aktiv)
- [Open Health Informatics](https://discourse.ohie.org/) — Diskussionsforum der OpenHIE-Community
- [/r/healthIT (Reddit)](https://www.reddit.com/r/healthIT/) — HealthIT-Community
- [IHE International Connectathon](https://www.ihe.net/participate/connectathon/) — Jährliches Interoperabilitäts-Test-Event

## Learning Resources

- [FHIR Foundations (HL7)](https://hl7.org/fhir/R4/foundation.html) — Offizielles FHIR-Tutorial
- [DICOM PS3.5 Data Structures](https://dicom.nema.org/medical/dicom/current/output/chtml/part05/PS3.5.html) — DICOM-Datenmodell
- [Coursera: HI-FIVE (Health Informatics)](https://www.coursera.org/specializations/health-informatics) — Einführung in die Medizininformatik (Columbia University)
- [MIT Critical Data](https://criticaldata.mit.edu/) — MIT-Labor für Data Science im Gesundheitswesen (Open-Access-Ressourcen)
- [OHDSI Tutorials](https://www.ohdsi.org/) — Observational Health Data Sciences and Informatics
- [OMOP Common Data Model (OHDSI)](https://github.com/OHDSI/CommonDataModel) — Offizielles OMOP-CDM-Repository (Schema/Versionen)
- [openEHR](https://openehr.org/) — Offene Spezifikationen für klinische Informationsmodelle/Archetypen
- [hl7-v2-samples](https://github.com/AckHarbor/hl7-v2-samples) — Fiktive HL7 v2.5 Beispielnachrichten (ADT, ORM, ORU, ACK AA/AE/AR mit ERR) und FHIR R4 Patient zum Testen von Parsern (Code MIT, Samples/Doku CC BY 4.0)

## Lizenz

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
