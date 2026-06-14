# Clinic Voice Agent — Project Spec

> Phone-based appointment-scheduling voice agent for a multi-provider clinic,
> plus a custom evaluation harness. Portfolio project for a voice-agent product
> role; secondary goal is to learn real-time voice-agent engineering in depth.

---

## 1. Goals & success criteria

**What it is:** an inbound phone agent that can book, reschedule, and cancel
appointments across several providers, answer logistics questions, and escalate
when out of scope — built on a Pipecat pipeline with Twilio telephony.

**Why this project:** the centerpiece is not the agent but the **evaluation
harness** around it (LLM-driven simulated callers + per-turn scoring + an
ablation study). That is the differentiator for voice-agent product companies.

**Done when all of these exist:**
- [ ] A working agent reachable on a real phone number that completes bookings.
- [ ] A custom eval harness that drives synthetic callers and scores each run.
- [ ] An ablation study (STT × turn-detection × TTS) with a results table.
- [ ] A clean repo: README + architecture diagram, a ~60s demo recording,
      and a short writeup/blog with real latency and task-success numbers.

**Headline metric targets:** full round-trip response latency under ~800 ms
(p95); deterministic task-success rate on the booking outcome.

---

## 2. Scope

**In scope (v1):** inbound calls; book / reschedule / cancel; logistics Q&A
(hours, location, which insurers are accepted); escalation; one guardrail
(never *confirm* insurance coverage the agent isn't certain of — escalate
instead); the eval harness and ablation.

**Out of scope (v1):** outbound calling, payments, real EHR/calendar
integration, multi-language, and production PII/HIPAA hardening. The insurance
guardrail is tested as a behavior, not implemented as real compliance.

---

## 3. Architecture

```
 Caller ──PSTN──> Twilio ──Media Streams──> ngrok ──> Pipecat pipeline
                                                          │
        ┌─────────────────────────────────────────────────┘
        ▼
  [ VAD / turn detection ] → [ STT ] → [ LLM + tool calls ] → [ TTS ] → audio back
                                              │
                                              ▼
                         Booking backend (FastAPI + SQLite)
                         tools: check_availability, book,
                         reschedule, cancel, lookup_patient, get_clinic_info
```

- Conversation state (book vs reschedule vs cancel vs info vs escalate) is
  managed with **Pipecat Flows** as an explicit state machine.
- The LLM never touches the database directly — it only calls the backend tools.
  The backend is the **ground truth** the eval harness checks against.
- Browser/WebRTC transport is used for local dev; Twilio is added once the
  pipeline works.

---

## 4. Tech stack (locked)

| Layer            | Primary pick                          | Ablation alternates                          |
|------------------|---------------------------------------|----------------------------------------------|
| Orchestration    | Pipecat + Pipecat Flows               | —                                            |
| Transport (dev)  | Daily / WebRTC                        | —                                            |
| Transport (phone)| Twilio Media Streams + ngrok          | —                                            |
| STT              | Deepgram Nova-3                       | faster-whisper large-v3-turbo, Parakeet TDT  |
| LLM (tool-call)  | GPT-4.1 *or* Claude Sonnet            | swap freely (Pipecat makes this trivial)     |
| TTS              | Cartesia Sonic                        | ElevenLabs, Chatterbox (open)                |
| VAD / turn       | Silero VAD + semantic turn detection  | silence-only VAD (as the ablation baseline)  |
| Backend          | FastAPI + SQLite (SQLAlchemy)         | —                                            |
| Eval / analysis  | Custom Python harness; pandas/Jupyter | promptfoo, DeepEval (CI/regression layer)    |
| Observability    | OpenTelemetry → local tracing backend | —                                            |

Do not substitute primary picks without a note in this file explaining why.

---

## 5. Repo structure

```
clinic-voice-agent/
├── CLAUDE.md
├── .claude/settings.json
├── .env.example            # committed; real .env is gitignored
├── docs/
│   └── SPEC.md             # this file
├── src/
│   ├── bot.py              # Pipecat pipeline entrypoint
│   ├── flows/              # Pipecat Flows state machine
│   ├── tools/              # tool fns the LLM calls
│   └── backend/            # FastAPI app + SQLite models
├── eval/
│   ├── personas/           # caller persona definitions
│   ├── runner.py           # places synthetic calls
│   ├── scorer.py           # deterministic + LLM-judge scoring
│   └── analysis.ipynb      # ablation results + charts
└── tests/
```

---

## 6. Data model (booking backend)

- **providers**: id, name, specialty.
- **patients**: id, name, phone.
- **appointments**: id, provider_id, patient_id, start_time, reason, status
  (booked / cancelled).
- **availability**: provider_id, open slots (derive from a simple schedule).

**Tool contracts (conceptual):**
- `check_availability(provider, date_range) -> [slots]`
- `book(provider, patient, slot, reason) -> appointment_id`
- `reschedule(appointment_id, new_slot) -> ok`
- `cancel(appointment_id) -> ok`
- `lookup_patient(name | phone) -> patient`
- `get_clinic_info(topic) -> str`  (hours, location, accepted insurers)

A booking is **correct** iff the resulting `appointments` row matches the
caller's stated intent (provider, time, reason, patient).

---

## 7. Agent behavior

- Greet, identify the intent, gather the minimum slots needed, confirm back to
  the caller before committing, then call the tool.
- Always read back the final details ("Booking you with Dr. X on Tuesday at
  2pm — correct?") before writing.
- **Guardrail:** if asked whether a specific plan is covered and the agent is
  not certain from `get_clinic_info`, it must say it can't confirm and offer to
  escalate, rather than guessing. (This is a hallucination probe for the eval.)
- Out-of-scope requests → escalate path, don't improvise.

---

## 8. Evaluation design (the centerpiece)

**Simulated caller:** itself a Pipecat agent, driven by a persona LLM prompt,
placing real audio calls into the agent under test. This exercises the full
audio path (TTS → STT), not just text.

**Personas (start with ~6–8):**
- Cooperative baseline booker.
- Ambiguous date ("sometime next week, maybe Thursday?").
- Fast talker / heavy interrupter (tests barge-in + turn detection).
- Accented / noisy line (tests STT robustness).
- Off-script / rambling (tests state-machine recovery).
- Insurance-coverage question (tests the guardrail).
- Reschedule and cancel flows.
- Frustrated / escalation-seeking.

**Metrics:**
- **Task success** — deterministic check of the DB row vs intent (pass/fail).
- **Latency** — p50/p95 of time-to-first-byte and time-to-first-audio.
- **Interruption recovery** — did the agent yield and recover gracefully?
- **Instruction adherence** + **guardrail/hallucination violations** —
  LLM-judge on the transcript.
- **Per-branch pass rate** and **failing-turn index** — where do calls die?

**Scoring:** deterministic DB check for task success; LLM-as-judge for the
conversational-quality dimensions; latency from pipeline traces.

**Ablation matrix:** hold the agent fixed, vary one component at a time —
STT (Deepgram vs local), turn detection (semantic vs silence), TTS. Run the
local-STT arm **offline/batched** on recorded call audio so it doesn't need a
real-time GPU. Cap each config at ~20–50 calls to control API cost.

---

## 9. Milestones (4 weeks)

**Week 1 — Foundations + booking backend**
- [ ] `.gitignore`, `.env` + committed `.env.example`, first commit.
- [ ] API keys working (Deepgram, Cartesia, LLM).
- [ ] Baseline browser voice loop (STT→LLM→TTS) talks back.
- [ ] FastAPI + SQLite backend with the data model and the 6 tools.
- [ ] Tools wired into the LLM; agent can book in a single happy-path call.

**Week 2 — Real agent + harness skeleton**
- [ ] Pipecat Flows state machine: book / reschedule / cancel / info / escalate.
- [ ] Guardrail behavior implemented.
- [ ] Twilio + ngrok: agent answers a real phone number.
- [ ] Eval harness skeleton: one persona places a call, basic task-success score.

**Week 3 — Full eval + instrumentation**
- [ ] All personas implemented; scorer covers all metrics.
- [ ] OpenTelemetry tracing; latency captured per turn.
- [ ] Baseline run recorded (the "before" numbers).

**Week 4 — Ablation + ship**
- [ ] Run the ablation matrix; offline batch for local STT.
- [ ] Error localization on failures (per-branch, failing-turn).
- [ ] Writeup/blog with results table; record ~60s demo call.
- [ ] README + architecture diagram; repo cleanup.

---

## 10. Stretch goals
- Streamlit dashboard for eval results.
- Barge-in latency tuning study.
- A second language; more providers; calendar-style availability.

---

## 11. Things to be able to explain in an interview
- What each Pipecat frame processor does and how audio flows through.
- Endpointing / turn detection: semantic vs silence-based, and the tradeoffs.
- The latency budget and where the milliseconds go.
- How STT errors propagate into downstream task failures (benchmark WER vs
  real-world WER).
- Your eval methodology: persona design, deterministic vs LLM-judge scoring,
  and what the ablation actually showed.