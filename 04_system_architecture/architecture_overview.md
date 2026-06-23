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
