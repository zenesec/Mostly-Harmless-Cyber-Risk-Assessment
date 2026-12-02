# M.H. Ltd. STIG checklist batch

Assessment date: 16 October 2026.

## Contents and use

One combined editable CKL per selected device. Extract this ZIP. First import the XML files in benchmark_xml into STIG Manager's STIG Library, then import the CKLs in checklists into the M.H. Ltd. collection. CKLs require those exact benchmark revisions. Keep reference_only files separate until applicability is decided.

This is a synthetic portfolio dataset, not an executed assessment. Scenario provenance is retained in CKL XML comments and filenames; Finding Details and Comments use short technician notes as requested. Passes, failures and configuration observations are invented; no configuration captures, screenshots, interviews, application source or real scans were supplied. No real command output or evidence file is claimed. Source requirements, checks, fixes and severities are unchanged.

Results are populated for every included rule. Not Reviewed is retained where the scenario does not establish the needed design, implementation or evidence. These records are not represented as completed technical tests. Similar Windows endpoints use a shared baseline, with explicit small variations. This sample does not prove fleet-wide compliance or a statistically representative sample; laptops 001–005 were selected for convenience.

## Scope

- MH-LT-001 | Dell Latitude 5450 | Windows 11 Pro 24H2 | 10.20.10.101 | 545 checks | {'Not_Reviewed': 119, 'NotAFinding': 364, 'Open': 43, 'Not_Applicable': 19}
- MH-LT-002 | Dell Latitude 5450 | Windows 11 Pro 24H2 | 10.20.10.102 | 545 checks | {'Not_Reviewed': 119, 'NotAFinding': 364, 'Open': 43, 'Not_Applicable': 19}
- MH-LT-003 | Dell Latitude 5450 | Windows 11 Pro 24H2 | 10.20.10.103 | 545 checks | {'Not_Reviewed': 119, 'NotAFinding': 363, 'Open': 44, 'Not_Applicable': 19}
- MH-LT-004 | Dell Latitude 5450 | Windows 11 Pro 24H2 | 10.20.10.104 | 545 checks | {'Not_Reviewed': 119, 'NotAFinding': 363, 'Open': 44, 'Not_Applicable': 19}
- MH-LT-005 | Dell Latitude 5450 | Windows 11 Pro 24H2 | 10.20.10.105 | 545 checks | {'Not_Reviewed': 119, 'NotAFinding': 362, 'Open': 45, 'Not_Applicable': 19}
- MH-ADM-01 | Dell Precision 3680 Tower | Windows 11 Pro 24H2 | 10.20.10.11 | 430 checks | {'Not_Reviewed': 128, 'NotAFinding': 261, 'Open': 38, 'Not_Applicable': 3}
- MH-ADM-02 | Dell Precision 3680 Tower | Windows 11 Pro 24H2 | 10.20.10.12 | 430 checks | {'Not_Reviewed': 128, 'NotAFinding': 261, 'Open': 38, 'Not_Applicable': 3}
- MH-FW-01 | Fortinet FortiGate 60F | FortiOS 7.4.5 | 10.20.0.1 | 89 checks | {'NotAFinding': 43, 'Open': 31, 'Not_Reviewed': 13, 'Not_Applicable': 2}
- MH-CSW-01 | Cisco Catalyst C9200L-24P-4G | IOS XE 17.12.4 | 10.20.0.11 | 64 checks | {'Open': 37, 'Not_Reviewed': 7, 'NotAFinding': 14, 'Not_Applicable': 6}
- MH-ASW-02 | Cisco Catalyst C9200L-48P-4G | IOS XE 17.12.4 | 10.20.0.13 | 64 checks | {'Open': 36, 'Not_Reviewed': 7, 'NotAFinding': 14, 'Not_Applicable': 7}
- MH-AP-01 | Ubiquiti UniFi U6 Pro | UniFi AP 6.6.65 | 192.168.1.21 | 99 checks | {'Open': 27, 'Not_Reviewed': 63, 'NotAFinding': 8, 'Not_Applicable': 1}
- MH-APP-01 | Hosting provider General-purpose VM | Ubuntu Server 24.04.1 LTS | 10.40.0.10 | 513 checks | {'NotAFinding': 156, 'Open': 32, 'Not_Reviewed': 318, 'Not_Applicable': 7}
- MH-DB-01 | Hosting provider General-purpose VM | Ubuntu Server 24.04.1 LTS | 10.40.0.20 | 337 checks | {'NotAFinding': 149, 'Open': 25, 'Not_Reviewed': 158, 'Not_Applicable': 5}

## Scenario assumptions and unresolved applicability

- Employee endpoints: Word, Excel, PowerPoint and classic Outlook installed. Access, Project, Publisher, Visio and Lync not installed. This installation subset is a new explicit scenario assumption. Office edition entitlement is not independently verified.
- Windows endpoints: BitLocker encryption with TPM-only unlock; no startup PIN; host firewall and AV enabled; selected logging, ASR and browser policies incomplete. Dedicated administrator endpoints retain unrestricted general browsing and lack full PAW application enforcement. Active Directory infrastructure and domain membership are not invented; AD-specific checks remain for review. Exact Edge build is unknown. Windows build and vendor support require separate verification.
- Firewall: both provided FortiGate NDM and firewall benchmarks included. October package contains no separate VPN benchmark. Relevant VPN traffic-policy rules are included; this is not a complete SSL-VPN assessment. FortiOS feature/CLI support must be confirmed against 7.4.5 before real use.
- Core and ASW-02: NDM and L2S included, based on the prior ASW-01 baseline. Core Root Guard result adjusted for its downstream access links. Routing roles remain unconfirmed; RTR XML is reference_only. No claim that routing has been assessed or that the core is purely Layer 2. ASW-02 follows the Layer 2 access-role assumption.
- AP-01: generic NDM SRG used as a mapping worklist, not a UniFi-specific STIG. Most generic requirements need implementation mapping. Do not use Cisco commands on UniFi. WLAN AP-IG versus AP-NIPR roles are not established by this commercial inventory. Both source packages are in reference_only and are not silently assigned. AP wireless platform/security coverage remains pending role selection.
- Hosted servers: headless Ubuntu VMs, no graphical desktop; restricted service accounts; detailed auditing and monitoring incomplete. Provider MFA effectiveness is not inferred from an SLA commitment. Provider encryption and retention assurances require technical evidence. The MFA gap recorded in ASD concerns a separate privileged application login path, not a claim that Orbit's provider access breaches its SLA.
- NGINX: package includes generic configuration checks and some edition-specific checks. Inventory says Nginx 1.24 and does not establish NGINX Plus. The runtime account is assumed www-data, with nologin shell and locked password. Applicable generic checks are populated; Plus-only/token/PKI requirements remain for review. No product-specific certification is claimed.
- Database: generic Database SRG mapped to PostgreSQL 16.4. SCRAM and hostssl assumed; audit/alerting gaps modelled. No Crunchy Data distribution or product-specific PostgreSQL STIG is asserted. Generic SRG requirements need PostgreSQL-specific procedures; many remain Not Reviewed.
- ASD: covers the application and development processes, not only the Ubuntu host. Basic login/session and cookie observations populated; code review, penetration tests, organizational approvals and most development evidence remain Not Reviewed. No claim that absence of supplied evidence proves a process is absent.
- Backup MH-BKP-01: 10.40.0.30, provider-managed repository, product/version/OS unknown. No fabricated benchmark or empty import file created. Supply product/version, OS and whether it is a host, appliance or managed service to select a checklist. The requested backup assessment remains pending.
- Entra ID, Intune, Defender Endpoint and Network Infrastructure Policy XMLs are provided in reference_only. These tenant/process assessments were not part of the requested device sample. Defender for Business must not be silently treated as the full Defender for Endpoint service. No unsupported vendor or tenant configuration is invented.
- Organization-defined thresholds, government banners/PKI and FIPS validation are not automatically treated as satisfied or Not Applicable. Relevant checks remain for scope/evidence review.
- No new authentication/logging servers, VLANs, public addresses, external integrations or remediation dates are asserted to exist. Remediation comments describe proposed actions.

## Validation

All CKLs were parsed and checked against supplied source XMLs for complete rule inclusion, unique identities, original severity/check/fix text and correct asset metadata. Files use the existing CKL structure. Application import has not been executed here. The JSON manifest includes per-device status totals and SHA-256 hashes. Vulnerability scan severities and STIG CAT levels are separate measures; do not combine their counts as unique risks.
