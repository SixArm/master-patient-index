# Master Patient Index (MPI) - PostgreSQL 18 Schema

A comprehensive, production-grade Master Patient Index (MPI) database schema for healthcare systems with enterprise-level features including temporal tracking, encryption, HIPAA compliance, and multi-language support.

## Overview

This MPI system provides:
- **Hybrid Patient Matching**: Deterministic (exact ID matching) + Probabilistic (fuzzy matching)
- **Full Temporal Tracking**: Complete history of all patient attributes
- **Soft Merge Linking**: Patient records linked but retained separately (reversible)
- **Encryption & Tokenization**: Column-level encryption for PII, tokenization for analytics
- **HIPAA & GDPR Compliance**: Comprehensive audit trails and consent management
- **Multi-Language Support**: English, Welsh, Spanish, French, Mandarin, Arabic, Russian

## Architecture

### Hybrid Matching Strategy
1. **Deterministic Matching** (exact ID matches): Government IDs, Insurance IDs, MRNs
2. **Probabilistic Matching** (fuzzy algorithms): Name phonetics, DOB, demographics
3. **Auto-linking**: High-confidence matches auto-link above threshold
4. **Manual Review**: Medium-confidence matches require review

### Temporal Data Model
- All patient attributes maintain complete history with `effective_from`, `effective_to`, `is_current`
- Prevents direct updates; requires inserting new versions
- Supports point-in-time queries and full audit trail

### Soft Merge Architecture
- Patient records linked but both retained
- Master-child relationships with hierarchy support
- Reversible (unlink capability)
- Golden record generation from linked records

## Database Structure

### Schemas
- **core**: Patient identity, demographics, contact info
- **audit**: Audit logs and compliance
- **matching**: Patient matching and linking
- **security**: Encryption, tokenization, access control
- **reference**: Reference data, code sets, localization
- **provider**: Healthcare providers, facilities, organizations

### Core Tables
| Table | Description |
|-------|-------------|
| `core.patient` | Master patient record (immutable attributes) |
| `core.patient_name` | Names with temporal tracking |
| `core.patient_demographic` | Demographics with temporal tracking |
| `core.patient_government_id` | Government IDs (encrypted) |
| `core.patient_insurance_id` | Insurance IDs (encrypted) |
| `core.patient_mrn` | Medical record numbers |
| `core.patient_phone` | Phone numbers (temporal) |
| `core.patient_email` | Email addresses (temporal) |
| `core.patient_address` | Postal addresses (temporal) |
| `core.patient_federated_identity` | OAuth/SAML identities |

### Matching & Linking
| Table | Description |
|-------|-------------|
| `matching.algorithm_config` | Matching algorithm configuration |
| `matching.potential_duplicate` | Detected potential duplicates |
| `matching.patient_link` | Patient record links (soft merge) |

### Audit & Compliance
| Table | Description |
|-------|-------------|
| `audit.audit_log` | Comprehensive audit trail |
| `audit.data_access_log` | Patient data access tracking |
| `core.patient_consent` | Patient consent management |
| `core.patient_privacy_preference` | Privacy preferences |

## Installation

### Prerequisites
- PostgreSQL 18
- Extensions: `uuid-ossp`, `pgcrypto`, `fuzzystrmatch`, `pg_trgm`

### Setup Steps

1. **Create Database**
```bash
createdb mpi_database
```

2. **Set Encryption Key** (CRITICAL - use secure key management in production)
```sql
-- This is for development only
-- In production, use external KMS (AWS KMS, Azure Key Vault, HashiCorp Vault)
ALTER DATABASE mpi_database SET mpi.encryption_key = 'YOUR_SECURE_KEY_HERE';
```

3. **Run Migration Scripts in Order**
```bash
psql -d mpi_database -f 01_init_database.sql
psql -d mpi_database -f 02_security_framework.sql
psql -d mpi_database -f 03_temporal_framework.sql
psql -d mpi_database -f 04_patient_core_tables.sql
psql -d mpi_database -f 05_patient_identifiers.sql
psql -d mpi_database -f 06_patient_contact_info.sql
psql -d mpi_database -f 07_providers.sql
psql -d mpi_database -f 08_matching_linking.sql
psql -d mpi_database -f 09_audit_consent.sql
psql -d mpi_database -f 10_reference_localization.sql
```

Or use the all-in-one script:
```bash
for f in $(ls -1 *.sql | sort -V); do
    echo "Running $f..."
    psql -d mpi_database -f "$f"
done
```

## Security Configuration

### Encryption Key Management

**CRITICAL**: The schema includes encryption functions that require proper key management:

```sql
-- Development (NOT for production)
ALTER DATABASE mpi_database SET mpi.encryption_key = 'dev_key_only';

-- Production: Integrate with KMS
-- Modify security.encrypt_data() and security.decrypt_data() to use:
-- - AWS KMS
-- - Azure Key Vault
-- - HashiCorp Vault
-- - Hardware Security Module (HSM)
```

### Role-Based Access Control

The system includes predefined roles:

- **mpi_read_only**: Read access to patient data
- **mpi_clinical_user**: Read/write access for clinical staff
- **mpi_admin**: Full administrative access
- **mpi_integration**: API/integration access
- **mpi_auditor**: Read-only audit access

Create users and assign roles:
```sql
CREATE USER clinical_user1 WITH PASSWORD 'secure_password';
GRANT mpi_clinical_user TO clinical_user1;
```

## Usage Examples

### Register New Patient

```sql
-- Create patient
INSERT INTO core.patient (
    date_of_birth,
    biological_sex,
    created_by
) VALUES (
    '1990-05-15',
    'female',
    'registration_clerk'
) RETURNING patient_id;

-- Add name
INSERT INTO core.patient_name (
    patient_id,
    given_names,
    family_names,
    name_type,
    created_by
) VALUES (
    'patient_id_from_above',
    ARRAY['Jane', 'Marie'],
    ARRAY['Smith'],
    'legal',
    'registration_clerk'
);

-- Add encrypted government ID
SELECT core.insert_government_id(
    'patient_id_from_above',
    'US',
    'ssn',
    '123-45-6789',
    'Social Security Administration',
    'registration_clerk'
);
```

### Search for Patient

```sql
-- By government ID
SELECT * FROM core.find_patient_by_government_id('US', 'ssn', '123-45-6789');

-- By phone number
SELECT * FROM core.find_patient_by_phone('+1-555-1234');

-- By email
SELECT * FROM core.find_patient_by_email('jane.smith@example.com');

-- Current patient view
SELECT * FROM core.v_patient_current
WHERE legal_name ILIKE '%Smith%';
```

### Patient Matching

```sql
-- Deterministic matching by government ID
SELECT * FROM matching.match_by_government_id('US', 'ssn', '123-45-6789');

-- Probabilistic matching
SELECT * FROM matching.probabilistic_match('patient_id', 0.80);

-- Link patients (soft merge)
SELECT matching.link_patients(
    'master_patient_id',
    'child_patient_id',
    'duplicate',
    'Same SSN and DOB',
    NULL,
    'data_steward',
    TRUE -- auto-approve
);

-- Get all linked patients
SELECT * FROM matching.get_linked_patients('patient_id');
```

### Temporal Queries

```sql
-- Get current name
SELECT * FROM core.patient_name
WHERE patient_id = 'patient_id'
AND is_current = TRUE;

-- Get name as of specific date
SELECT * FROM core.patient_name
WHERE patient_id = 'patient_id'
AND effective_from <= '2023-01-01'
AND effective_to > '2023-01-01';

-- Get full name history
SELECT * FROM core.patient_name
WHERE patient_id = 'patient_id'
ORDER BY effective_from DESC;
```

### Consent Management

```sql
-- Grant consent
INSERT INTO core.patient_consent (
    patient_id,
    consent_type,
    consent_status,
    consent_method,
    created_by
) VALUES (
    'patient_id',
    'research',
    'granted',
    'written',
    'clinical_user'
);

-- Check consent
SELECT core.check_consent('patient_id', 'research', 'clinical_trial');
```

### Audit Queries

```sql
-- View patient access history
SELECT * FROM audit.data_access_log
WHERE patient_id = 'patient_id'
ORDER BY access_timestamp DESC;

-- View all changes to patient
SELECT * FROM audit.audit_log
WHERE patient_id = 'patient_id'
ORDER BY action_timestamp DESC;

-- View emergency access events
SELECT * FROM security.emergency_access_log
WHERE patient_id = 'patient_id';
```

## Compliance Features

### HIPAA Compliance

1. **Access Controls**: Role-based access with minimum necessary principle
2. **Audit Trails**: Comprehensive logging of all access and changes (who, what, when, where, why)
3. **Encryption**: Column-level encryption for PII/PHI
4. **Break-Glass**: Emergency access with mandatory review
5. **Consent Tracking**: Patient consent management

### UK DPA 2018 / GDPR Compliance

1. **Right to Access**: Full audit trail and data export capabilities
2. **Right to Rectification**: Temporal tracking maintains history
3. **Right to Erasure**: Soft delete with retention policies
4. **Data Minimization**: Granular consent and access controls
5. **Data Portability**: Export functions for patient data

## Multi-Language Support

Supported languages (from plan.md):
- English (en)
- Welsh (cy)
- Spanish (es)
- French (fr)
- Mandarin (zh)
- Arabic (ar) - RTL support
- Russian (ru)

All reference data can be translated via the `reference.translation` table.

## Performance Considerations

### Indexing
- Hash indexes for encrypted identifier lookups
- GiST indexes for geographic queries
- GIN indexes for array fields
- Partial indexes for active/current records only

### Partitioning (Recommended for Production)
- Partition `audit.audit_log` by date (monthly or quarterly)
- Partition `audit.data_access_log` by date

### Materialized Views
- Create materialized views for golden records
- Refresh on schedule or trigger-based

## Maintenance

### Regular Tasks

1. **Vacuum and Analyze**
```sql
VACUUM ANALYZE;
```

2. **Reindex**
```sql
REINDEX DATABASE mpi_database;
```

3. **Review Potential Duplicates**
```sql
SELECT * FROM matching.potential_duplicate
WHERE status = 'pending_review'
ORDER BY confidence_score DESC;
```

4. **Review Emergency Access**
```sql
SELECT * FROM security.emergency_access_log
WHERE reviewed = FALSE;
```

### Backup Strategy

1. **Full backup** daily
2. **Transaction log archiving** for point-in-time recovery
3. **Encrypted backups** stored securely offsite
4. **Regular restore testing**

## Monitoring

Key metrics to monitor:
- Potential duplicates pending review
- Emergency access events
- Failed consent checks
- Audit log growth rate
- Query performance on matching functions

## File Structure

```
master-patient-index-sql/
├── 01_init_database.sql           # Database initialization, extensions, schemas
├── 02_security_framework.sql      # Encryption, tokenization, security
├── 03_temporal_framework.sql      # Temporal helper functions
├── 04_patient_core_tables.sql     # Patient master, names, demographics
├── 05_patient_identifiers.sql     # Government/insurance IDs, MRNs, federated
├── 06_patient_contact_info.sql    # Phone, email, address
├── 07_providers.sql               # Healthcare providers and relationships
├── 08_matching_linking.sql        # Patient matching and soft merge
├── 09_audit_consent.sql           # Audit trails and consent management
├── 10_reference_localization.sql  # Reference data and multi-language
├── README.md                      # This file
├── todo.md                        # Implementation plan
└── plan.md                        # Requirements and specifications
```

## Troubleshooting

### Common Issues

**Encryption key not set**
```
ERROR: Encryption key not configured
```
Solution: Set `mpi.encryption_key` parameter

**Circular link detected**
```
ERROR: Circular link detected
```
Solution: Unlink existing relationship first

**Multiple current records**
```
ERROR: Multiple current records not allowed
```
Solution: Check temporal consistency using validation functions

## Contributing

When extending the schema:
1. Maintain temporal patterns for all mutable data
2. Add appropriate audit triggers
3. Follow encryption guidelines for sensitive data
4. Update reference data translations
5. Add indexes for new query patterns

## License

This schema is provided as-is for educational and implementation purposes. Ensure compliance with all applicable healthcare regulations (HIPAA, GDPR, etc.) when implementing.

## Support

For questions or support, please refer to the documentation or submit issues through your organization's support channels.

## References

- HIPAA Privacy Rule: https://www.hhs.gov/hipaa/
- UK DPA 2018: https://www.legislation.gov.uk/ukpga/2018/12
- HL7 FHIR Patient Resource: https://www.hl7.org/fhir/patient.html
- PostgreSQL 18 Documentation: https://www.postgresql.org/docs/18/
