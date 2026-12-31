# Link Check — awesome-healthtech-engineering README (main, 6abe676f)

Stand: 2026-12-31 (read-only, HTTP HEAD mit GET-Fallback, Timeout 15s, User-Agent pm1-linkcheck/1.0; parallel max 6)

## Zusammenfassung
- Total: 76 | OK: 65 | Redirect: 8 | Fehler/auffaellig: 11

## Auffaellige Links

| Status | Name | URL | Final/Note |
|---:|---|---|---|
| 403 | GS1 Healthcare GTIN | https://www.gs1.org/healthcare |  HEAD 403 then GET fail HTTP Error 403: Forbidden (vermutlich Bot-Schutz/403) |
| 404 | b.well FHIR Server | https://github.com/b-well-io/fhir-server |  HTTP Error 404: Not Found (404) |
| 404 | Inferno | https://github.com/inferno-community/inferno |  HTTP Error 404: Not Found (404) |
| 503 | Azure Health Data Services | https://azure.microsoft.com/en-us/products/health-data-services |  HTTP Error 503: Service Unavailable (503 transient?) |
| 404 | fhir-works-on-aws | https://github.com/awslabs/fhir-works-on-aws |  HTTP Error 404: Not Found (404) |
| 404 | SMART on FHIR IG | https://github.com/HL7/smart-on-fhir-ig |  HTTP Error 404: Not Found (404) |
| 403 | IEC 62304 | https://www.iso.org/standard/75485.html |  HEAD 403 then GET fail HTTP Error 403: Forbidden (vermutlich Bot-Schutz/403) |
| 403 | HIPAA Security Rule (45 CFR 164) | https://www.hhs.gov/hipaa/for-professionals/security/index.html |  HEAD 403 then GET fail HTTP Error 403: Forbidden (vermutlich Bot-Schutz/403) |
| None | BfArM DiGA-Leitfaden | https://www.bfarm.de/DE/Medizinprodukte/Aufgaben/DiGA/_node.html |  <urlopen error [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1081)> (SSL-Verify lokal fehlgeschlagen; manuell pruefen) |
| 300 | FHIR Foundations (HL7) | https://hl7.org/fhir/R4/foundation.html |  HTTP Error 300: Multiple Choices (300 Multiple Choices) |
| 404 | MIT Critical Data Book | https://criticaldata.mit.edu/book/ | https://criticaldata.mit.edu/book HTTP Error 404: Not Found (404) |

## Redirects (OK)

| Name | URL | Final |
|---|---|---|
| ICD-11 (WHO) | https://icd.who.int/ | https://icd.who.int/en/ |
| DCMTK | https://dicom.offis.de/dcmtk.php.en | https://dicom.offis.de/challenge?next=%2Fen%2Fdcmtk%2F |
| Android FHIR SDK | https://github.com/google/android-fhir | https://github.com/ohs-foundation/android-fhir |
| Imaging Data Commons (IDC) | https://imaging.datacommons.cancer.gov/ | https://portal.imaging.datacommons.cancer.gov/ |
| RSNA DICOM Sample Images | https://www.rsna.org/education/ai-resources-and-training/ai-image-challenge | https://www.rsna.org/artificial-intelligence/ai-image-challenge |
| AWS HealthLake | https://aws.amazon.com/healthlake | https://aws.amazon.com/healthlake/ |
| NIST SP 800-53 | https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final | https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final |
| IHE International Connectathon | https://www.ihe.net/participate/connectathon/ | https://www.ihe.net/testing/connectathon/ |

## GitHub-Repo-Checks (33 Repos aus README)

| Repo (Input) | Status | archived | license | pushed_at | Hinweis |
|---|---|---:|---|---|---|
| dcm4chee (dcm4che/dcm4chee-arc-light) | OK | False | None | 2026-12-31T11:56:49Z |  |
| pydicom (pydicom/pydicom) | OK | False | NOASSERTION | 2026-12-18T21:16:14Z |  |
| fo-dicom (fo-dicom/fo-dicom) | OK | False | NOASSERTION | 2026-12-31T09:30:00Z |  |
| OHIF Viewer (OHIF/Viewers) | OK | False | MIT | 2026-12-29T18:19:35Z |  |
| Cornerstone3D (cornerstonejs/cornerstone3D) | OK | False | MIT | 2026-12-28T21:14:56Z |  |
| dicomweb-server (Microsoft) (microsoft/dicom-server) | OK | False | MIT | 2026-12-09T13:55:02Z |  |
| Medplum (medplum/medplum) | OK | False | Apache-2.0 | 2026-12-31T05:47:01Z |  |
| LinuxForHealth FHIR Server (LinuxForHealth/FHIR) | OK | False | Apache-2.0 | 2024-04-18T14:50:56Z |  |
| b-well-io/fhir-server | NOT FOUND/ERROR | - | - | - | gh: Not Found (HTTP 404) |
| FHIR .NET API (FirelyTeam/firely-net-sdk) | OK | False | NOASSERTION | 2026-12-30T12:03:12Z |  |
| SUSHI (FHIR/sushi) | OK | False | Apache-2.0 | 2026-12-30T23:04:27Z |  |
| fhirpath.js (HL7/fhirpath.js) | OK | False | NOASSERTION | 2026-12-17T20:30:16Z |  |
| FHIR Validator (hapifhir/org.hl7.fhir.core) | OK | False | Apache-2.0 | 2026-12-30T18:32:20Z |  |
| FHIR.js (FHIR/fhir.js) | OK | True | None | 2023-06-06T06:53:41Z | ARCHIVED |
| fhirclient (Python) (smart-on-fhir/client-py) | OK | False | NOASSERTION | 2026-12-03T16:02:11Z |  |
| Android FHIR SDK (ohs-foundation/android-fhir) | OK | False | Apache-2.0 | 2026-03-25T19:37:09Z | rename-> https://github.com/ohs-foundation/android-fhir |
| FHIR Swift (smart-on-fhir/Swift-FHIR) | OK | False | NOASSERTION | 2021-03-19T22:51:30Z |  |
| Mirth Connect (nextgenhealthcare/connect) | OK | False | NOASSERTION | 2026-09-17T13:53:42Z |  |
| Microsoft FHIR-Converter (microsoft/FHIR-Converter) | OK | False | MIT | 2026-12-22T22:18:46Z |  |
| Azure Health Data Services Toolkit (microsoft/azure-health-data-services-toolkit) | OK | False | MIT | 2026-09-16T21:29:53Z |  |
| hl7apy (crs4/hl7apy) | OK | False | MIT | 2026-12-11T10:21:48Z |  |
| Snowstorm (IHTSDO/snowstorm) | OK | False | NOASSERTION | 2026-12-10T10:37:06Z |  |
| Synthea (synthetichealth/synthea) | OK | False | Apache-2.0 | 2026-12-28T16:59:48Z |  |
| FHIR Sample Data (Microsoft) (microsoft/fhir-server-samples) | OK | True | MIT | 2022-05-13T20:43:43Z | ARCHIVED |
| inferno-community/inferno | NOT FOUND/ERROR | - | - | - | gh: Not Found (HTTP 404) |
| Crucible (fhir-crucible/crucible) | OK | True | None | 2023-12-29T16:13:53Z | ARCHIVED |
| CQL Engine (cqframework/clinical_quality_language) | OK | False | Apache-2.0 | 2026-12-29T21:58:12Z |  |
| SQL on FHIR v2 (FHIR/sql-on-fhir) | OK | True | None | 2023-09-05T17:29:51Z | ARCHIVED |
| awslabs/fhir-works-on-aws | NOT FOUND/ERROR | - | - | - | gh: Not Found (HTTP 404) |
| Keycloak (keycloak/keycloak) | OK | False | Apache-2.0 | 2026-12-31T05:37:49Z |  |
| HL7/smart-on-fhir-ig | NOT FOUND/ERROR | - | - | - | gh: Not Found (HTTP 404) |
| dicom-fhir-resilient-bridge (xxxn3m3s1sxxx/dicom-fhir-resilient-bridge) | OK | False | MIT | 2026-07-06T11:04:53Z |  |
| Stoplight Spectral (stoplightio/spectral) | OK | False | Apache-2.0 | 2026-12-23T20:36:54Z |  |

## Einordnung / empfohlen

- **404 (echt):** `b-well-io/fhir-server` (rename nach `icanbwell/fhir-server`, aktiv), `inferno-community/inferno` (verschoben zu `inferno-framework/inferno-core`; `onc-healthit/inferno-community` ist archiviert), `awslabs/fhir-works-on-aws` (archiviert/ersetzt; siehe Curation-Evidence), `HL7/smart-on-fhir-ig` (verschoben zu `HL7/smart-app-launch`), `criticaldata.mit.edu/book/` (404; Root-Domain lebt).
- **300:** `hl7.org/fhir/R4/foundation.html` liefert 300 Multiple Choices (Content Negotiation); `https://hl7.org/fhir/R4/` ist 200. Link zielgenauer/pruefen.
- **403/SSL:** ISO/HHS liefern 403 fuer Bot-Check; BfArM scheitert lokal nur mit SSL-Verify (kein belastbarer Dead-Link-Beleg). Nicht blind loeschen.
- **Archiviert:** `FHIR/fhir.js`, `fhir-crucible/crucible` (inferno-framework/crucible aktiv), `FHIR/sql-on-fhir` (zu `FHIR/sql-on-fhir-v2` verschoben/aktiv), `microsoft/fhir-server-samples` (archiviert).