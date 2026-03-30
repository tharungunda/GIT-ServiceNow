# 0001: Information Access Control

## Overview

**Domain:** Identity & Access Management  
**Category:** Identity Management, Authentication and Access Control  
**Capability:** User Access Control  
**Function:** Protect
**Control Version:** `1.0.0`

## Description

Logical access control is appropriately defined, documented, approved, and enforced by the organization. Logical access to system software and information, including access to information in the cloud, is restricted to authorized users. Additional Guidance - a. Systems are configured to: i. control user access to information, databases, and application system functions, in accordance with a defined access control policy that specifies a ""least privileges necessary"" component for privileged user IDs; ii. provide protection from unauthorized access by any utility, operating system software, and malicious software that is capable of overriding or bypassing system or application controls; iii. not compromise other systems with which information resources are shared; b. All systems are designed to interact with a valid authorization database. Appropriate measures are in place in order to make authorization databases reasonably resistant to tampering. c. Account management policy exceptions are generated and reviewed regularly via an Issues management tracking system. d. For IOT devices, the organization ensures that: i. only authorized personnel can configure or change software on sensor node devices; ii. sensor node devices (including card readers) identify and authenticate the gateway node devices to which they are connected; iii. sensor node devices identify and authenticate other sensor node devices (including routing nodes) to which they are connected;. e. Measures are in place to promptly restrict logical access as necessary in response to a cyber security incident (e.g., unauthorized information or application access).

## Enriched Description

Establishes comprehensive logical access controls to protect organizational systems and data through identity-based authorization and least privilege principles. This control ensures that access to systems, applications, databases, APIs, and cloud resources is granted only to authenticated and authorized principals based on business need and role requirements.

**Key Requirements:**
- **Least Privilege Access**: Users and services receive the minimum access necessary to perform job functions
- **Identity-Based Controls**: Access decisions based on verified identity, attributes, and context
- **Cloud Integration**: Consistent access controls across on‑premises, cloud, and hybrid environments
- **API Access Security**: Strong authentication, authorization, and request protection for first‑party and third‑party APIs
- **Incident Response**: Capability to rapidly restrict, revoke, or quarantine access during security incidents

**Modern Implementation:**
- Zero Trust Architecture with continuous verification and explicit trust decisions
- Identity and Access Management (IAM) platforms with centralized policy enforcement
- Attribute‑Based Access Control (ABAC) and claims‑aware decisions at enforcement points
- API gateways and/or service mesh for centralized policy, authentication, mTLS, and traffic control
- Integration with Security Information and Event Management (SIEM) for monitoring and auditability

**API‑Based Access Controls (Detailed):**
- Authentication & Authorization
  - Use OAuth 2.1/OpenID Connect for user‑delegated flows; use service accounts or client credentials for server‑to‑server
  - Enforce mTLS for service‑to‑service calls; prefer SPIFFE/SPIRE identities where feasible
  - Validate JWTs at the edge: issuer, audience, signature (kid/alg allowlist), exp/nbf, scope/claims; rotate JWKS keys
  - Prefer short‑lived, least‑privilege tokens; use Proof‑of‑Possession (DPoP/MTLS‑bound) tokens when supported
- Policy & Scoping
  - Deny‑by‑default; authorize explicitly per method, resource, and environment
  - Apply fine‑grained scopes and claims‑based ABAC for endpoints and data objects
  - Externalize policies (e.g., OPA/rego) for consistent evaluation across gateways and services
- Secrets & Key Management
  - Avoid static API keys; if required, restrict by IP/route/scope, rotate frequently, store in a secrets manager (e.g., Vault/ASM/AKV)
  - Separate credentials by environment and use; enforce automated rotation and revocation workflows
- Request Protection & Input Governance
  - Enforce OpenAPI/JSON Schema validation, strict parsing, and payload size limits at the gateway
  - Apply throttling, rate limiting, and quotas; implement IP allow/deny lists and bot protection via WAF
  - Prevent replay with nonces/timestamps; require idempotency keys for unsafe methods as applicable
  - Redact PII in logs; enforce data minimization and output filtering to prevent sensitive data leakage
- Transport & Integrity
  - Enforce TLS 1.2+ with secure ciphers and HSTS; prefer HTTP/2+ where supported
  - Use HTTP message signing or HMAC signatures for non‑repudiation where appropriate
- Observability & Auditing
  - Emit structured logs with correlation/trace IDs, subject, client_id, scopes, decision, and policy version
  - Integrate distributed tracing; monitor anomalies (scope escalation, token anomalies, excessive 4xx/5xx)
  - Retain audit artifacts per policy; enable near‑real‑time detections in SIEM/SOAR
- Lifecycle Governance
  - Version and deprecate APIs with published timelines; require security review for breaking changes
  - Apply contract testing and API fuzzing (e.g., Schemathesis/ZAP) in CI/CD; block deploys on critical findings
  - Maintain SBOMs for API dependencies; perform periodic threat modeling and control attestations
- External & Third‑Party APIs
  - Enforce outbound allowlists, geo/region constraints, and data boundary controls; apply DLP for sensitive fields
  - Capture and review vendor terms prohibiting model training or retention on customer data without consent; verify deletion attestations
- Emergency & Kill‑Switch Controls
  - Provide token revocation, rapid ACL updates, rule rollbacks, and route isolation at the gateway/mesh layer


## Integrated Requirements

Logical access to application software and information is restricted to authorized users. 

Additional Guidance -
a. Application systems are configured to:
 i. control user access to information, databases and application system functions, in accordance with a defined access control policy; 
 ii. provide protection from unauthorized access by any utility, operating system software, and malicious software that is capable of overriding or bypassing system or application controls; 
 iii. not compromise other systems with which information resources are shared;
b. All systems are designed to interact with a valid authorization database. Appropriate measures are in place in order to make authorization databases reasonably resistant to tampering.
c. For systems subject to PCI requirements, addition, deletion and modification of user IDs, credentials and other identifier objects is restricted to authorized users.
d. The reports for account exceptions are generated and reviewed regularly.

## Authoritative Sources

ISO/IEC 27002: 2013, Payment Card Industry (PCI) Data Security Standard - Version 3.2.1, NIST SP 800-53, Moderate Impact Baseline

## Observables

1. Review and approve logical access to all applications based upon Marriott's policies. 2. Establish user access rights based on least privilege.

---

---

## YAML Notation

```yaml
l_level_control_id: l1-mccf-0001
control_version: 1.0.0
control_name: Information Access Control
control_id: '0001'
source: L2 Control Mappings - MCCF Tab
domain: Identity & Access Management
description: 'Logical access control is appropriately defined, documented, approved,
  and enforced by the organization. Logical access to system software and information,
  including access to information in the cloud, is restricted to authorized users.
  Additional Guidance - a. Systems are configured to: i. control user access to information,
  databases, and application system functions, in accordance with a defined access
  control policy that specifies a ""least privileges necessary"" component for privileged
  user IDs; ii. provide protection from unauthorized access by any utility, operating
  system software, and malicious software that is capable of overriding or bypassing
  system or application controls; iii. not compromise other systems with which information
  resources are shared; b. All systems are designed to interact with a valid authorization
  database. Appropriate measures are in place in order to make authorization databases
  reasonably resistant to tampering. c. Account management policy exceptions are generated
  and reviewed regularly via an Issues management tracking system. d. For IOT devices,
  the organization ensures that: i. only authorized personnel can configure or change
  software on sensor node devices; ii. sensor node devices (including card readers)
  identify and authenticate the gateway node devices to which they are connected;
  iii. sensor node devices identify and authenticate other sensor node devices (including
  routing nodes) to which they are connected;. e. Measures are in place to promptly
  restrict logical access as necessary in response to a cyber security incident (e.g.,
  unauthorized information or application access).'
capability: User Access Control
function: Protect
active: true
mapped_to_argos: false
control_provider: Hybrid
business_capability_name: null
business_application_name: null
entity_type_name: null
entity_type_child_name: null
proposed_weighting: 3.0
nist_800_53_mapping:
- AC-3
- AC-20
- MP-2
notes: null
llsr_levels:
- RED HIGH
- RED MEDIUM
- YELLOW MEDIUM
- YELLOW LOW
nist_csf_function: Protect
nist_csf_category: Identity Management, Authentication and Access Control
risk_statement: Inadequate mechanisms and system configurations for controlling access
  to information resources, application software, system utilities and unattended
  equipment may expose information to unauthorized access and/or potential security
  threats from malicious code or by users overriding system and application controls.
status_progress: Completed
authoritative_sources_summary:
- 'MLPS: GSR.SAB-3, GSR.SCE-4'
- 'NIST 800 53 MODERATE BASELINE REVISION 4: AC-3;AC-20;MP-2'
- 'NIST 800 53 MODERATE BASELINE REVISION5: AC-3;AC-20;MP-2'
- 'PCI DSS: 8.1.2;A3.4.1'
category: Identity Management, Authentication and Access Control
integrated_requirements:
  main_content: Logical access to application software and information is restricted
    to authorized users.
  additional_guidance:
  - section: Application systems configuration
    items:
    - 'Application systems are configured to:'
    - i. control user access to information, databases and application system functions,
      in accordance with a defined access control policy;
    - ii. provide protection from unauthorized access by any utility, operating system
      software, and malicious software that is capable of overriding or bypassing
      system or application controls;
    - iii. not compromise other systems with which information resources are shared;
  - section: All systems are designed to interact with a valid authorization database.
      Appropriate measures are in place in order to make authorization databases reasonably
      resistant to tampering.
    items: []
  - section: For systems subject to PCI requirements, addition, deletion and modification
      of user IDs, credentials and other identifier objects is restricted to authorized
      users.
    items: []
  - section: The reports for account exceptions are generated and reviewed regularly.
    items: []
test_procedures:
- Determine if the access control policy addresses protection from unauthorized access
  that is capable of overriding or bypassing system or application controls. Verify
  that considerations for access control mechanisms are determined through risk assessments.
hlsc:
- All password must be compliance to Marriott Password Policy
- Use Multi-Factor Authentication
- Privileges to sensitive systems must be defined
hlsr:
- Password management systems must be implemented and must cater to defining password
  requirements for different cases such as users, privileged-users, admins, situations
  with and without MFA, password change cycles, etc.
- Multi-factor authentication for Marriott administrators and users (ADM Accounts
  are to be used)
- Multi-factor authentication for Marriott Access to the system itself (Use Two-Step
  verification, Entrust)
- For systems subject to PCI requirements, addition, deletion and modification of
  user IDs, credentials and other identifier objects must be restricted to authorized
  users.
- Access to operating systems must be monitored
llsr:
  main_content: Logical access to application software and information is restricted
    to authorized users.
  additional_guidance:
  - section: Application systems configuration
    items:
    - 'Application systems are configured to:'
    - i. control user access to information, databases and application system functions,
      in accordance with a defined access control policy;
    - ii. provide protection from unauthorized access by any utility, operating system
      software, and malicious software that is capable of overriding or bypassing
      system or application controls;
    - iii. not compromise other systems with which information resources are shared;
  - section: All systems are designed to interact with a valid authorization database.
      Appropriate measures are in place in order to make authorization databases reasonably
      resistant to tampering.
    items: []
  - section: For systems subject to PCI requirements, addition, deletion and modification
      of user IDs, credentials and other identifier objects is restricted to authorized
      users.
    items: []
  - section: The reports for account exceptions are generated and reviewed regularly.
    items: []
it_sec_document_standards:
- IT-SEC-001 Exhibit A
- IT-SEC-006 Identity & Access Management
- IT-SEC-011 Application & Service Accounts
- IT-SEC-012 Access Provisioning
- IT-SEC-018 Servers & Hosting Platforms
- IT-SEC-022 Application Development & Secure Code (In Development)
document_section:
- Section 8.1.2 (IT-SEC-001)
- Section 3, 4.5 (IT-SEC-006)
- Section 4.2 (IT-SEC-012)
- Section 4.1.1, 4.3.4 (IT-SEC-018)
- Section TBD (IT-SEC-022)
additional_metadata:
  ccf_documents_operational_procedures_policies_and_standards_etc: true
  ccf_information_stored_in_other_storage_devices_laptops_usb_cd_rom_etc: true
  ccf_archived_information_tapes_offsite_storage_etc: true
  ccf_commercial_off_the_shelf_applications: true
  ccf_software_as_a_service_saas_applications: true
  ccf_custom_applications_for_internal_use_internally_or_externally_hosted: true
  ccf_custom_internet_facing_applications_internally_or_externally_hosted: true
  ccf_marketing_hr_public_affairs_internal_audit_etc: true
  ccf_legal_regulatory_contractual_related_assets: true
  ccf_fake_the_source_of_data_194: true
  ccf_manipulate_registry_information_203: true
  ccf_schema_poisoning_271: true
  ccf_disable_security_software_578: true
  ccf_manipulating_writeable_configuration_files_75: true
  ccf_infected_software_442: true
  ccf_file_discovery_497: true
  ccf_escaping_virtualization_480: true
  ccf_forceful_browsing_87: true
  ccf_webview_exposure_503: true
  ccf_target_programs_with_elevated_privileges_69: true
enriched_description:
  description: Establishes comprehensive logical access controls to protect organizational
    systems and data through identity-based authorization and least privilege principles.
    This control ensures that access to systems, applications, databases, APIs, and
    cloud resources is granted only to authenticated and authorized principals based
    on business need and role requirements.
  sections:
  - title: key_requirements
    items:
    - 'Least Privilege Access: Users and services receive the minimum access necessary
      to perform job functions'
    - 'Identity-Based Controls: Access decisions based on verified identity, attributes,
      and context'
    - "Cloud Integration: Consistent access controls across on\u2011premises, cloud,\
      \ and hybrid environments"
    - "API Access Security: Strong authentication, authorization, and request protection\
      \ for first\u2011party and third\u2011party APIs"
    - 'Incident Response: Capability to rapidly restrict, revoke, or quarantine access
      during security incidents'
  - title: modern_implementation
    items:
    - Zero Trust Architecture with continuous verification and explicit trust decisions
    - Identity and Access Management (IAM) platforms with centralized policy enforcement
    - "Attribute\u2011Based Access Control (ABAC) and claims\u2011aware decisions\
      \ at enforcement points"
    - API gateways and/or service mesh for centralized policy, authentication, mTLS,
      and traffic control
    - Integration with Security Information and Event Management (SIEM) for monitoring
      and auditability
  - title: "api\u2011based_access_controls_(detailed)"
    items:
    - Authentication & Authorization
    - "Use OAuth 2.1/OpenID Connect for user\u2011delegated flows; use service accounts\
      \ or client credentials for server\u2011to\u2011server"
    - "Enforce mTLS for service\u2011to\u2011service calls; prefer SPIFFE/SPIRE identities\
      \ where feasible"
    - 'Validate JWTs at the edge: issuer, audience, signature (kid/alg allowlist),
      exp/nbf, scope/claims; rotate JWKS keys'
    - "Prefer short\u2011lived, least\u2011privilege tokens; use Proof\u2011of\u2011\
      Possession (DPoP/MTLS\u2011bound) tokens when supported"
    - Policy & Scoping
    - "Deny\u2011by\u2011default; authorize explicitly per method, resource, and environment"
    - "Apply fine\u2011grained scopes and claims\u2011based ABAC for endpoints and\
      \ data objects"
    - Externalize policies (e.g., OPA/rego) for consistent evaluation across gateways
      and services
    - Secrets & Key Management
    - Avoid static API keys; if required, restrict by IP/route/scope, rotate frequently,
      store in a secrets manager (e.g., Vault/ASM/AKV)
    - Separate credentials by environment and use; enforce automated rotation and
      revocation workflows
    - Request Protection & Input Governance
    - Enforce OpenAPI/JSON Schema validation, strict parsing, and payload size limits
      at the gateway
    - Apply throttling, rate limiting, and quotas; implement IP allow/deny lists and
      bot protection via WAF
    - Prevent replay with nonces/timestamps; require idempotency keys for unsafe methods
      as applicable
    - Redact PII in logs; enforce data minimization and output filtering to prevent
      sensitive data leakage
    - Transport & Integrity
    - Enforce TLS 1.2+ with secure ciphers and HSTS; prefer HTTP/2+ where supported
    - "Use HTTP message signing or HMAC signatures for non\u2011repudiation where\
      \ appropriate"
    - Observability & Auditing
    - Emit structured logs with correlation/trace IDs, subject, client_id, scopes,
      decision, and policy version
    - Integrate distributed tracing; monitor anomalies (scope escalation, token anomalies,
      excessive 4xx/5xx)
    - "Retain audit artifacts per policy; enable near\u2011real\u2011time detections\
      \ in SIEM/SOAR"
    - Lifecycle Governance
    - Version and deprecate APIs with published timelines; require security review
      for breaking changes
    - Apply contract testing and API fuzzing (e.g., Schemathesis/ZAP) in CI/CD; block
      deploys on critical findings
    - Maintain SBOMs for API dependencies; perform periodic threat modeling and control
      attestations
    - "External & Third\u2011Party APIs"
    - Enforce outbound allowlists, geo/region constraints, and data boundary controls;
      apply DLP for sensitive fields
    - Capture and review vendor terms prohibiting model training or retention on customer
      data without consent; verify deletion attestations
    - "Emergency & Kill\u2011Switch Controls"
    - Provide token revocation, rapid ACL updates, rule rollbacks, and route isolation
      at the gateway/mesh layer
stride_threats:
  ccf_tampering: true
  ccf_elevation_of_privleges: true
mlps:
- GSR.SAB-3
- GSR.SCE-4
nist_800_53_moderate_baseline_revision_4:
- AC-3
- AC-20
- MP-2
nist_800_53_moderate_baseline_revision_5:
- AC-3
- AC-20
- MP-2
threats_vectors_1:
- Improper access control_x000D_
- Improperly defined policies / procedures / standards_x000D_
- Insecure software / hardware configuration_x000D_
- Insider threat / User action_x000D_
- Social Engineering
attack_patterns:
  ccf_initial_access: true
  ccf_credential_access: true
  ccf_spoofing: true
  ccf_intent_spoof_502: true
  ccf_redirect_access_to_libraries_159: true
  ccf_email_injection_134: true
  ccf_file_content_injection_23: true
  ccf_accessing_functionality_not_properly_constrained_by_acls_1: true
  ccf_exploiting_incorrectly_configured_access_control_security_levels_180: true
  ccf_using_malicious_files_17_1: true
applicable_assets:
  ccf_unauthorized_use_of_device_resources_629: true
mitre_attack_tactics:
  ccf_execution: true
  ccf_persistence: true
  ccf_privilege_escalation: true
  ccf_defense_evasion: true
  ccf_lateral_movement: true
  ccf_collection: true
  ccf_impact: true
ai_property: 1.0
scout: 1.0
pci_dss:
- 8.1.2
- A3.4.1
authoritative_sources: 'PCI-DSS: 8.1.2;A3.4.1, MLPS: GSR.SAB-3,GSR.SCE-4'
created_date: '2025-09-24'
ir_theme: Application and Information Access Control
control_level: Systems
```
