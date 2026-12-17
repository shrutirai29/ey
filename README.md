# FIELDPROOF AI
### Voice & Vision Copilot for Frontline Field Workers

**EY Techathon 7.0 — Challenge II: AI for Every Worker**  
**Team:** Alpha | **Member:** Shruti Rai  
**Tagline:** *Capture Better. Validate Smarter. Report with Confidence.*

---

## Overview
Frontline workers across India's utilities, infrastructure, manufacturing, and field-service sectors rely on smartphones, paper checklists, and spoken observations to document complex inspections. In noisy, unpredictable environments, blurred photos, skipped checklist items, and conflicting notes reduce report reliability.

**FIELDPROOF AI** is a multilingual voice-and-vision copilot built for an organizer-defined service task. It guides workers step by step in Indian languages and code-mixed speech, links every extracted fact to its original evidence (**Evidence Passport**), detects missing, blurred, or contradictory inputs in real time, applies deterministic TypeScript validation rules, and generates a structured **Living Task Dossier** for qualified human expert review.

## Submission Artifacts
- **Proposal Document (PDF):** [`FIELDPROOF_AI_EY_Techathon_7_Proposal.pdf`](./FIELDPROOF_AI_EY_Techathon_7_Proposal.pdf)
- **Product Film (2:45, 1080p):** [Watch on YouTube](https://youtu.be/jyAlUAyRwRo) (`FIELDPROOF_AI_EY_Techathon_7.mp4`)
- **Subtitles:** [`FIELDPROOF_AI_subtitles.srt`](./FIELDPROOF_AI_subtitles.srt)
- **Narration Script & Edit Plan:** [`FIELDPROOF_AI_narration_script.md`](./FIELDPROOF_AI_narration_script.md) · [`FIELDPROOF_AI_scene_edit_plan.md`](./FIELDPROOF_AI_scene_edit_plan.md)

## Key Innovations
1. **Multilingual Voice Copilot:** Supports English, Hindi, Gujarati, Marathi, and natural code-mixed speech while maintaining task state.
2. **Evidence Passport:** Links every material observation to a unique Evidence ID (`EV-01`, `EV-02`, etc.) and its originating photo, document, or audio timestamp.
3. **Cross-Modal Consistency Engine:** Flags blurred/unreadable images, missing mandatory observations, and contradictions between voice notes and forms.
4. **Next Best Action Engine:** Provides clear, actionable recovery steps rather than generic error messages.
5. **Deterministic Protocol Validation:** Executes organizer-supplied rules and calculations in TypeScript—never allowing an LLM to invent technical rules.
6. **Field Replay & Expert Connect:** Preserves a chronological audit trail and escalates regulated safety/engineering decisions to qualified human experts.

## Proposed Architecture
- **Frontend:** React, Vite, Tailwind CSS
- **Backend:** Node.js, Express, TypeScript
- **Database & Storage:** PostgreSQL + Secure Object Storage
- **Speech & Vision:** Indian-language STT/TTS + Multimodal LLM / Computer Vision
- **Validation & Reporting:** Deterministic TypeScript Rule Engine + JSON/PDF Dossier Export

## Authority & Safety Boundary
FIELDPROOF AI never fabricates missing observations and never certifies electrical safety, structural safety, feasibility, medical, legal, or financial conclusions. All professional decisions remain under qualified human expert supervision.
