# Data Model and FHIR Mapping

## Core entities
- Patient
- Practitioner
- Organization
- CarePlan
- ExerciseProtocol
- ExerciseSession
- MotionObservation
- PainObservation
- AdherenceObservation
- SafetyAlert
- ClinicalReport
- Device
- Consent
- AuditEvent

## FHIR-style mapping
- Patient -> FHIR Patient
- Practitioner -> FHIR Practitioner
- Organization -> FHIR Organization
- CarePlan -> FHIR CarePlan
- Motion metrics -> FHIR Observation
- Pain score -> FHIR Observation
- Session report -> FHIR DiagnosticReport or DocumentReference
- Consent -> FHIR Consent
- Audit log -> FHIR AuditEvent

## Example Observation fields
- patient reference
- encounter/session reference
- observation code
- value quantity or component values
- device reference
- effective date time
- performer
- interpretation
- method
