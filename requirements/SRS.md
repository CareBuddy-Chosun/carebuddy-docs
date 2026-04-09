# Software Requirements Specification (SRS)
# CareBuddy — AI Healthcare Bot (Voice-First Digital Triage Assistant)

**Document Version:** 1.0.0
**Date:** 2026-04-09
**Status:** Draft — MVP Phase 1
**Project Duration:** 8-Week Sprint
**Prepared By:** CareBuddy Development Team

---

## Document Revision History

| Version | Date       | Author         | Description              |
|---------|------------|----------------|--------------------------|
| 0.1     | 2026-04-01 | Jihyuk Lee     | Initial draft structure  |
| 0.9     | 2026-04-07 | CareBuddy Team | Full draft for review    |
| 1.0     | 2026-04-09 | CareBuddy Team | Approved for development |

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Overall Description](#2-overall-description)
3. [Functional Requirements](#3-functional-requirements)
4. [Non-Functional Requirements](#4-non-functional-requirements)
5. [API Specification](#5-api-specification)
6. [Data Models](#6-data-models)
7. [System Architecture Overview](#7-system-architecture-overview)
8. [Constraints and Exclusions](#8-constraints-and-exclusions)
9. [Milestone Mapping](#9-milestone-mapping)

---

## 1. Introduction

### 1.1 Purpose

This Software Requirements Specification (SRS) document defines the complete functional and non-functional requirements for **CareBuddy**, a voice-first AI healthcare triage assistant mobile application. This document serves as the authoritative reference for the development team, stakeholders, and quality assurance engineers throughout the 8-week MVP sprint.

The purpose of CareBuddy is to provide English-speaking adult users with an accessible, conversational interface for preliminary health symptom assessment. The system will guide users through a structured triage process and recommend one of three action levels: Emergency care, Hospital visit, or Home care. CareBuddy is explicitly a triage assistance tool and is **not a diagnostic instrument**.

### 1.2 Scope

**Product Name:** CareBuddy
**Product Type:** Mobile Application (Flutter) with Backend API (FastAPI)
**Release Scope:** MVP — Phase 1 (8-week sprint)
**Target Platform:** iOS and Android (via Flutter cross-platform framework)
**Target Users:** English-speaking general adult users seeking preliminary health guidance

**In Scope for MVP:**
- Voice-first symptom intake via Speech-to-Text (STT)
- Text-to-Speech (TTS) guided conversation interface
- Three-level triage recommendation engine
- GPS-based nearby hospital recommendation
- Session history storage with user consent
- Basic Retrieval-Augmented Generation (RAG) personalization using past session context
- Emergency keyword detection with guardian notification option

**Out of Scope for MVP:**
- Formal medical diagnosis or prescription recommendations
- Multi-language support
- Integration with electronic health records (EHR) or external clinical systems
- Insurance or billing functionality
- Pediatric or geriatric specialized flows
- Telemedicine or live physician connection

### 1.3 Definitions, Acronyms, and Abbreviations

| Term / Acronym | Definition |
|----------------|------------|
| STT | Speech-to-Text — conversion of audio speech to written text |
| TTS | Text-to-Speech — conversion of written text to synthesized audio |
| LLM | Large Language Model — AI model for natural language understanding and generation |
| RAG | Retrieval-Augmented Generation — technique combining vector search with LLM generation |
| FAISS | Facebook AI Similarity Search — library for efficient vector similarity search |
| ICD-10 | International Classification of Diseases, 10th Revision — standard diagnostic coding system |
| SUS | System Usability Scale — standardized usability questionnaire scoring 0–100 |
| GPS | Global Positioning System — satellite-based location service |
| API | Application Programming Interface |
| REST | Representational State Transfer — architectural style for distributed hypermedia systems |
| JWT | JSON Web Token — compact, URL-safe means of representing authentication claims |
| FR | Functional Requirement |
| NFR | Non-Functional Requirement |
| MVP | Minimum Viable Product |
| PM | Project Manager |
| UX | User Experience |
| UI | User Interface |
| PII | Personally Identifiable Information |
| GDPR | General Data Protection Regulation |
| HIPAA | Health Insurance Portability and Accountability Act |
| TTS | Text-to-Speech |
| EHR | Electronic Health Record |
| P1 | Priority 1 — Must Have |
| P2 | Priority 2 — Should Have |
| P3 | Priority 3 — Nice to Have |

### 1.4 Document Overview

This SRS is organized into nine major sections:

- **Section 1** establishes purpose, scope, and terminology.
- **Section 2** describes the overall product, its context, users, and constraints.
- **Section 3** enumerates detailed functional requirements with priority and milestone mappings.
- **Section 4** specifies non-functional requirements covering performance, usability, security, and compliance.
- **Section 5** provides the REST API specification including endpoint definitions, request/response schemas, and error codes.
- **Section 6** defines the core data models and entity relationships.
- **Section 7** presents a system architecture overview describing component interactions.
- **Section 8** lists explicit constraints and items excluded from MVP scope.
- **Section 9** maps all requirements to the 8-week milestone schedule.

---

## 2. Overall Description

### 2.1 Product Perspective

CareBuddy operates as a standalone mobile application with a cloud-hosted backend. It is not a replacement for professional medical advice, clinical diagnosis, or emergency medical services. The product fits into the broader health-tech landscape as an accessible first point of contact for users experiencing symptoms who need guidance on the urgency and appropriate level of care.

The system interacts with:
- **The User** — via a Flutter mobile application supporting both voice and touch interaction
- **OpenAI GPT / LLaMA** — for natural language understanding and triage reasoning
- **Whisper / Google STT** — for converting the user's spoken input to text
- **ElevenLabs / Google TTS** — for converting system responses to spoken audio
- **FAISS / Milvus** — for vector-based retrieval of relevant past session context
- **GPS / Maps API** — for locating and ranking nearby hospitals
- **PostgreSQL** — as the primary relational data store
- **Redis** — for session caching and real-time state management

```
[User] ─── voice/touch ──► [Flutter Mobile App]
                                   │
                    ┌──────────────┼──────────────┐
                    ▼              ▼               ▼
               [STT Engine]  [FastAPI Backend] [Maps API]
                    │              │
                    └──────┬───────┘
                           ▼
                    [LLM + LangChain]
                           │
                    [FAISS / Milvus RAG]
                           │
                    [PostgreSQL + Redis]
```

### 2.2 Product Functions Summary

The following high-level functions constitute the CareBuddy MVP:

1. **Voice-First Onboarding** — App launches with a TTS greeting and immediately activates microphone listening without requiring user interaction.
2. **Guided Symptom Collection** — The system conducts a structured, multi-turn conversation to gather symptom information, offering both voice and on-screen button alternatives at each step.
3. **Triage Recommendation** — Based on collected symptoms and medical knowledge, the system outputs one of three recommendation levels with explanatory reasoning.
4. **Emergency Detection** — A rule-based keyword detection layer intercepts critical symptoms in real time and immediately escalates to emergency recommendation.
5. **Hospital Finder** — Upon recommendation to seek care, the system provides a GPS-located list of nearby hospitals with specialty, distance, phone number, and navigation option.
6. **Session History** — With explicit user consent, the system stores audio recordings, text transcripts, and metadata of each consultation session.
7. **RAG Personalization** — Past session embeddings are retrieved at the start of new consultations to provide context-aware responses.
8. **Guardian Notification** — In confirmed emergency scenarios, the user is offered the option to send an alert to a pre-configured guardian contact.

### 2.3 User Characteristics

**Primary User: General Adult (18–65)**
- English-speaking adult with little to no medical background
- Comfortable with smartphone usage
- May be experiencing anxiety or distress during consultation
- May be in a hands-free situation (driving, caring for someone) — hence voice-first design
- Does not require medical jargon; plain-language explanations are essential

**Secondary User: Guardian / Emergency Contact**
- Adult designated by the primary user as an emergency contact
- Receives SMS or push notification in emergency scenarios
- Does not directly interact with the CareBuddy application in MVP

**Internal Users / Administrators:**
- Development team members monitoring system logs
- Not exposed via the application in MVP

### 2.4 Operating Environment

- **Mobile Client:** Flutter application targeting iOS 14+ and Android 10+
- **Backend:** FastAPI application deployed in Docker containers
- **Database:** PostgreSQL 15+ (primary), Redis 7+ (cache/session)
- **Vector Store:** FAISS (MVP) with Milvus as a future alternative
- **Network:** Requires active internet connection; offline mode not supported in MVP
- **Location Services:** GPS hardware access required for hospital recommendation feature
- **Microphone Access:** Required for STT; users must grant microphone permission

### 2.5 Design and Implementation Constraints

| Constraint | Description |
|------------|-------------|
| Non-Diagnostic | The system must never claim to diagnose a condition. All outputs must include a non-diagnostic disclaimer. |
| English Only | MVP supports English language input and output only. |
| Sprint Duration | All MVP features must be implemented within an 8-week sprint. |
| Regulatory | System must not store raw health data without explicit informed consent per HIPAA / GDPR principles. |
| LLM Dependency | AI reasoning relies on external LLM APIs (OpenAI) or self-hosted models (LLaMA), introducing latency and cost constraints. |
| Latency Budget | End-to-end voice response (STT → LLM → TTS) must complete within 4 seconds. |
| Mobile Permissions | App must gracefully handle denied microphone and GPS permissions without crashing. |
| No EHR Integration | No integration with hospital systems, EHRs, or clinical databases in MVP. |

### 2.6 Assumptions and Dependencies

**Assumptions:**
- Users have a stable internet connection (minimum 4G LTE) during sessions.
- Users are adults (18+) capable of providing informed consent.
- The LLM (OpenAI GPT-4 or equivalent) API will remain available with acceptable latency throughout the sprint.
- The ICD-10 medical knowledge base (curated by Muruga) will be ready by Week 3.
- ElevenLabs or Google TTS APIs are accessible and within budget for MVP usage.
- Google Maps API or an equivalent free-tier mapping service will be used for hospital lookup.

**Dependencies:**
- OpenAI API key provisioned before Week 2
- ElevenLabs API key (or Google Cloud TTS credentials) provisioned before Week 3
- Google Maps / Places API key provisioned before Week 4
- Whisper model available (self-hosted or via API) before Week 3
- FAISS library integrated before Week 5

---

## 3. Functional Requirements

Each functional requirement is listed with an identifier (FR-XXX), description, inputs, outputs, priority, and associated MVP milestone week.

**Priority Definitions:**
- **Must Have (P1):** Required for MVP launch. Blocking.
- **Should Have (P2):** High value; deliver if time permits before launch.
- **Nice to Have (P3):** Post-MVP candidates if sprint velocity allows.

---

### 3.1 Authentication and User Management

#### FR-001 — User Registration

| Field       | Detail |
|-------------|--------|
| **ID**      | FR-001 |
| **Feature** | User Registration |
| **Description** | New users can create an account using email and password. Upon registration, the system creates a User record, issues a JWT access token and refresh token, and presents the consent agreement for health data storage. |
| **Input** | `email` (string, valid email format), `password` (string, min 8 chars, 1 uppercase, 1 number), `full_name` (string), `date_of_birth` (date), consent acceptance flag (boolean) |
| **Output** | JWT access token, refresh token, user profile object, HTTP 201 Created |
| **Priority** | Must Have (P1) |
| **Milestone** | Week 1–2 |

#### FR-002 — User Login

| Field       | Detail |
|-------------|--------|
| **ID**      | FR-002 |
| **Feature** | User Login |
| **Description** | Registered users authenticate using email and password. Successful authentication returns a JWT access token (15-minute expiry) and a refresh token (7-day expiry). |
| **Input** | `email` (string), `password` (string) |
| **Output** | JWT access token, refresh token, HTTP 200 OK |
| **Priority** | Must Have (P1) |
| **Milestone** | Week 1–2 |

#### FR-003 — Token Refresh

| Field       | Detail |
|-------------|--------|
| **ID**      | FR-003 |
| **Feature** | Token Refresh |
| **Description** | When an access token expires, the client submits the refresh token to obtain a new access token without requiring re-login. Refresh tokens are rotated on each use. |
| **Input** | `refresh_token` (string) |
| **Output** | New JWT access token, new refresh token, HTTP 200 OK |
| **Priority** | Must Have (P1) |
| **Milestone** | Week 2 |

#### FR-004 — User Logout

| Field       | Detail |
|-------------|--------|
| **ID**      | FR-004 |
| **Feature** | User Logout |
| **Description** | User can log out, which invalidates the current refresh token by adding it to a Redis-based blocklist. Access tokens expire naturally. |
| **Input** | `refresh_token` (string), Authorization header |
| **Output** | HTTP 204 No Content |
| **Priority** | Must Have (P1) |
| **Milestone** | Week 2 |

#### FR-005 — Guardian Contact Configuration

| Field       | Detail |
|-------------|--------|
| **ID**      | FR-005 |
| **Feature** | Guardian Contact Setup |
| **Description** | Users can configure up to two guardian contacts (name + phone number) to be notified in emergency scenarios. Contacts can be added, edited, or deleted from user profile settings. |
| **Input** | `guardian_name` (string), `guardian_phone` (string, E.164 format), `relationship` (string) |
| **Output** | Updated user profile, HTTP 200 OK |
| **Priority** | Should Have (P2) |
| **Milestone** | Week 4 |

---

### 3.2 Voice Interface

#### FR-006 — App Launch TTS Greeting

| Field       | Detail |
|-------------|--------|
| **ID**      | FR-006 |
| **Feature** | Automatic TTS Greeting on Launch |
| **Description** | Upon app launch (or navigating to the main consultation screen), the system immediately plays a synthesized voice greeting without any user interaction. Example: "Hello, I'm CareBuddy. I'm here to help you assess your symptoms. Please tell me what's bothering you today." |
| **Input** | App launch event |
| **Output** | TTS audio playback begins within 1 second of screen render; microphone activates automatically after greeting completes |
| **Priority** | Must Have (P1) |
| **Milestone** | Week 3 |

#### FR-007 — Automatic STT Activation

| Field       | Detail |
|-------------|--------|
| **ID**      | FR-007 |
| **Feature** | Auto-Start Microphone Listening |
| **Description** | Immediately after the TTS greeting completes (or after each system utterance during conversation), the microphone is activated automatically and begins streaming audio for STT transcription. A visual indicator (pulsing microphone icon) shows active listening state. |
| **Input** | TTS playback completion event |
| **Output** | Microphone active, visual listening indicator displayed, STT streaming initiated |
| **Priority** | Must Have (P1) |
| **Milestone** | Week 3 |

#### FR-008 — Real-Time Speech-to-Text Transcription

| Field       | Detail |
|-------------|--------|
| **ID**      | FR-008 |
| **Feature** | Real-Time STT Processing |
| **Description** | User speech is captured and streamed to the STT engine (Whisper or Google STT). Transcription results are displayed on screen in real time as the user speaks (live transcript view). Final transcription is submitted to the LLM after the user stops speaking (VAD — voice activity detection with 1.5-second silence threshold). |
| **Input** | Raw audio stream from device microphone |
| **Output** | Partial transcription text (displayed live), final transcription text string, confidence score |
| **Priority** | Must Have (P1) |
| **Milestone** | Week 3 |

#### FR-009 — Low-Latency Text-to-Speech Response

| Field       | Detail |
|-------------|--------|
| **ID**      | FR-009 |
| **Feature** | TTS Response Playback |
| **Description** | System responses from the LLM are synthesized to speech using ElevenLabs or Google TTS and played back to the user. Streaming TTS is preferred (audio playback starts before full synthesis completes) to minimize perceived latency. |
| **Input** | LLM text response string |
| **Output** | TTS audio stream played through device speaker; text displayed on screen simultaneously |
| **Priority** | Must Have (P1) |
| **Milestone** | Week 3 |

#### FR-010 — Manual Text Input Fallback

| Field       | Detail |
|-------------|--------|
| **ID**      | FR-010 |
| **Feature** | Text Input Alternative |
| **Description** | Users who cannot use voice (noisy environment, microphone denied, personal preference) can tap a text input field and type their responses. The system processes typed input identically to STT-transcribed input. |
| **Input** | User typed text string |
| **Output** | Text submitted to conversation engine; same processing as voice input |
| **Priority** | Must Have (P1) |
| **Milestone** | Week 3 |

#### FR-011 — On-Screen Quick-Reply Buttons

| Field       | Detail |
|-------------|--------|
| **ID**      | FR-011 |
| **Feature** | Parallel Button Choices |
| **Description** | At each conversational turn where the LLM presents options, equivalent on-screen buttons are rendered so users can respond by tap instead of voice. Button labels match the verbal options offered. Tapping a button is equivalent to saying the option aloud. |
| **Input** | LLM-generated response with embedded option list |
| **Output** | Rendered button row on screen; user tap submits selection as text to conversation engine |
| **Priority** | Must Have (P1) |
| **Milestone** | Week 3–4 |

---

### 3.3 Symptom Assessment and Triage

#### FR-012 — Structured Symptom Intake Conversation

| Field       | Detail |
|-------------|--------|
| **ID**      | FR-012 |
| **Feature** | Guided Symptom Collection |
| **Description** | The LLM, guided by a LangChain prompt chain, conducts a structured multi-turn conversation to collect: primary symptom, duration, severity (1–10), location on body, associated symptoms, medical history context. The conversation is designed to feel natural and empathetic, not clinical. Maximum 8 conversational turns before triage output is generated. |
| **Input** | User voice/text responses per turn |
| **Output** | Structured symptom object (JSON) after conversation completion |
| **Priority** | Must Have (P1) |
| **Milestone** | Week 3–4 |

#### FR-013 — Triage Recommendation Engine

| Field       | Detail |
|-------------|--------|
| **ID**      | FR-013 |
| **Feature** | Three-Level Triage Recommendation |
| **Description** | Upon sufficient symptom data collection, the LLM evaluates the symptom profile against a curated ICD-10-informed medical knowledge base and outputs one of three triage levels. The recommendation includes plain-language reasoning and is delivered via both TTS and on-screen display. |
| **Triage Levels** | **EMERGENCY** (call 911 / go immediately), **VISIT HOSPITAL** (seek care within hours/day), **HOME CARE** (manage at home with self-care tips) |
| **Input** | Structured symptom object from FR-012 |
| **Output** | Triage level (enum), explanation text (max 150 words), recommended next steps (bulleted), non-diagnostic disclaimer |
| **Priority** | Must Have (P1) |
| **Milestone** | Week 4–5 |

#### FR-014 — Non-Diagnostic Disclaimer Display

| Field       | Detail |
|-------------|--------|
| **ID**      | FR-014 |
| **Feature** | Mandatory Non-Diagnostic Disclaimer |
| **Description** | Every triage recommendation screen and TTS recommendation output must include a clearly stated disclaimer: "This is not a medical diagnosis. CareBuddy is a triage assistance tool only. Always consult a qualified healthcare professional for medical advice." The disclaimer must be visible on screen and read aloud during TTS delivery of triage results. |
| **Input** | Any triage recommendation generation event |
| **Output** | Disclaimer text rendered prominently on screen; disclaimer included in TTS audio |
| **Priority** | Must Have (P1) |
| **Milestone** | Week 4 |

#### FR-015 — Emergency Keyword Detection

| Field       | Detail |
|-------------|--------|
| **ID**      | FR-015 |
| **Feature** | Real-Time Emergency Keyword Interception |
| **Description** | A rule-based keyword matching layer processes every STT transcription output in parallel with the LLM pipeline. If one or more emergency keywords are detected, the system immediately interrupts the normal conversation flow and triggers an EMERGENCY recommendation without waiting for LLM response. Emergency keywords include (but are not limited to): "chest pain", "difficulty breathing", "can't breathe", "fainting", "passed out", "unconscious", "severe bleeding", "stroke", "heart attack", "seizure", "not responding", "overdose", "suicide", "suicidal". |
| **Input** | STT transcription text string |
| **Output** | Immediate EMERGENCY triage recommendation; offer to contact guardian and/or call emergency services |
| **Priority** | Must Have (P1) |
| **Milestone** | Week 4 |

#### FR-016 — Guardian Notification on Emergency

| Field       | Detail |
|-------------|--------|
| **ID**      | FR-016 |
| **Feature** | Emergency Guardian Notification |
| **Description** | When an EMERGENCY triage level is triggered (via keyword detection or LLM recommendation), the system presents the user with a clearly visible option to notify configured guardian contacts. With user confirmation, an SMS or push notification is sent containing the user's name, timestamp, and a brief message: "CareBuddy has detected a potential emergency situation for [Name]. Please check on them immediately." |
| **Input** | EMERGENCY triage event, user confirmation, pre-configured guardian contacts (FR-005) |
| **Output** | Notification dispatched to guardian contact(s); confirmation message displayed to user |
| **Priority** | Should Have (P2) |
| **Milestone** | Week 6 |

---

### 3.4 Hospital Recommendation

#### FR-017 — GPS Location Acquisition

| Field       | Detail |
|-------------|--------|
| **ID**      | FR-017 |
| **Feature** | Device GPS Location Access |
| **Description** | When triage recommends EMERGENCY or VISIT HOSPITAL, the app requests the user's current GPS location (if permission not already granted). Location data is used solely for hospital search and is not persisted beyond the session. |
| **Input** | User GPS permission grant; device GPS coordinates |
| **Output** | Latitude/longitude coordinate pair |
| **Priority** | Must Have (P1) |
| **Milestone** | Week 5 |

#### FR-018 — Nearby Hospital Search

| Field       | Detail |
|-------------|--------|
| **ID**      | FR-018 |
| **Feature** | GPS-Based Hospital Search |
| **Description** | Using the user's GPS coordinates, the backend queries a hospital/clinic database or Maps API to retrieve a ranked list of nearby medical facilities. Results are filtered by relevance to the triage level (e.g., emergency rooms for EMERGENCY, general hospitals or urgent care for VISIT HOSPITAL). |
| **Input** | User GPS coordinates, triage level |
| **Output** | List of up to 5 hospitals, each with: name, distance (km), address, phone number, specialty tags, operating hours |
| **Priority** | Must Have (P1) |
| **Milestone** | Week 5 |

#### FR-019 — Hospital Card Display and Navigation

| Field       | Detail |
|-------------|--------|
| **ID**      | FR-019 |
| **Feature** | Hospital Results UI with Navigation |
| **Description** | Hospital results are displayed as scrollable cards in the Flutter UI. Each card shows: hospital name, distance, specialty, phone number (tappable to call), and a "Navigate" button that opens the device's default maps application with directions to the hospital. |
| **Input** | Hospital search results from FR-018 |
| **Output** | Rendered hospital cards; phone call intent on tap; maps navigation intent on "Navigate" press |
| **Priority** | Must Have (P1) |
| **Milestone** | Week 5 |

---

### 3.5 Session Management and History

#### FR-020 — Informed Consent for Data Storage

| Field       | Detail |
|-------------|--------|
| **ID**      | FR-020 |
| **Feature** | Session Data Storage Consent |
| **Description** | Before the first consultation session and accessible at any time from settings, users are presented with a clear explanation of what data is stored (audio, transcript, metadata), how it is used (personalization via RAG), and how to delete it. Users must explicitly opt-in; the system defaults to no storage if consent is not granted. |
| **Input** | User consent toggle (boolean) |
| **Output** | Consent status stored in user profile; storage behavior changes accordingly |
| **Priority** | Must Have (P1) |
| **Milestone** | Week 2 |

#### FR-021 — Session Recording and Storage

| Field       | Detail |
|-------------|--------|
| **ID**      | FR-021 |
| **Feature** | Session Audio and Transcript Storage |
| **Description** | For consenting users, each consultation session stores: audio file (compressed, encrypted), full text transcript, session metadata (timestamp, duration, triage result, symptom tags). Stored in PostgreSQL (metadata/transcript) and encrypted object storage (audio). |
| **Input** | Completed consultation session with consent flag = true |
| **Output** | Session record created in database; audio file stored in encrypted object storage; session ID returned |
| **Priority** | Should Have (P2) |
| **Milestone** | Week 5–6 |

#### FR-022 — Session History View

| Field       | Detail |
|-------------|--------|
| **ID**      | FR-022 |
| **Feature** | User Session History Screen |
| **Description** | Users can access a history screen listing all past sessions sorted by date descending. Each session entry displays: date/time, primary symptom, triage result (color-coded), and a "View Details" button. Detail view shows full transcript and the triage recommendation. |
| **Input** | User request to view session history; authentication token |
| **Output** | Paginated list of session summaries (20 per page); full session detail on demand |
| **Priority** | Should Have (P2) |
| **Milestone** | Week 6 |

#### FR-023 — Session Deletion

| Field       | Detail |
|-------------|--------|
| **ID**      | FR-023 |
| **Feature** | User-Initiated Session Deletion |
| **Description** | Users can delete individual sessions or all sessions from their history. Deletion is permanent and removes audio files, transcripts, embeddings, and metadata. A confirmation dialog is shown before deletion. |
| **Input** | Session ID (for individual) or "delete all" command; user confirmation |
| **Output** | Session data permanently deleted from all stores; HTTP 204 No Content |
| **Priority** | Must Have (P1) — GDPR/privacy compliance |
| **Milestone** | Week 6 |

---

### 3.6 RAG Personalization

#### FR-024 — Session Embedding Generation

| Field       | Detail |
|-------------|--------|
| **ID**      | FR-024 |
| **Feature** | Post-Session Embedding Creation |
| **Description** | After each completed session (for consenting users), the system generates a vector embedding of the session transcript using an embedding model (e.g., OpenAI text-embedding-ada-002 or local equivalent). The embedding is stored in FAISS with the session ID as metadata. |
| **Input** | Completed session transcript text |
| **Output** | Vector embedding stored in FAISS index; embedding record saved in database |
| **Priority** | Should Have (P2) |
| **Milestone** | Week 5–6 |

#### FR-025 — RAG Context Retrieval at Session Start

| Field       | Detail |
|-------------|--------|
| **ID**      | FR-025 |
| **Feature** | Past Session Context Retrieval |
| **Description** | When a returning user starts a new consultation, the system queries the FAISS index to retrieve the top-3 most semantically relevant past sessions based on the initial symptom query. Retrieved context is injected into the LLM system prompt to personalize responses (e.g., awareness of known conditions, allergies, past symptoms). |
| **Input** | User ID, initial symptom text |
| **Output** | Top-3 relevant session summaries as context strings; injected into LLM system prompt |
| **Priority** | Should Have (P2) |
| **Milestone** | Week 6–7 |

---

## 4. Non-Functional Requirements

### 4.1 Performance Requirements

| ID | Requirement | Target | Measurement Method |
|----|-------------|--------|--------------------|
| NFR-P01 | End-to-end voice response latency (STT → LLM → TTS first audio byte) | ≤ 4 seconds | 95th percentile under simulated load |
| NFR-P02 | STT transcription accuracy (Word Error Rate) | ≥ 90% accuracy (WER ≤ 10%) | Benchmark against labeled test audio dataset |
| NFR-P03 | Symptom understanding rate (LLM correctly identifies primary symptom) | ≥ 80% | Manual evaluation of 100 test cases |
| NFR-P04 | API response time for non-voice endpoints | ≤ 500ms (p95) | Load testing with k6 or Locust |
| NFR-P05 | App launch to first TTS greeting | ≤ 2 seconds on target devices | Measured on mid-range Android device |
| NFR-P06 | Hospital search result delivery | ≤ 2 seconds from GPS acquisition | API timing logs |
| NFR-P07 | Concurrent user sessions supported | ≥ 50 simultaneous sessions (MVP) | Load test |

### 4.2 Usability Requirements

| ID | Requirement | Target |
|----|-------------|--------|
| NFR-U01 | System Usability Scale (SUS) score | ≥ 70 (Good) |
| NFR-U02 | First-time user able to complete a session without instruction | ≤ 5 minutes to first triage recommendation |
| NFR-U03 | Voice-first: no taps required to begin and complete a consultation | 100% of core flow navigable by voice alone |
| NFR-U04 | All UI text meets WCAG 2.1 AA contrast ratios | Verified with accessibility scanner |
| NFR-U05 | On-screen text readable without TTS (accessibility) | All interactions have text equivalents |
| NFR-U06 | Error messages are plain-language, actionable, and non-alarming | UX review sign-off required |
| NFR-U07 | Disclaimer text is always visible during triage result display | Design constraint enforced in UI review |

### 4.3 Reliability and Availability

| ID | Requirement | Target |
|----|-------------|--------|
| NFR-R01 | Backend API uptime | ≥ 99% during MVP evaluation period |
| NFR-R02 | Graceful degradation if LLM API is unavailable | Display maintenance message; do not crash |
| NFR-R03 | Graceful handling of STT engine failure | Fall back to text input automatically |
| NFR-R04 | Data persistence: no session data loss on app background/foreground | Session state persisted in Redis with 24hr TTL |
| NFR-R05 | No single point of failure for emergency detection | Keyword detection operates client-side independent of backend |

### 4.4 Security Requirements

| ID | Requirement | Detail |
|----|-------------|--------|
| NFR-S01 | All API communication encrypted | HTTPS/TLS 1.3 enforced; no plain HTTP |
| NFR-S02 | JWT tokens signed and validated server-side | RS256 algorithm; tokens expire as specified in FR-002 |
| NFR-S03 | Passwords hashed using bcrypt | Minimum cost factor 12 |
| NFR-S04 | Audio files encrypted at rest | AES-256 encryption for stored audio |
| NFR-S05 | PII minimization | Only required user data collected; no unnecessary health data retained |
| NFR-S06 | Refresh token rotation | Used refresh tokens immediately invalidated |
| NFR-S07 | Input sanitization | All user inputs sanitized before LLM injection to prevent prompt injection attacks |
| NFR-S08 | Rate limiting | Authentication endpoints: 10 req/min per IP; general API: 100 req/min per user |
| NFR-S09 | Database credentials stored in environment variables | No hardcoded secrets in codebase |
| NFR-S10 | Audit log for data deletion events | All FR-023 deletion events logged with timestamp and user ID |

### 4.5 Compliance Requirements

| ID | Requirement | Detail |
|----|-------------|--------|
| NFR-C01 | HIPAA-aligned data handling | Health data stored with appropriate safeguards; BAA to be obtained from cloud providers prior to production |
| NFR-C02 | GDPR right to erasure | FR-023 session deletion satisfies "right to be forgotten" for European users |
| NFR-C03 | Informed consent before health data collection | FR-020 consent mechanism required before any session data is stored |
| NFR-C04 | Non-diagnostic disclaimer | FR-014 disclaimer mandatory on all triage output — legal and ethical requirement |
| NFR-C05 | Emergency services disclosure | App must clearly display emergency services number (911 in US) in emergency triage results |
| NFR-C06 | Terms of Service and Privacy Policy | Must be accepted during registration; links accessible from app settings |

### 4.6 Scalability and Maintainability

| ID | Requirement | Detail |
|----|-------------|--------|
| NFR-M01 | Backend containerized with Docker | Enables consistent deployment and horizontal scaling |
| NFR-M02 | API versioned | All endpoints prefixed with `/api/v1/` |
| NFR-M03 | LLM provider abstraction | LangChain abstraction layer allows swapping GPT-4 for LLaMA without API changes |
| NFR-M04 | Vector store abstraction | FAISS used for MVP; Milvus integration path documented |
| NFR-M05 | Code coverage target | ≥ 70% unit test coverage on backend business logic |

---

## 5. API Specification

**Base URL:** `https://api.carebuddy.app/api/v1`
**Authentication:** Bearer JWT in `Authorization` header unless noted
**Content-Type:** `application/json` unless noted

---

### 5.1 Authentication Endpoints

#### POST /auth/register

**Description:** Register a new user account.

**Request Body:**
```json
{
  "email": "string (required, valid email)",
  "password": "string (required, min 8 chars)",
  "full_name": "string (required)",
  "date_of_birth": "string (required, ISO 8601 date, YYYY-MM-DD)",
  "consent_data_storage": "boolean (required)"
}
```

**Response 201 Created:**
```json
{
  "user_id": "uuid",
  "email": "string",
  "full_name": "string",
  "access_token": "string (JWT)",
  "refresh_token": "string",
  "token_type": "Bearer",
  "created_at": "string (ISO 8601 datetime)"
}
```

**Error Codes:**

| HTTP Status | Error Code | Description |
|-------------|------------|-------------|
| 400 | `INVALID_EMAIL` | Email format invalid |
| 400 | `WEAK_PASSWORD` | Password does not meet complexity requirements |
| 409 | `EMAIL_ALREADY_EXISTS` | Email already registered |
| 422 | `VALIDATION_ERROR` | Request body validation failed |

---

#### POST /auth/login

**Description:** Authenticate existing user.

**Request Body:**
```json
{
  "email": "string (required)",
  "password": "string (required)"
}
```

**Response 200 OK:**
```json
{
  "access_token": "string (JWT)",
  "refresh_token": "string",
  "token_type": "Bearer",
  "expires_in": 900
}
```

**Error Codes:**

| HTTP Status | Error Code | Description |
|-------------|------------|-------------|
| 401 | `INVALID_CREDENTIALS` | Email or password incorrect |
| 429 | `RATE_LIMIT_EXCEEDED` | Too many login attempts |

---

#### POST /auth/refresh

**Description:** Obtain a new access token using a valid refresh token.

**Request Body:**
```json
{
  "refresh_token": "string (required)"
}
```

**Response 200 OK:**
```json
{
  "access_token": "string (JWT)",
  "refresh_token": "string",
  "token_type": "Bearer",
  "expires_in": 900
}
```

**Error Codes:**

| HTTP Status | Error Code | Description |
|-------------|------------|-------------|
| 401 | `INVALID_REFRESH_TOKEN` | Token invalid or expired |
| 401 | `TOKEN_REVOKED` | Token has been revoked |

---

#### POST /auth/logout

**Description:** Invalidate the current session's refresh token.

**Request Body:**
```json
{
  "refresh_token": "string (required)"
}
```

**Response 204 No Content**

---

### 5.2 Symptom and Triage Session Endpoints

#### POST /sessions

**Description:** Create a new consultation session. Returns a session ID used for all subsequent session interactions.

**Request Body:**
```json
{
  "user_id": "uuid (derived from JWT, not required in body)",
  "initial_message": "string (optional — first user utterance if available)",
  "location": {
    "latitude": "number (optional)",
    "longitude": "number (optional)"
  }
}
```

**Response 201 Created:**
```json
{
  "session_id": "uuid",
  "status": "active",
  "created_at": "string (ISO 8601 datetime)",
  "context_injected": "boolean (true if RAG context was found and injected)"
}
```

**Error Codes:**

| HTTP Status | Error Code | Description |
|-------------|------------|-------------|
| 401 | `UNAUTHORIZED` | Missing or invalid JWT |
| 500 | `LLM_UNAVAILABLE` | Upstream LLM service unreachable |

---

#### POST /sessions/{session_id}/messages

**Description:** Submit a user message (voice-transcribed or typed text) to the active session. Returns the AI assistant's next response and optionally a triage result if sufficient information has been gathered.

**Request Body:**
```json
{
  "content": "string (required — user message text)",
  "input_type": "string (enum: 'voice' | 'text' | 'button')",
  "audio_duration_seconds": "number (optional — if input_type is 'voice')"
}
```

**Response 200 OK:**
```json
{
  "message_id": "uuid",
  "session_id": "uuid",
  "role": "assistant",
  "content": "string (assistant response text)",
  "tts_text": "string (text to be synthesized; may differ slightly for TTS optimization)",
  "quick_reply_options": ["string"] ,
  "triage_result": {
    "level": "string (enum: 'EMERGENCY' | 'VISIT_HOSPITAL' | 'HOME_CARE' | null)",
    "explanation": "string | null",
    "next_steps": ["string"],
    "disclaimer": "string (non-diagnostic disclaimer)",
    "emergency_keywords_detected": ["string"]
  },
  "session_complete": "boolean",
  "timestamp": "string (ISO 8601 datetime)"
}
```

**Note:** `triage_result` is `null` during symptom gathering turns and populated only when the engine produces a recommendation.

**Error Codes:**

| HTTP Status | Error Code | Description |
|-------------|------------|-------------|
| 400 | `SESSION_CLOSED` | Session already completed or expired |
| 404 | `SESSION_NOT_FOUND` | Session ID not found |
| 401 | `UNAUTHORIZED` | JWT invalid or session belongs to different user |

---

#### POST /sessions/{session_id}/audio

**Description:** Upload a raw audio segment for STT processing. Returns transcription. (Used when client-side STT is not available or as a fallback.)

**Content-Type:** `multipart/form-data`

**Request Body:**
```
audio_file: binary (WAV or WebM format, max 30 seconds)
language: string (default: "en")
```

**Response 200 OK:**
```json
{
  "transcription": "string",
  "confidence": "number (0.0 – 1.0)",
  "language_detected": "string",
  "duration_seconds": "number",
  "emergency_keywords_detected": ["string"]
}
```

**Error Codes:**

| HTTP Status | Error Code | Description |
|-------------|------------|-------------|
| 400 | `INVALID_AUDIO_FORMAT` | Unsupported audio format |
| 400 | `AUDIO_TOO_LONG` | Audio exceeds 30-second limit |
| 503 | `STT_SERVICE_UNAVAILABLE` | STT engine not reachable |

---

#### GET /sessions/{session_id}

**Description:** Retrieve full details of a specific session including all messages and triage result.

**Response 200 OK:**
```json
{
  "session_id": "uuid",
  "user_id": "uuid",
  "status": "string (enum: 'active' | 'completed' | 'expired')",
  "triage_result": {
    "level": "string | null",
    "explanation": "string | null",
    "next_steps": ["string"],
    "disclaimer": "string"
  },
  "messages": [
    {
      "message_id": "uuid",
      "role": "string (enum: 'user' | 'assistant')",
      "content": "string",
      "input_type": "string | null",
      "timestamp": "string"
    }
  ],
  "started_at": "string",
  "completed_at": "string | null",
  "duration_seconds": "number | null"
}
```

---

#### GET /sessions

**Description:** List all sessions for the authenticated user (paginated).

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `page` | integer | 1 | Page number |
| `per_page` | integer | 20 | Results per page (max 50) |
| `sort` | string | `created_at_desc` | Sort order |

**Response 200 OK:**
```json
{
  "sessions": [
    {
      "session_id": "uuid",
      "primary_symptom": "string",
      "triage_level": "string | null",
      "status": "string",
      "created_at": "string",
      "duration_seconds": "number | null"
    }
  ],
  "pagination": {
    "page": 1,
    "per_page": 20,
    "total_count": 47,
    "total_pages": 3
  }
}
```

---

#### DELETE /sessions/{session_id}

**Description:** Permanently delete a session and all associated data (transcript, audio, embedding).

**Response 204 No Content**

**Error Codes:**

| HTTP Status | Error Code | Description |
|-------------|------------|-------------|
| 404 | `SESSION_NOT_FOUND` | Session not found |
| 403 | `FORBIDDEN` | Session belongs to a different user |

---

### 5.3 Hospital Search Endpoints

#### GET /hospitals/nearby

**Description:** Return a ranked list of nearby medical facilities based on user coordinates and triage level.

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `latitude` | number | Yes | User GPS latitude |
| `longitude` | number | Yes | User GPS longitude |
| `triage_level` | string | Yes | `EMERGENCY` or `VISIT_HOSPITAL` |
| `radius_km` | number | No | Search radius (default: 10, max: 50) |
| `limit` | integer | No | Max results (default: 5, max: 10) |

**Response 200 OK:**
```json
{
  "hospitals": [
    {
      "hospital_id": "string",
      "name": "string",
      "address": "string",
      "distance_km": "number",
      "phone": "string",
      "specialties": ["string"],
      "has_emergency_room": "boolean",
      "operating_hours": "string",
      "latitude": "number",
      "longitude": "number",
      "maps_url": "string (deep link to maps app)"
    }
  ],
  "search_radius_km": "number",
  "user_location": {
    "latitude": "number",
    "longitude": "number"
  }
}
```

**Error Codes:**

| HTTP Status | Error Code | Description |
|-------------|------------|-------------|
| 400 | `INVALID_COORDINATES` | Latitude/longitude out of valid range |
| 400 | `INVALID_TRIAGE_LEVEL` | Triage level not a valid enum value |
| 503 | `MAPS_SERVICE_UNAVAILABLE` | Upstream maps API unreachable |

---

### 5.4 User Profile Endpoints

#### GET /users/me

**Description:** Retrieve the authenticated user's profile.

**Response 200 OK:**
```json
{
  "user_id": "uuid",
  "email": "string",
  "full_name": "string",
  "date_of_birth": "string (YYYY-MM-DD)",
  "consent_data_storage": "boolean",
  "guardians": [
    {
      "guardian_id": "uuid",
      "name": "string",
      "phone": "string",
      "relationship": "string"
    }
  ],
  "created_at": "string",
  "session_count": "integer"
}
```

---

#### PATCH /users/me

**Description:** Update user profile fields (partial update).

**Request Body:**
```json
{
  "full_name": "string (optional)",
  "consent_data_storage": "boolean (optional)",
  "guardians": [
    {
      "name": "string",
      "phone": "string",
      "relationship": "string"
    }
  ]
}
```

**Response 200 OK:** Returns updated user profile (same schema as GET /users/me)

---

#### DELETE /users/me

**Description:** Permanently delete the user account and all associated data. Satisfies GDPR right to erasure.

**Request Body:**
```json
{
  "password": "string (required for confirmation)"
}
```

**Response 204 No Content**

---

### 5.5 TTS Synthesis Endpoint

#### POST /tts/synthesize

**Description:** Synthesize speech from text using the configured TTS provider. Returns a streaming audio response.

**Request Body:**
```json
{
  "text": "string (required, max 500 chars)",
  "voice_id": "string (optional, defaults to configured CareBuddy voice)",
  "speed": "number (optional, 0.5–2.0, default 1.0)"
}
```

**Response 200 OK:**
- `Content-Type: audio/mpeg`
- Body: binary audio stream (MP3)

**Error Codes:**

| HTTP Status | Error Code | Description |
|-------------|------------|-------------|
| 400 | `TEXT_TOO_LONG` | Text exceeds 500 character limit |
| 503 | `TTS_SERVICE_UNAVAILABLE` | Upstream TTS engine unreachable |

---

## 6. Data Models

### 6.1 User

Stores registered user identity, preferences, and configuration.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `user_id` | UUID | PRIMARY KEY, DEFAULT gen_random_uuid() | Unique user identifier |
| `email` | VARCHAR(255) | UNIQUE, NOT NULL | User email address |
| `password_hash` | VARCHAR(255) | NOT NULL | bcrypt hash of password |
| `full_name` | VARCHAR(255) | NOT NULL | Display name |
| `date_of_birth` | DATE | NOT NULL | Used for age verification |
| `consent_data_storage` | BOOLEAN | NOT NULL, DEFAULT FALSE | Consent to store session data |
| `consent_granted_at` | TIMESTAMPTZ | NULLABLE | Timestamp consent was given |
| `is_active` | BOOLEAN | NOT NULL, DEFAULT TRUE | Soft delete / account disable flag |
| `created_at` | TIMESTAMPTZ | NOT NULL, DEFAULT NOW() | Account creation timestamp |
| `updated_at` | TIMESTAMPTZ | NOT NULL, DEFAULT NOW() | Last update timestamp |

---

### 6.2 Guardian

Stores emergency contact(s) configured by a user.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `guardian_id` | UUID | PRIMARY KEY | Unique guardian record identifier |
| `user_id` | UUID | FOREIGN KEY → User.user_id | Owning user |
| `name` | VARCHAR(255) | NOT NULL | Guardian's name |
| `phone` | VARCHAR(20) | NOT NULL | E.164 format phone number |
| `relationship` | VARCHAR(100) | NULLABLE | e.g., "spouse", "parent" |
| `created_at` | TIMESTAMPTZ | NOT NULL, DEFAULT NOW() | Record creation timestamp |

---

### 6.3 Session

Represents a single consultation session from start to triage result.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `session_id` | UUID | PRIMARY KEY | Unique session identifier |
| `user_id` | UUID | FOREIGN KEY → User.user_id | Owning user |
| `status` | VARCHAR(20) | NOT NULL, CHECK IN ('active','completed','expired') | Current session status |
| `triage_level` | VARCHAR(20) | NULLABLE, CHECK IN ('EMERGENCY','VISIT_HOSPITAL','HOME_CARE') | Final triage recommendation |
| `triage_explanation` | TEXT | NULLABLE | Plain-language explanation of recommendation |
| `triage_next_steps` | JSONB | NULLABLE | Array of recommended actions |
| `primary_symptom_tag` | VARCHAR(255) | NULLABLE | Extracted primary symptom label |
| `symptom_tags` | JSONB | NULLABLE | Array of all identified symptom tags |
| `emergency_keywords` | JSONB | NULLABLE | Keywords that triggered emergency detection |
| `audio_file_path` | TEXT | NULLABLE | Encrypted object storage path |
| `started_at` | TIMESTAMPTZ | NOT NULL, DEFAULT NOW() | Session start time |
| `completed_at` | TIMESTAMPTZ | NULLABLE | Session completion time |
| `duration_seconds` | INTEGER | NULLABLE | Total session duration |
| `location_lat` | DECIMAL(9,6) | NULLABLE | User GPS latitude at session start |
| `location_lng` | DECIMAL(9,6) | NULLABLE | User GPS longitude at session start |

---

### 6.4 Message

Stores individual conversational turns within a session.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `message_id` | UUID | PRIMARY KEY | Unique message identifier |
| `session_id` | UUID | FOREIGN KEY → Session.session_id, CASCADE DELETE | Owning session |
| `role` | VARCHAR(20) | NOT NULL, CHECK IN ('user', 'assistant') | Speaker role |
| `content` | TEXT | NOT NULL | Message text content |
| `input_type` | VARCHAR(20) | NULLABLE, CHECK IN ('voice','text','button') | How user input was provided |
| `audio_duration_seconds` | DECIMAL(6,2) | NULLABLE | Duration of voice input if applicable |
| `token_count` | INTEGER | NULLABLE | LLM token count for cost tracking |
| `created_at` | TIMESTAMPTZ | NOT NULL, DEFAULT NOW() | Message timestamp |

---

### 6.5 Hospital

Stores hospital/clinic data for recommendation. Seeded from Maps API or curated dataset.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `hospital_id` | VARCHAR(100) | PRIMARY KEY | Identifier (from Maps API or internal) |
| `name` | VARCHAR(500) | NOT NULL | Facility name |
| `address` | TEXT | NOT NULL | Full address string |
| `latitude` | DECIMAL(9,6) | NOT NULL | GPS latitude |
| `longitude` | DECIMAL(9,6) | NOT NULL | GPS longitude |
| `phone` | VARCHAR(20) | NULLABLE | Contact phone number |
| `has_emergency_room` | BOOLEAN | NOT NULL, DEFAULT FALSE | Whether ER is available |
| `specialties` | JSONB | NULLABLE | Array of specialty strings |
| `operating_hours` | JSONB | NULLABLE | Structured operating hours by day |
| `maps_url` | TEXT | NULLABLE | Deep link for maps navigation |
| `last_verified_at` | TIMESTAMPTZ | NULLABLE | Last data freshness check |

---

### 6.6 Embedding

Stores metadata about session embeddings stored in FAISS vector index.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `embedding_id` | UUID | PRIMARY KEY | Unique embedding record |
| `session_id` | UUID | FOREIGN KEY → Session.session_id, CASCADE DELETE | Associated session |
| `user_id` | UUID | FOREIGN KEY → User.user_id | Owning user (for fast lookup) |
| `faiss_index_id` | BIGINT | NOT NULL | Integer ID within the FAISS flat index |
| `model_version` | VARCHAR(100) | NOT NULL | Embedding model identifier (for reindexing) |
| `embedding_text_preview` | TEXT | NULLABLE | First 200 chars of embedded text (for debugging) |
| `created_at` | TIMESTAMPTZ | NOT NULL, DEFAULT NOW() | Embedding creation timestamp |

---

### 6.7 Refresh Token

Manages JWT refresh token lifecycle including rotation and revocation.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `token_id` | UUID | PRIMARY KEY | Unique token record |
| `user_id` | UUID | FOREIGN KEY → User.user_id | Owning user |
| `token_hash` | VARCHAR(255) | UNIQUE, NOT NULL | SHA-256 hash of the refresh token |
| `expires_at` | TIMESTAMPTZ | NOT NULL | Token expiry timestamp |
| `revoked` | BOOLEAN | NOT NULL, DEFAULT FALSE | Whether token has been revoked |
| `created_at` | TIMESTAMPTZ | NOT NULL, DEFAULT NOW() | Token issuance timestamp |

---

## 7. System Architecture Overview

### 7.1 Component Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                        Flutter Mobile App                        │
│                                                                  │
│  ┌──────────┐  ┌─────────────┐  ┌──────────────┐  ┌─────────┐ │
│  │ Voice UI │  │ Chat Screen │  │ Hospital List│  │ History │ │
│  │(STT/TTS) │  │ (Messages)  │  │   Screen     │  │ Screen  │ │
│  └────┬─────┘  └──────┬──────┘  └──────┬───────┘  └────┬────┘ │
└───────┼───────────────┼────────────────┼───────────────┼───────┘
        │               │                │               │
        │         HTTPS / REST API       │               │
        └───────────────┼────────────────┘               │
                        ▼                                 │
┌─────────────────────────────────────────────────────────────────┐
│                    FastAPI Backend (Docker)                       │
│                                                                  │
│  ┌───────────┐  ┌──────────────┐  ┌──────────┐  ┌───────────┐ │
│  │  Auth     │  │  Session /   │  │ Hospital │  │  Profile  │ │
│  │  Router   │  │  Message API │  │  Router  │  │  Router   │ │
│  └─────┬─────┘  └──────┬───────┘  └────┬─────┘  └─────┬─────┘ │
│        └───────────────┼───────────────┼───────────────┘        │
│                        │               │                         │
│         ┌──────────────┼───────┐       │                         │
│         ▼              ▼       ▼       ▼                         │
│  ┌──────────┐  ┌─────────────┐  ┌──────────────┐               │
│  │ LangChain│  │ STT Service │  │ Maps Service │               │
│  │  Agent   │  │ (Whisper)   │  │ (Google API) │               │
│  └────┬─────┘  └─────────────┘  └──────────────┘               │
│       │                                                          │
│  ┌────┴────────┐  ┌─────────────────┐                          │
│  │ LLM Client  │  │  RAG Retriever  │                          │
│  │(OpenAI/LLaMA│  │  (FAISS Query)  │                          │
│  └─────────────┘  └────────┬────────┘                          │
│                             │                                    │
└─────────────────────────────┼────────────────────────────────────┘
                              │
          ┌───────────────────┼──────────────────┐
          ▼                   ▼                  ▼
   ┌─────────────┐    ┌──────────────┐   ┌────────────┐
   │ PostgreSQL  │    │    Redis     │   │   FAISS    │
   │  (Primary   │    │  (Session    │   │  (Vector   │
   │  Database)  │    │   Cache)     │   │   Index)   │
   └─────────────┘    └──────────────┘   └────────────┘
```

### 7.2 Request Flow — Consultation Session

The following describes the full data flow for a standard voice consultation turn:

1. **User speaks** → Flutter app captures audio via device microphone
2. **Client-side STT** (Whisper or Google STT SDK) converts audio to text in near-real-time; transcription displayed on screen
3. **Emergency keyword check** — client-side rule engine scans transcription immediately; if keyword matched, jump to step 8a
4. **POST /sessions/{id}/messages** — transcribed text sent to FastAPI backend
5. **Backend session service** retrieves session state from Redis; validates user and session
6. **RAG retrieval** — if first turn of session or configured, FAISS queried for relevant past session context
7. **LangChain agent** constructs prompt with: system instructions + ICD-10 knowledge context + RAG context + conversation history + new user message
8. **LLM call** — prompt sent to OpenAI GPT or LLaMA; response streamed back
   - **8a. Emergency path** — if keywords detected client-side OR LLM returns EMERGENCY classification: triage_level = EMERGENCY, skip remaining gathering turns
9. **Response assembled** — assistant message, quick reply options, triage result (if ready), TTS text
10. **Response returned to client** — Flutter app receives JSON response
11. **TTS synthesis** — TTS text sent to ElevenLabs/Google TTS (either via `/tts/synthesize` endpoint or direct client-side SDK call); audio streamed to speaker
12. **Microphone re-activated** — after TTS playback completes, listening cycle restarts (FR-007)
13. **Session completion** — when triage result is produced: session status updated to "completed"; if consent given, session stored and embedding generated asynchronously

### 7.3 Emergency Detection Flow

```
STT Output ──► Keyword Rule Engine (client-side, synchronous)
                        │
              ┌─────────┴──────────┐
              │ Keywords detected? │
              └─────────┬──────────┘
                  YES   │   NO
                   ┌────┘   └──────► Normal LLM flow
                   ▼
         Immediate EMERGENCY UI
                   │
         ┌─────────┴─────────┐
         │ Offer Guardian    │
         │ Notification      │
         └─────────┬─────────┘
                   │
         Show Emergency Services Info
         (911, local ER directions)
```

### 7.4 Technology Stack Summary

| Layer | Technology | Purpose |
|-------|------------|---------|
| Mobile Client | Flutter (Dart) | Cross-platform iOS/Android app |
| Backend Framework | FastAPI (Python) | REST API, async request handling |
| Primary Database | PostgreSQL 15 | Persistent relational data storage |
| Cache / Session Store | Redis 7 | Active session state, token blocklist |
| LLM Orchestration | LangChain | Prompt management, chain orchestration |
| LLM Provider | OpenAI GPT-4 / LLaMA | Natural language understanding and reasoning |
| STT Engine | Whisper / Google STT | Speech to text transcription |
| TTS Engine | ElevenLabs / Google TTS | Text to speech synthesis |
| Vector Store | FAISS | Embedding storage and similarity search |
| Containerization | Docker / Docker Compose | Environment consistency, deployment |
| Maps / Location | Google Maps / Places API | Hospital geosearch and navigation |

---

## 8. Constraints and Exclusions

### 8.1 Explicit MVP Exclusions

The following features and capabilities are **out of scope** for the MVP sprint and must not be developed without explicit scope change approval:

| Excluded Feature | Reason / Future Phase |
|------------------|----------------------|
| Medical Diagnosis | Legally and ethically prohibited; CareBuddy is a triage tool only |
| Prescription or Medication Recommendations | Requires licensed medical professional; out of scope |
| Multi-Language Support | English only for MVP; Phase 2 consideration |
| Offline Mode | Requires on-device LLM; architectural complexity beyond MVP |
| EHR / Clinical System Integration | Regulatory complexity (HL7 FHIR); Phase 3 |
| Live Physician or Telemedicine Connection | Third-party integration complexity; Phase 2 |
| Pediatric Specialized Flow | Requires specialist medical review; Phase 2 |
| Geriatric Specialized Flow | Requires specialist medical review; Phase 2 |
| Mental Health / Crisis Intervention Flow | Requires specialized safety protocols; post-MVP |
| Insurance / Billing Features | Business model decision; Phase 3 |
| Wearable Device Integration | Hardware dependency; Phase 2 |
| Symptom Tracking Dashboard / Analytics | Data visualization layer; Phase 2 |
| Social / Sharing Features | Not aligned with MVP goals |
| Multi-User / Family Account Management | Account model complexity; Phase 2 |
| Admin Dashboard | Internal tooling; Sprint 2 |
| Automated Appointment Booking | Third-party calendar/EHR API; Phase 3 |

### 8.2 Technical Constraints

- FAISS is used as a single-node in-memory vector store in MVP. It does not support distributed operation. Migration to Milvus is planned for Phase 2 to support scale.
- LLM hallucination risk: all LLM outputs are post-processed with a confidence check and fallback to conservative triage recommendation ("Visit Hospital") if output confidence is low.
- Audio files are limited to 30 seconds per STT submission to control costs and latency.
- The emergency keyword list is curated manually at MVP. A machine learning-based intent classifier is planned for Phase 2.
- Guardian notification in MVP is SMS-only (via a third-party SMS provider such as Twilio). Push notifications require FCM/APNS integration, planned for Phase 2.

### 8.3 Legal and Ethical Constraints

- CareBuddy must not position itself or be marketed as a diagnostic tool.
- The non-diagnostic disclaimer (FR-014, NFR-C04) is a hard requirement and cannot be removed or diminished without legal review.
- Emergency services contact information (local 911 equivalent) must always be prominently shown alongside EMERGENCY triage results — the app must never be the sole means of emergency response.
- User health data may not be used for training AI models without separate, explicit, informed consent beyond the general data storage consent.

---

## 9. Milestone Mapping

### 9.1 Sprint Overview

| Week | Phase | Primary Focus |
|------|-------|---------------|
| W0 | Pre-Sprint | Project setup, environment provisioning, architecture finalization |
| W1 | Foundation | Auth system, database schema, project scaffolding |
| W2 | Foundation | User profile, consent management, API skeleton |
| W3 | Core Voice | STT/TTS pipeline, voice UI, app launch flow |
| W4 | Intelligence | LLM integration, symptom collection flow, triage engine |
| W5 | Location & Storage | Hospital search, session storage, GPS integration |
| W6 | Personalization | RAG pipeline, session history UI, guardian notification |
| W7 | Integration & Polish | End-to-end testing, performance tuning, UI polish |
| W8 | QA & Launch Prep | Bug fixes, SUS testing, deployment, documentation |

---

### 9.2 Detailed Milestone-to-Requirement Mapping

#### Week 0 — Pre-Sprint Setup

| Task | Deliverable | Owner |
|------|-------------|-------|
| Infrastructure provisioning (Docker, PostgreSQL, Redis) | Dev environment running locally | Jihyuk Lee |
| API key acquisition (OpenAI, ElevenLabs, Google Maps) | Keys stored in secret manager | Jihyuk Lee |
| Flutter project scaffold | Blank Flutter app with project structure | Patience |
| FastAPI project scaffold | API with health check endpoint | Jihyuk Lee |
| Architecture document review | This SRS approved by team | All |

**Requirements Addressed:** None (setup only)

---

#### Week 1 — Authentication and Database Foundation

| Task | Deliverable | Owner | FRs Addressed |
|------|-------------|-------|----------------|
| Database schema creation | PostgreSQL migrations for all tables | Jihyuk Lee | FR-001 to FR-005, FR-020 |
| User registration endpoint | `POST /auth/register` working | Jihyuk Lee | FR-001 |
| User login endpoint | `POST /auth/login` with JWT | Jihyuk Lee | FR-002 |
| Token refresh endpoint | `POST /auth/refresh` | Jihyuk Lee | FR-003 |
| Logout endpoint | `POST /auth/logout` with Redis blocklist | Jihyuk Lee | FR-004 |
| Flutter auth screens | Login, Register UI | Patience | FR-001, FR-002 |

**Requirements Addressed:** FR-001, FR-002, FR-003, FR-004

---

#### Week 2 — User Profile and Consent Management

| Task | Deliverable | Owner | FRs Addressed |
|------|-------------|-------|----------------|
| User profile endpoints | `GET/PATCH /users/me` | Jihyuk Lee | FR-005 |
| Consent management UI | Consent toggle, Privacy Policy screen | Patience | FR-020 |
| Guardian contact setup API | Guardian CRUD in user profile | Jihyuk Lee | FR-005 |
| Terms of Service screen | ToS display and acceptance | Patience | NFR-C06 |
| Redis session caching | Session state management in Redis | Jihyuk Lee | NFR-R04 |

**Requirements Addressed:** FR-003, FR-004, FR-005, FR-020

---

#### Week 3 — Voice Pipeline and Core UI

| Task | Deliverable | Owner | FRs Addressed |
|------|-------------|-------|----------------|
| Whisper STT integration | Audio → text working in backend | Eojin Kim | FR-008 |
| ElevenLabs / Google TTS integration | Text → audio stream working | Eojin Kim | FR-009 |
| Flutter microphone capture | Audio recording from device | Patience / Eojin Kim | FR-007, FR-008 |
| App launch TTS greeting | Auto-play greeting on screen open | Patience / Eojin Kim | FR-006 |
| Auto-listen after TTS | Mic activates after system speaks | Eojin Kim | FR-007 |
| Live STT transcript display | Real-time text on screen while speaking | Patience | FR-008 |
| Text input fallback | Keyboard input mode | Patience | FR-010 |
| STT audio upload endpoint | `POST /sessions/{id}/audio` | Eojin Kim / Jihyuk Lee | FR-008 |

**Requirements Addressed:** FR-006, FR-007, FR-008, FR-009, FR-010

---

#### Week 4 — LLM Integration and Triage Engine

| Task | Deliverable | Owner | FRs Addressed |
|------|-------------|-------|----------------|
| LangChain agent setup | Prompt chain for symptom gathering | Patience / Eojin Kim | FR-012 |
| LLM provider integration | OpenAI GPT-4 or LLaMA connected | Patience | FR-012, FR-013 |
| ICD-10 knowledge base integration | Medical knowledge embedded in prompt | Muruga | FR-013 |
| Session message endpoint | `POST /sessions/{id}/messages` | Jihyuk Lee | FR-012 |
| Triage recommendation logic | Three-level output with explanation | Patience / Muruga | FR-013 |
| Non-diagnostic disclaimer | Disclaimer in all triage outputs | Patience | FR-014 |
| Emergency keyword detection | Client-side and server-side keyword scan | Eojin Kim | FR-015 |
| Quick-reply button rendering | Button options in chat UI | Patience | FR-011 |
| Session creation endpoint | `POST /sessions` | Jihyuk Lee | FR-012 |

**Requirements Addressed:** FR-011, FR-012, FR-013, FR-014, FR-015

---

#### Week 5 — Hospital Search and Session Storage

| Task | Deliverable | Owner | FRs Addressed |
|------|-------------|-------|----------------|
| GPS location acquisition | Flutter GPS permission + coordinates | Patience | FR-017 |
| Hospital search endpoint | `GET /hospitals/nearby` | Jihyuk Lee | FR-018 |
| Google Maps API integration | Nearby hospital search | Jihyuk Lee | FR-018 |
| Hospital card UI | Scrollable hospital list with call/navigate | Patience | FR-019 |
| Session storage (transcript) | PostgreSQL session + message persistence | Jihyuk Lee | FR-021 |
| Audio file storage (encrypted) | Encrypted audio object storage | Jihyuk Lee | FR-021 |
| Session creation on flow start | Auto-create session on consultation begin | Jihyuk Lee | FR-021 |
| Session embedding generation | Async post-session FAISS indexing | Muruga | FR-024 |

**Requirements Addressed:** FR-017, FR-018, FR-019, FR-021, FR-024

---

#### Week 6 — RAG Personalization, History, and Guardian Notification

| Task | Deliverable | Owner | FRs Addressed |
|------|-------------|-------|----------------|
| FAISS index setup | Vector store initialized, persisted to disk | Muruga | FR-024, FR-025 |
| RAG retrieval at session start | Top-3 context injection into LLM prompt | Patience / Muruga | FR-025 |
| Session history API | `GET /sessions` (paginated) | Jihyuk Lee | FR-022 |
| Session detail API | `GET /sessions/{id}` | Jihyuk Lee | FR-022 |
| Session history UI | History list + detail view in Flutter | Patience | FR-022 |
| Session deletion (API + UI) | `DELETE /sessions/{id}` + confirm UI | Jihyuk Lee / Patience | FR-023 |
| Guardian notification (SMS) | Twilio SMS dispatch on emergency confirm | Jihyuk Lee | FR-016 |
| Emergency notification UI | Emergency screen with guardian prompt | Patience | FR-016 |

**Requirements Addressed:** FR-016, FR-022, FR-023, FR-024, FR-025

---

#### Week 7 — Integration Testing and Performance Tuning

| Task | Deliverable | Owner | FRs Addressed |
|------|-------------|-------|----------------|
| End-to-end voice session test | Full flow: launch → triage → hospital | All | All core FRs |
| Latency profiling | Identify and reduce bottlenecks to meet ≤4s | Eojin Kim / Jihyuk Lee | NFR-P01 |
| STT accuracy benchmark | WER measured against test dataset | Eojin Kim | NFR-P02 |
| LLM symptom understanding test | 100-case evaluation | Patience / Muruga | NFR-P03 |
| Security review | JWT, input sanitization, rate limiting | Jihyuk Lee | NFR-S01 to NFR-S10 |
| Accessibility review | Contrast ratios, text alternatives | Patience | NFR-U04, NFR-U05 |
| Load testing | k6/Locust against API (50 concurrent) | Jihyuk Lee | NFR-P07 |

**Requirements Addressed:** All NFRs validated

---

#### Week 8 — QA, SUS Testing, and Launch Preparation

| Task | Deliverable | Owner | FRs Addressed |
|------|-------------|-------|----------------|
| SUS usability test (n ≥ 10) | SUS score ≥ 70 validated | Patience / All | NFR-U01 |
| Bug fix sprint | Critical and high severity bugs resolved | All | All |
| Docker production deployment | Docker Compose production config | Jihyuk Lee | NFR-M01 |
| Compliance review | HIPAA/GDPR checklist completed | Jihyuk Lee | NFR-C01 to NFR-C06 |
| API documentation | OpenAPI / Swagger docs auto-generated | Jihyuk Lee | NFR-M02 |
| Final stakeholder demo | Live demo of full MVP | All | All |
| SRS document finalized | This document updated with any deviations | All | All |

**Requirements Addressed:** Validation of all requirements

---

### 9.3 Functional Requirements Status Tracker

| FR ID | Feature | Priority | Milestone Week | Owner |
|-------|---------|----------|----------------|-------|
| FR-001 | User Registration | P1 | W1 | Jihyuk Lee |
| FR-002 | User Login | P1 | W1 | Jihyuk Lee |
| FR-003 | Token Refresh | P1 | W1–2 | Jihyuk Lee |
| FR-004 | User Logout | P1 | W1–2 | Jihyuk Lee |
| FR-005 | Guardian Contact Setup | P2 | W2 | Jihyuk Lee / Patience |
| FR-006 | TTS Launch Greeting | P1 | W3 | Eojin Kim / Patience |
| FR-007 | Auto STT Activation | P1 | W3 | Eojin Kim |
| FR-008 | Real-Time STT | P1 | W3 | Eojin Kim |
| FR-009 | Low-Latency TTS | P1 | W3 | Eojin Kim |
| FR-010 | Text Input Fallback | P1 | W3 | Patience |
| FR-011 | Quick-Reply Buttons | P1 | W3–4 | Patience |
| FR-012 | Guided Symptom Intake | P1 | W4 | Patience / Muruga |
| FR-013 | Triage Recommendation | P1 | W4–5 | Patience / Muruga |
| FR-014 | Non-Diagnostic Disclaimer | P1 | W4 | Patience |
| FR-015 | Emergency Keyword Detection | P1 | W4 | Eojin Kim |
| FR-016 | Guardian Notification | P2 | W6 | Jihyuk Lee |
| FR-017 | GPS Location Acquisition | P1 | W5 | Patience |
| FR-018 | Nearby Hospital Search | P1 | W5 | Jihyuk Lee |
| FR-019 | Hospital Card UI and Navigation | P1 | W5 | Patience |
| FR-020 | Data Storage Consent | P1 | W2 | Patience / Jihyuk Lee |
| FR-021 | Session Recording and Storage | P2 | W5–6 | Jihyuk Lee |
| FR-022 | Session History View | P2 | W6 | Patience / Jihyuk Lee |
| FR-023 | Session Deletion | P1 | W6 | Jihyuk Lee / Patience |
| FR-024 | Session Embedding Generation | P2 | W5–6 | Muruga |
| FR-025 | RAG Context Retrieval | P2 | W6–7 | Patience / Muruga |

---

*End of Software Requirements Specification — CareBuddy MVP v1.0.0*

*This document is the controlling specification for CareBuddy MVP Phase 1. Any changes to scope, priority, or architectural decisions must be reflected in a revised version of this document and approved by the Project Manager (Jihyuk Lee) before implementation begins.*

