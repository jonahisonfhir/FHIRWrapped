# FHIR Wrapped ✦
**Your health. Your story.**

A patient-facing SMART on FHIR application for the HL7 Break the Code Fall 2026 credential. FHIR Wrapped presents synthetic patient records as an interactive health recap and includes a prototype summary-sharing workflow.

**Deployed application:** https://jonahisonfhir.github.io/FHIRWrapped/  
**Source repository:** https://github.com/jonahisonfhir/FHIRWrapped

> Educational sandbox demonstration only. Do not enter or share real patient information.

## Launch instructions (reviewers)

1. Open [FHIR Wrapped](https://jonahisonfhir.github.io/FHIRWrapped/) in a modern browser.
2. Select **Sign in** (or open [launch.html](https://jonahisonfhir.github.io/FHIRWrapped/launch.html) directly).
3. The app redirects to the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/) using a **standalone patient launch**. Select any synthetic patient from the dropdown and click **Login**. No personal credentials are needed; the simulator supplies the demo sign-in.
4. Review the requested permissions and click **Approve**.
5. The browser returns to [index.html](https://jonahisonfhir.github.io/FHIRWrapped/index.html). Allow the FHIR requests to finish.
6. A successful launch shows the patient's name and the first of seven health recap cards. Use **Next** and **Back** to explore the recap, and expand **View full patient record** to see the returned clinical information.
7. To try the optional sharing feature, select **Create health link**, confirm that the record is synthetic, and open the generated viewer link or scan the QR code on another device (see Requirement 6).
8. Select **Sign out** to clear the app's browser session storage.

No manual launcher registration or additional configuration values are needed for the default sandbox launch. The public configuration is documented below. The sign-in, authorization, return to the deployed app, and display of patient data were tested on December 27, 2026. The optional sharing service has not been verified end to end in this check.

## Requirement 1: Working app and clear purpose

FHIR Wrapped is intended for patients who want a more approachable view of their electronic health records. Instead of requiring patients to interpret raw clinical data, the application organizes available information into a guided visual recap.

The starter SMART patient application was extended with:

- Seven interactive recap cards covering identity, observations, medications, immunizations, conditions, allergies, and a closing card.
- A progress indicator, forward/back navigation, replay, and keyboard navigation.
- A patient-friendly visual design and an expandable record view.
- A prototype patient summary sharing workflow, inherited from the starter and integrated into the recap experience.

## Requirement 2: FHIR data retrieval and use

The app connects to the SMART Health IT R4 sandbox through the SMART JavaScript client library (`fhirclient@3.0.1`). After authorization, `loadSummary(client)` in [index.html](index.html) obtains the patient ID from `client.patient.id`.

| FHIR resource | Request | Use in FHIR Wrapped |
| --- | --- | --- |
| Patient | `client.patient.read()` | Name, date of birth, recorded gender, and calculated age |
| Condition | `Condition?patient={id}&_count=20` | Conditions and other returned health-history entries |
| AllergyIntolerance | `AllergyIntolerance?patient={id}&_count=20` | Allergy and intolerance entries |
| MedicationRequest | `MedicationRequest?patient={id}&_count=20` | Medication orders, not necessarily active medicines |
| Immunization | `Immunization?patient={id}&_count=20` | Returned vaccination records |
| Observation | `Observation?patient={id}&_count=20` | Clinical observations, including supported measurement values and units |

The `search(client, type, patientId)` function uses the authorized client to request each resource type for the selected patient and extracts resources from the returned search Bundle entries. The resources are associated with the same patient through their patient/subject references and the patient-scoped query.

The six requests are made with `Promise.all()` and assembled into a summary object. `showSummary()` displays the detailed lists, and `buildWrapped()` constructs the interactive recap using counts and selected examples from the returned records.

**Relevant code:** [index.html: FHIR retrieval and processing](index.html#L118-L165), [recap construction](index.html#L169-L202).

## Requirement 3: SMART workflow and settings

### Actual configuration

The authorization configuration is in [launch.html](launch.html#L16-L46), and the redirect handling is in [index.html](index.html#L94-L103).

| Setting | Actual implementation and purpose |
| --- | --- |
| Launch type | Standalone patient launch. The app starts from GitHub Pages independently of an EHR. The sandbox supplies the patient context after the demo patient is selected. |
| FHIR base URL (`iss`) | `https://launch.smarthealthit.org/v/r4/sim/` + the Base64URL-encoded simulator options + `/fhir`. The simulator options select patient standalone mode. The SDK uses the FHIR issuer to discover the SMART authorization endpoints. |
| Client ID | `my_web_app`: a public sandbox application identifier, not a client secret or access token. |
| Scopes | `launch/patient openid fhirUser patient/Patient.read patient/AllergyIntolerance.read patient/Condition.read patient/MedicationRequest.read patient/Immunization.read patient/Observation.read` |
| Redirect URI | `index.html`, resolved to `https://jonahisonfhir.github.io/FHIRWrapped/index.html`. This must match the redirect URI accepted by the authorization server; a production deployment would register it with the client. |
| Begin authorization | `FHIR.oauth2.authorize({...})` in launch.html |
| Complete authorization | `FHIR.oauth2.ready()` in index.html, followed by `loadSummary` and `showSummary` |

### Requested scopes

| Scope | Meaning and why requested |
| --- | --- |
| `launch/patient` | Requests the selected patient context so the app can retrieve the correct record. |
| `openid` | Requests OpenID Connect authentication information. |
| `fhirUser` | Requests the authenticated user's FHIR identity in the identity information. |
| `patient/Patient.read` | Read the selected patient's demographics. |
| `patient/AllergyIntolerance.read` | Read allergy and intolerance entries. |
| `patient/Condition.read` | Read conditions and health-history entries. |
| `patient/MedicationRequest.read` | Read medication requests. |
| `patient/Immunization.read` | Read immunization records. |
| `patient/Observation.read` | Read clinical observations and available results. |

These are requested read permissions, not a guarantee of what is granted. The authorization server can grant a narrower scope or deny access. The app does not request write permissions.

### Authorization workflow

1. The browser opens launch.html and the SMART client initiates authorization with the issuer, client ID, requested scopes and redirect URI.
2. The SDK discovers the sandbox authorization configuration and redirects the browser to the authorization server. The observed launch uses the OAuth authorization-code flow with state and PKCE (S256).
3. The synthetic patient is selected and the requested permissions are approved.
4. The authorization server redirects the browser to index.html with an authorization code.
5. `FHIR.oauth2.ready()` handles the authorization response, including the code-to-access-token exchange when needed, and returns the authorized FHIR client. The SDK manages the protocol details and uses the resulting access token for FHIR requests.
6. `loadSummary(client)` reads patient context and requests the selected patient's resources. `showSummary()` then renders the recap and detailed record.

This is a SMART-authorized workflow, not an unauthenticated request to an open FHIR endpoint.

## Requirement 4: Accurate and understandable information

The recap uses plain-language labels and displays counts of returned resources, not diagnoses or clinical recommendations. Observation values include units when supported, medications are identified as requests rather than confirmed active treatments, and the interface states that the recap is a sandbox record snapshot, not a complete annual history or medical advice.

Missing names, dates of birth and gender are shown as not recorded. Empty sections display **No entries returned**, not **No known allergies** or another assertion of clinical absence. In the sharing document, empty sections are described as having no information available.

Current limitations:

- The search helper converts failed requests into empty arrays; consequently, the app does not yet distinguish a failed or unauthorized search from a successful empty search.
- The searches request a page size of 20 and do not follow pagination links. Counts represent the records returned to the app, not the patient's complete history.
- Recap cards show up to four examples per category. Results with unsupported value types may display only a label.
- Records are not deduplicated or filtered by clinical status or time period. Medication requests are not necessarily active medications, and condition entries are not necessarily active diagnoses.
- The calculated age assumes January 1 or the first of the month when a birth date is partial.

## Requirement 5: Responsible development

- **Synthetic data:** The application is intended exclusively for synthetic records from the SMART Health IT R4 sandbox.
- **Secret protection:** No client secret, password, or access token is hardcoded into the repository. The SMART SDK manages authorization information in the browser; the sign-out control clears session storage. The public client ID identifies the sandbox app and is not a secret. The sharing encryption key and demo-server management token are generated or returned at runtime rather than committed to source code. Avoid showing tokens, authorization codes, management tokens, or sharing keys in recordings or screenshots.
- **Limitations:** This is a read-only educational prototype, not a production EHR, a clinical decision support system, or a complete medical history. It has not undergone production security, accessibility, or conformance validation. It depends on the sandbox, third-party libraries, and optional public sharing/viewer services.

## Requirement 6: Kill the Clipboard (optional feature)

The application includes an experimental patient-facing sharing feature intended to reduce repetitive collection or manual re-entry of health information at intake.

The sandbox does not supply a Patient/$summary operation in this implementation. Instead, `ipsBundle(data)` builds an IPS-style FHIR document Bundle with a Composition and the returned Patient, Condition, AllergyIntolerance, MedicationRequest, Immunization and Observation resources.

When the user selects **Create health link** and confirms the synthetic-data warning, `createHealthLink(data)` uses the JOSE library to encrypt the document (AES-256-GCM) with a randomly generated key. It uploads the encrypted document to the public [SMART Health Link demo API](https://api.vaxx.link), constructs a SMART Health Link with the manifest URL and key, and renders a QR code and viewer URL. The intended recipient can open the link using the [demo viewer](https://viewer.tcpdev.org/) or scan the QR code to retrieve and view the shared summary.

This demonstrates how reusable patient information could help reduce manual intake data entry, rather than requiring patients to retype existing information.

**Implementation and verification status:** Summary creation, encryption, upload, link and QR generation are implemented in the source. The external sharing and recipient-viewer workflow has not been verified end to end in the launch test described above. The document is IPS-style and has not been formally validated against the HL7 IPS profiles. A production implementation would need conformance testing, a trusted hosting service, appropriate access controls, expiry/revocation, privacy review, and a validated recipient workflow. Anyone possessing the generated link can access the shared information; use only synthetic data.

**Relevant code:** [Sharing and QR creation](index.html#L220-L277), [Summary document construction](index.html#L279-L328).

## Project files

| File | Purpose |
| --- | --- |
| `index.html` | App homepage, redirect handler, FHIR requests, interactive recap, record view, and sharing feature |
| `launch.html` | SMART standalone launch configuration and authorization initiation |
| `health.html` | Static hosting health check |
| `.nojekyll` | Enables serving static files as-is via GitHub Pages |
| `README.md` | Reviewer launch instructions and credential documentation |

## References

- [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)
- [HL7 FHIR R4](https://hl7.org/fhir/R4/)
- [SMART Health IT Launcher](https://launch.smarthealthit.org/)
- [HL7 International Patient Summary](https://hl7.org/fhir/uv/ips/)
- [HL7 SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)
