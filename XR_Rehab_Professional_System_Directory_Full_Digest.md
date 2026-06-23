# XR Rehab Professional System Directory - Full Digest



---

## 00_executive_summary/one_page_system_brief.md

# One-page System Brief

## Product name
XR Rehab OS: AI-powered XR rehabilitation and senior movement coaching platform.

## Problem
Rehabilitation outcomes depend heavily on correct exercise execution, adherence, pain monitoring, and therapist feedback. In conventional home programs, therapists often cannot observe movement quality, repetition accuracy, compensation, or pain response between visits.

## Solution
XR Rehab OS guides patients through prescribed VR/MR exercises and captures movement, pain response, fatigue, adherence, and progression data. AI scores each session and generates clinician-readable reports for physical therapists, rehabilitation physicians, senior-care instructors, and care managers.

## Target users
1. Outpatient rehabilitation clinics
2. Hospitals and pain clinics
3. Senior-care centers and assisted-living facilities
4. Home-based rehabilitation programs
5. Payer-supported digital care programs

## Clinical focus
- Neck/cervical rehabilitation
- Low-back/lumbar rehabilitation
- Shoulder mobility and strengthening
- Senior balance, fall prevention, and functional strength
- Chronic pain movement confidence and graded exposure

## Differentiator
The platform combines XR engagement, objective motion tracking, patient-reported outcomes, clinician workflow, safety triage, and EHR/payer-ready reporting in one integrated system.


---

## 01_market_clinical_rationale/clinical_rationale.md

# Clinical and Market Rationale

## Why XR rehabilitation
XR can increase exercise engagement, provide immediate feedback, and simulate functional tasks that are difficult to reproduce with paper-based home exercise programs.

## Why AI motion analytics
The most important gap in home rehabilitation is not merely whether the patient exercised, but whether the movement was safe, within the prescribed range, and performed without harmful compensation.

## Why now
- Standalone XR devices are increasingly capable of hand, controller, and body tracking.
- Clinics are adopting hybrid care models.
- Digital therapeutic and AI-enabled software medical device pathways are becoming more structured.
- Payers and providers increasingly value measurable outcomes, adherence data, and remote monitoring.

## Clinical logic
A session should not be evaluated only by completion. It should combine:
- movement quality
- range of motion
- tempo
- repetition count
- symmetry
- compensation
- pain response
- fatigue response
- adherence
- progression trend
- therapist override


---

## 02_product_strategy/product_scope.md

# Product Scope

## System modules
1. XR Patient App
2. Therapist Dashboard
3. AI Motion Analytics Engine
4. Clinical Protocol Designer
5. Pain and Patient-Reported Outcome Engine
6. Remote Monitoring and Alert System
7. EHR/FHIR Integration Layer
8. Care Center Operations Console
9. Regulatory, Audit, and Quality Module
10. Data Warehouse and MLOps Layer

## Product tiers
### Clinic Lite
For small physical therapy clinics. Includes exercise assignment, XR sessions, basic scoring, and PDF reports.

### Rehab Center Pro
For hospitals and rehabilitation centers. Includes multi-clinician workflows, protocol versioning, audit logs, alerts, analytics, and integration.

### Senior Care Enterprise
For senior-care centers. Includes group classes, fall-risk programs, simplified interfaces, caregiver reports, and center-level adherence dashboards.

### Payer/Insurance Package
Includes outcome reports, adherence metrics, risk stratification, and care-pathway analytics.


---

## 03_clinical_programs/low_back_lumbar/protocol_directory.md

# Low-back / Lumbar Rehabilitation Program

## Use cases
- Chronic non-specific low-back pain
- Lumbar mobility limitation
- Movement fear and avoidance
- Home exercise adherence support
- Return-to-function progression

## Exercise categories
1. Pelvic control
2. Hip-hinge education
3. Lumbar mobility
4. Core endurance
5. Graded functional movement
6. Pain education and confidence-building

## Example XR routines
- Pelvic clock calibration
- Hip-hinge depth target
- Sit-to-stand repetition coaching
- Bird-dog alignment challenge
- Graded reach-and-lift simulation

## Metrics
- trunk flexion angle
- hip hinge ratio
- lumbar compensation index
- repetition count
- tempo consistency
- asymmetry
- pain response
- fear-avoidance micro-survey
- functional progression score


---

## 03_clinical_programs/neck_cervical/protocol_directory.md

# Neck / Cervical Rehabilitation Program

## Use cases
- Chronic neck stiffness
- Postural neck pain
- Non-acute whiplash recovery support
- Office-worker neck and shoulder tension
- Senior cervical mobility maintenance

## Exercise categories
1. Cervical range-of-motion training
2. Deep neck flexor activation
3. Scapular stabilization
4. Posture correction
5. Gentle isometric strengthening

## Example XR routines
- Target-following cervical rotation
- Gaze-stabilized head movement
- Chin-tuck biofeedback
- Scapular retraction with virtual markers
- Neck mobility maze with safe range limits

## Metrics
- active cervical rotation angle
- flexion/extension range
- smoothness score
- head compensation
- shoulder elevation compensation
- pain before/during/after
- dizziness/cybersickness check


---

## 03_clinical_programs/pain_education/pain_response_logic.md

# Pain Education and Pain Response Logic

## Pain inputs
- pain before session
- pain during each exercise
- pain immediately after session
- delayed pain follow-up
- perceived exertion
- fear/confidence score
- sleep and daily function optional check-in

## Traffic-light logic
### Green
Pain increase 0-2 points, movement quality acceptable, no red flags. Continue or progress.

### Yellow
Pain increase 3-4 points, compensation increasing, fatigue high, or adherence dropping. Reduce intensity or request therapist review.

### Red
Severe pain increase, neurological symptoms, dizziness, chest pain, fall, or clinician-defined red flag. Stop session and trigger escalation.

## Clinical principle
The system should recommend adjustments, not autonomously diagnose. Therapist approval remains central for protocol changes.


---

## 03_clinical_programs/senior_fall_prevention/program_directory.md

# Senior Exercise and Fall Prevention Program

## Use cases
- Senior center group training
- Assisted-living mobility maintenance
- Balance confidence training
- Frailty-prevention exercise
- Post-discharge functional recovery support

## Exercise categories
1. Sit-to-stand
2. Step training
3. Weight shifting
4. Reaching balance
5. Gait confidence
6. Dual-task cognitive-motor activity

## Example XR routines
- Virtual garden step path
- Sit-to-stand streak challenge
- Reach-and-catch balance game
- Obstacle avoidance simulation
- Cognitive-motor color target task

## Metrics
- sit-to-stand count
- step symmetry
- center-of-mass sway proxy
- reaction time
- reach envelope
- instability events
- perceived exertion
- near-fall flag


---

## 03_clinical_programs/shoulder/protocol_directory.md

# Shoulder Rehabilitation Program

## Use cases
- Shoulder mobility recovery
- Rotator cuff strengthening support
- Frozen shoulder maintenance phase
- Scapular dyskinesis monitoring
- Postural shoulder pain

## Exercise categories
1. Shoulder range of motion
2. Scapular control
3. Rotator cuff activation
4. Progressive strengthening
5. Functional reaching

## Example XR routines
- Virtual shelf reaching
- External rotation target hold
- Wall-slide trajectory tracking
- Scapular clock control
- Pain-limited range training

## Metrics
- shoulder flexion/abduction range
- external rotation estimate
- scapular compensation
- trunk lean compensation
- movement smoothness
- hold-time accuracy
- pain and fatigue response


---

## 04_system_architecture/ai_motion_engine/motion_engine_spec.md

# AI Motion Analytics Engine

## Pipeline
1. Sensor acquisition
2. Pose normalization
3. Calibration and anthropometric scaling
4. Exercise recognition
5. Phase segmentation
6. Repetition counting
7. Range-of-motion estimation
8. Compensation detection
9. Pain-response fusion
10. Score generation
11. Report generation

## Core scoring dimensions
- Completion score
- Form quality score
- Range-of-motion score
- Tempo score
- Symmetry score
- Compensation penalty
- Pain response score
- Adherence score
- Progression readiness score
- Therapist review priority

## Model classes
- rule-based clinical thresholds for early product
- supervised pose classification
- time-series segmentation model
- anomaly detection for unsafe motion
- personalized baseline model
- explainable report-generation layer


---

## 04_system_architecture/architecture_overview.md

# System Architecture Overview

## Layer 1: XR Patient App
- VR/MR exercise scenes
- onboarding and calibration
- real-time movement feedback
- pain and exertion prompts
- safety stop button
- offline-capable session cache

## Layer 2: Sensor and Tracking Layer
- HMD pose
- controller pose
- hand tracking
- body tracking
- optional external depth camera
- optional wearable IMU
- optional eye tracking, GSR, HR/PPG, EEG for advanced research or premium modules

## Layer 3: Edge AI Engine
- pose smoothing
- exercise phase segmentation
- repetition counting
- range-of-motion estimation
- compensation detection
- real-time feedback generation

## Layer 4: Cloud Clinical Platform
- patient profile
- care plan
- exercise prescription
- session history
- reports
- alerts
- clinician review queue
- organization management

## Layer 5: Integration Layer
- HL7 FHIR mapping
- EHR export
- PDF/CSV report export
- payer outcome package
- identity and access management

## Layer 6: Data and MLOps
- anonymized training data
- model versioning
- bias and safety monitoring
- drift detection
- audit logs
- clinical validation datasets


---

## 04_system_architecture/backend_platform/backend_modules.md

# Backend Platform Modules

## Core services
- Patient Service
- Clinician Service
- Organization Service
- Protocol Service
- Session Service
- Metrics Service
- Report Service
- Alert Service
- Consent Service
- Audit Log Service
- Billing Service

## Non-functional requirements
- encryption at rest and in transit
- role-based access control
- organization-level tenant isolation
- data retention policy
- audit trail
- device session integrity checks
- uptime monitoring
- backup and disaster recovery


---

## 04_system_architecture/integration_layer/integration_spec.md

# Integration Layer Specification

## EHR integration
- Patient demographic import
- CarePlan export
- Observation export
- DiagnosticReport-style summary
- Appointment/context sync
- PDF report delivery

## Standards
- HL7 FHIR R4 / R5 compatibility planning
- OAuth2 / SMART-on-FHIR style authorization where applicable
- structured terminology mapping for exercises, outcomes, and observations

## Insurance and payer integration
- adherence evidence
- outcome trend
- session completion
- risk alert
- therapist review record


---

## 04_system_architecture/therapist_dashboard/dashboard_spec.md

# Therapist Dashboard Specification

## Main dashboard
- patients needing review
- pain alerts
- missed sessions
- progress trend
- adherence risk
- safety flags

## Patient detail view
- assigned care plan
- session timeline
- motion quality trend
- pain trend
- exercise-level breakdown
- video or avatar replay if enabled
- therapist notes
- next-session recommendation

## Report generation
- weekly progress report
- discharge summary support
- payer adherence report
- physician referral report
- caregiver-friendly summary


---

## 04_system_architecture/xr_client/xr_patient_app_spec.md

# XR Patient App Specification

## Key screens
1. Patient onboarding
2. Device calibration
3. Safety checklist
4. Exercise routine selection
5. XR guided exercise
6. Pain and exertion survey
7. Session summary
8. Therapist message

## Real-time feedback types
- visual target correction
- motion trail comparison
- range limit boundary
- repetition counter
- tempo metronome
- compensation warning
- encouragement and adherence prompts

## Accessibility
- seated mode
- large text
- voice guidance
- caregiver mode
- low-cybersickness visual mode
- one-click emergency stop


---

## 05_ai_data_pipeline/data_pipeline.md

# AI and Data Pipeline

## Data collected per session
- device type
- calibration result
- exercise ID and protocol version
- raw or processed pose landmarks
- joint angles
- repetition count
- phase timing
- compensation events
- pain score
- perceived exertion
- patient comments
- therapist overrides
- safety flags

## Feature engineering
- range of motion
- velocity and acceleration
- jerk/smoothness
- symmetry
- time under tension
- target accuracy
- compensation frequency
- session-level fatigue proxy
- pain-adjusted performance delta

## Model governance
- model card
- training dataset version
- clinical validation status
- intended use
- contraindications
- monitoring metrics
- rollback plan


---

## 06_clinical_workflows/workflows.md

# Clinical Workflows

## New patient workflow
1. Clinician creates patient profile
2. Baseline questionnaire and safety screen
3. XR onboarding and calibration
4. Baseline movement assessment
5. Therapist assigns protocol
6. Patient completes guided sessions
7. AI generates session score
8. Therapist reviews trends and adjusts plan

## Remote monitoring workflow
1. Patient completes home session
2. System detects completion, quality, pain response
3. Alerts are generated only when thresholds are crossed
4. Therapist reviews prioritized cases
5. System creates patient-friendly feedback
6. Care plan is progressed, maintained, or regressed

## Senior center workflow
1. Instructor opens group program
2. Residents perform simplified XR/MR routines
3. System logs participation and safety
4. Center manager reviews adherence and risk
5. Family/caregiver summary can be generated when consented


---

## 07_dashboard_report_templates/session_report_template.md

# Session Report Template

## Patient
- Name / ID:
- Program:
- Protocol version:
- Session date:
- Therapist:

## Session summary
- Completion:
- Adherence:
- Average form score:
- Pain before / during / after:
- Perceived exertion:
- Safety flags:

## Exercise breakdown
| Exercise | Reps | ROM | Form | Compensation | Pain | Notes |
|---|---:|---:|---:|---:|---:|---|

## AI interpretation
- Progression readiness:
- Regression recommendation:
- Therapist review priority:
- Main movement issue:
- Patient-friendly feedback:

## Clinician action
- Continue:
- Modify:
- Escalate:
- Follow-up:


---

## 08_data_model_fhir/data_model.md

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


---

## 09_safety_regulatory_quality/regulatory_quality_plan.md

# Safety, Regulatory, and Quality Plan

## Intended-use boundary
The system supports rehabilitation exercise monitoring, patient engagement, and clinician review. Diagnostic claims, autonomous treatment changes, and unsupervised high-risk protocols should be avoided unless supported by regulatory clearance and clinical evidence.

## Safety controls
- contraindication screening
- red-flag symptom checklist
- pain stop rule
- dizziness/cybersickness check
- fall-risk mode
- seated mode
- emergency stop
- therapist override
- adverse event logging

## Quality management
- software requirements specification
- risk management file
- verification and validation plan
- clinical evaluation plan
- cybersecurity plan
- usability engineering file
- data governance policy
- model monitoring plan
- change-control process

## Regulatory notes
- May be treated as software as a medical device depending on claims and jurisdiction.
- Korea: review MFDS digital medical products, DTx, AI, and virtual-convergence technology guidance.
- US: evaluate FDA software medical device, AI-enabled device software, and clinical decision support boundaries.
- EU: evaluate MDR classification, clinical evaluation, and post-market surveillance.


---

## 10_business_model_gtm/business_model.md

# Business Model and Go-to-Market

## Revenue models
1. B2B clinic SaaS subscription
2. Rehabilitation center enterprise license
3. Senior-care center per-seat or per-resident subscription
4. Device bundle lease
5. Payer care-pathway contract
6. Outcome reporting add-on
7. Clinical research module

## Pricing logic
- per clinician seat
- per active patient
- per center
- per device
- integration fee
- enterprise analytics fee

## Beachhead market
Start with musculoskeletal rehabilitation clinics focused on chronic low-back, neck, and shoulder pain. Expand to senior fall-prevention and payer-supported remote rehabilitation.

## Partner channels
- physical therapy chains
- rehabilitation hospitals
- senior-care operators
- XR headset distributors
- EHR vendors
- insurers
- occupational health programs


---

## 11_implementation_roadmap/roadmap.md

# Implementation Roadmap

## Phase 0: Clinical and regulatory framing
- define intended use
- select initial indications
- define contraindications
- write clinical protocol v1
- create risk register
- select outcome measures

## Phase 1: Professional alpha
- XR patient app
- 5 core routines
- pose tracking and repetition counting
- pain survey
- therapist dashboard
- session report
- audit logs

## Phase 2: Clinical beta
- expanded protocols
- compensation detection
- personalization rules
- adherence analytics
- remote monitoring alerts
- clinician usability study
- pilot with clinics

## Phase 3: Regulated product readiness
- quality management documentation
- verification and validation
- cybersecurity testing
- clinical evaluation
- regulatory submission planning
- post-market surveillance process

## Phase 4: Enterprise scale
- EHR/FHIR integration
- payer reporting
- multi-site management
- senior-care center mode
- model monitoring
- data warehouse


---

## 12_appendices/professional_directory_tree.txt

XR_Rehab_Professional_System_Directory/
├── 00_executive_summary/
├── 01_market_clinical_rationale/
├── 02_product_strategy/
├── 03_clinical_programs/
│   ├── neck_cervical/
│   ├── low_back_lumbar/
│   ├── shoulder/
│   ├── senior_fall_prevention/
│   └── pain_education/
├── 04_system_architecture/
│   ├── xr_client/
│   ├── ai_motion_engine/
│   ├── backend_platform/
│   ├── therapist_dashboard/
│   └── integration_layer/
├── 05_ai_data_pipeline/
├── 06_clinical_workflows/
├── 07_dashboard_report_templates/
├── 08_data_model_fhir/
├── 09_safety_regulatory_quality/
├── 10_business_model_gtm/
├── 11_implementation_roadmap/
└── 12_appendices/


---

## README.md

# XR Rehab Professional System Directory

## Concept
A professional XR rehabilitation, physical therapy, and senior exercise coaching platform that combines VR/MR exercise environments, AI-based motion analysis, pain-response tracking, progression scoring, and clinician-facing reports.

## Core positioning
This is not a simple MVP. It is structured as a clinical-grade digital rehabilitation system with:
- XR patient app for guided exercise and biofeedback
- AI motion analytics engine for pose, repetition, range of motion, compensation, and adherence analysis
- Therapist dashboard for review, protocol assignment, remote monitoring, and report generation
- Safety and escalation layer for pain response, red flags, dizziness/cybersickness, and adherence risk
- Interoperability layer for EHR/FHIR, payer reporting, and care-center operations
- Regulatory and quality package for software medical device readiness

## Reference basis
- JMIR Formative Research, 2025: VR-based physical therapy program for chronic low back pain and digital access to PT.
  https://formative.jmir.org/2025/1/e73783
- Journal of Medical Internet Research, 2024: VR-based training in chronic low back pain meta-analysis.
  https://www.jmir.org/2024/1/e45406/
- Encyclopedia / MDPI, 2025: Cognitive Assessment and Training in Extended Reality: multimodal systems including eye tracking, EEG, GSR, hand and body tracking.
  https://www.mdpi.com/2673-8392/5/1/8
- FDA Clinical Decision Support Software Guidance, 2026.
  https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-decision-support-software
- MFDS Digital Therapeutics guidance and Digital Medical Products framework.
  https://www.mfds.go.kr/eng/brd/m_40/view.do?seq=72624
- HL7 FHIR R4 specification.
  https://hl7.org/fhir/R4/

## How to use this directory
Use each folder as a section for business planning, product specification, clinical validation, regulatory preparation, and investor/partner due diligence.
