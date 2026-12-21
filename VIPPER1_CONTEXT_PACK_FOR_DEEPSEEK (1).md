# VIPPER1 CONTEXT PACK — HANDOFF TO DEEPSEEK

Prepared: 2026-12-12  
Project archive supplied by user: `VIPPER1_2_4_0_Unified_Expanded-1.zip`  
Project version in `VERSION.txt`: `2.4.0`

## 1. Mission and intended product

Continue development of VIPPER1 as a high-quality, Windows-first, local-first AI desktop application. The user's long-term goal is an integrated assistant with strong coding abilities and cybersecurity education/defensive-testing capabilities, not merely a basic chatbot.

Core user priorities gathered from the development discussion:
- Prefer free tools, free/local AI models and software; do not make paid APIs or subscriptions a requirement.
- Work offline wherever technically possible. Clearly label features that need internet, model downloads, optional runtimes, or external services.
- Keep the application integrated, easy to install and use on Windows, with a polished, modern UI/UX.
- Make coding assistance a major capability.
- Provide cybersecurity learning and authorized defensive testing. Keep safeguards, permission checks, clear scope and human approval for risky actions. Do not add malware, credential theft, stealth, unauthorized access or destructive attack functionality.
- User wants VIPPER1 to improve over time, but learning/training or changes should be transparent and user-approved. Do not describe saved memory or retrieval as model training.
- The desktop app has a password gate; preserve a user-changeable password mechanism.
- User has expressed interest in image and video generation. Treat these as future integrations unless actual generation pipelines, model runtimes and tests are implemented. Do not claim they already work.

## 2. Source of truth and baseline

The supplied ZIP is the source baseline. Preserve it and work on a copy/branch. Do not discard existing features or rewrite the app wholesale without a reason. Inspect existing implementation before changing architecture.

The archive contains 120 ZIP entries (including cache/bytecode entries), approximately 186 KB of uncompressed file data. Main source package is `vipper1/`; tests are in `tests/`.

Baseline verification performed on 2026-12-12 after extracting the archive:
- Command: `python -m pytest -q`
- Result: **69 passed in 2.52 seconds**.
- This confirms the included test suite passes in the inspection environment; it does not prove Windows packaging, hardware compatibility, or every feature works end-to-end.

## 3. Current architecture / important files

### Application entry and UI
- `main.py` — main entry point.
- `desktop.py` — root launcher shim.
- `vipper1/desktop.py` — main desktop UI (largest application module; approx. 37 KB in archive).
- `vipper1/app.py` — application/chat orchestration.
- `vipper1/commands.py` — slash/local command handling.
- `vipper1/config.py` — configuration.

### AI
- `vipper1/ai/adapter.py` — AI adapter layer.
- `vipper1/ai/local_engine.py` — optional embedded local GGUF / llama.cpp inference.
- `vipper1/ai/multi_manager.py` — local Ollama model discovery/comparison.
- `scripts/get_model.py` — model download helper.
- `MODEL_GUIDE.md` — model guidance.

### Agent, automation and productivity
- `vipper1/agent/loop.py`
- `vipper1/agent/tools.py`
- `vipper1/automation/safe_actions.py`
- `vipper1/productivity/tasks.py`
- `vipper1/workspaces.py`
- `vipper1/coding_studio.py`

### Security / learning tools
- `vipper1/seclab/lab.py`
- `vipper1/security/defensive_audit.py`
- `vipper1/security/hashing.py`
- `vipper1/security/password.py`
- `vipper1/crypto/ciphers.py`

### Data, documents and services
- `vipper1/chat_store.py` — SQLite chat history.
- `vipper1/memory.py` — local user-controlled memory.
- `vipper1/documents/reader.py` — document extraction.
- `vipper1/services/web_search.py` — optional web search.
- `vipper1/services/voice.py` — optional voice services.
- `vipper1/services/hardware.py` — hardware diagnostics.
- `vipper1/plugins.py` — plugin registry.

### Documentation and setup
- `README.md`
- `FEATURE_STATUS.md` — current capability boundaries; read before making claims.
- `FEATURES.md`
- `HANDOFF_FOR_NEXT_AI.md`
- `START_HERE.md`
- `PRIVACY_AND_SAFETY.md`
- `CHANGELOG.md`
- `ONE_CLICK_INSTALL.bat`, `SETUP_VIPPER1.bat`, `START_DESKTOP.bat`, `START_VIPPER1.bat`
- Optional installers and requirements files are split by feature.

## 4. What this build currently claims to support

Based on its own README and `FEATURE_STATUS.md`:
- Windows desktop chat UI with dark theme, local password gate and local SQLite conversation history.
- User-controlled local JSON memory.
- Optional embedded GGUF inference through `llama-cpp-python`; no Ollama or paid API is required for this route. Model weights are not bundled.
- Separate optional Ollama multi-model panel; it can list local Ollama models and compare up to ten selected models. Running many models can exhaust RAM/VRAM.
- Coding Studio for supported text source files: review/debug/explain with configured local model and save generated answers as new files.
- Project inventory and Python syntax parsing (not a complete build/test/security analysis).
- Limited defensive source-pattern review and a fixed TCP connect check restricted to private, loopback and link-local IP addresses.
- PDF, DOCX, XLSX, CSV, TXT and Markdown extraction; optional OCR dependencies.
- Local knowledge search, workflow-plan JSON authoring, starter app/plugin templates, ZIP folder backup, basic model response timing.
- Local tasks; approval-gated agent tools; selected file/folder and HTTP(S) URL opening; hashing, password strength and cipher utilities.
- Optional web search, voice input/output and hardware diagnostics.

## 5. Explicit limitations — do not misrepresent these

The supplied `FEATURE_STATUS.md`, `README.md` and `HANDOFF_FOR_NEXT_AI.md` say this build does NOT yet implement:
- Foundation-model pretraining, continuous autonomous self-training or a LoRA fine-tuning pipeline.
- Full visual reasoning / vision chat in the embedded GGUF path.
- In-app image generation, photo editing or video generation pipelines.
- Production-grade IDE capabilities such as full language-server integration, debugger, Git GUI, safe test sandbox or automated multi-file patch/rollback.
- Unattended full PC control or arbitrary autonomous computer control.
- Production workflow execution engine.
- Cloud knowledge synchronization, app-store/marketplace, email/calendar integrations, mobile app, or signed standalone EXE/MSI.

The embedded local AI route requires `llama-cpp-python` and a compatible GGUF model. Multi-AI comparison requires Ollama separately. OCR needs Tesseract plus optional packages. Voice recognition may send audio to Google's recognition service. Web research requires internet. Do not promise fully offline operation for online features.

## 6. Important documentation consistency issue to investigate

`CHANGELOG.md` describes an earlier agent version with shell/Python/file/screenshot/keyboard tools and risk controls, while the current `FEATURE_STATUS.md` and `HANDOFF_FOR_NEXT_AI.md` emphasize that arbitrary shell execution and unattended PC control are not implemented/claimed. Inspect the actual current `vipper1/agent/tools.py`, `vipper1/agent/loop.py`, UI wiring and tests. Reconcile documentation with code; do not assume either description is complete. Any powerful tool must have explicit scope, validation, user approval, auditability and safe failure behavior.

## 7. Recommended next development sequence

1. **Audit before coding:** map UI tabs/workspaces to actual backend functions; inspect the agent tool permissions and password gate; identify dead buttons, placeholder screens, duplicate code and inconsistent docs.
2. **Re-run tests:** preserve the 69-test baseline, add tests for any discovered gaps, and report exact test commands/results.
3. **Improve architecture:** split oversized UI/business logic only where it reduces coupling; keep public interfaces stable and avoid unnecessary dependencies.
4. **Coding Studio:** improve project navigation, multi-file context, language-aware review, diff previews, safe patch application, backup/rollback and test execution in an isolated/restricted workspace. Never overwrite user files silently.
5. **Defensive Security Lab:** improve safe local code analysis, clear findings/severity/evidence/remediation, authorized scope controls and tests. Keep checks non-exploitative and restricted to owned/authorized assets.
6. **AI model management:** make local model setup and compatibility understandable; show model requirements, RAM/VRAM estimates and offline/online status. Keep free/local routes usable without Ollama; make Ollama optional.
7. **UI/UX:** polish navigation, responsive layouts, settings, status indicators, accessibility, error messages and first-run onboarding. Keep the existing desktop framework unless there is a demonstrated reason to migrate.
8. **Packaging:** validate clean Windows 10/11 setup, Python version compatibility, optional dependency installation, model selection, data paths, backup/restore and eventual EXE/MSI build. Do not claim packaging is complete until tested on Windows.
9. **Future creative tools:** evaluate compatible open-source image/video model runtimes as optional modules. Explain hardware, storage and licensing; never make them mandatory for core chat.

## 8. Required working rules for the next AI

- Start by reading `README.md`, `FEATURE_STATUS.md`, `HANDOFF_FOR_NEXT_AI.md`, `CHANGELOG.md` and the relevant source/tests.
- Treat the uploaded ZIP as the baseline; do not silently replace it or remove features.
- Do not invent capabilities. Mark each item as implemented, partial, optional/dependency-required, planned or not implemented.
- Prefer free and open-source components and local inference. Explain any unavoidable internet requirement.
- Do not require paid API keys or subscriptions for core features.
- Make changes in small, reviewable steps. Explain files changed and why.
- Add/update automated tests for every meaningful behavior change. Run the full test suite after changes.
- Do not run destructive actions on the user's computer. Do not execute untrusted generated code without explicit approval and an appropriate sandbox.
- For cybersecurity, focus on education, defensive analysis and authorized testing. No malware, credential theft, stealth, persistence, evasion or unauthorized exploitation.
- Ask before changing user data, deleting files, overwriting source files, installing software, or enabling powerful automation.
- Preserve the password gate and make password changes user-controlled.
- Do not call retrieval/memory or saved notes “training.” Any actual training/fine-tuning requires a separate explicit workflow and user consent.
- Return complete modified files or a patch, exact setup/run commands, test results, known limitations and rollback instructions.

## 9. Prompt to give DeepSeek

You are continuing an existing Windows-first local AI desktop application named VIPPER1. The attached `VIPPER1_2_4_0_Unified_Expanded-1.zip` is the authoritative source baseline, and this context pack describes the user's goals and known feature boundaries. First inspect the actual source; do not start by rewriting it. Read the README, FEATURE_STATUS, HANDOFF and CHANGELOG, then trace the UI and backend implementation. The baseline test suite passed 69 tests in the preparation environment. Your first response should provide (a) a concise architecture map, (b) a verified implemented/partial/missing feature matrix, (c) security and reliability risks grounded in code, (d) documentation contradictions, and (e) a prioritized improvement plan. Do not claim features that are only placeholders or setup guidance. Preserve working functionality, prioritize free/offline/local AI, strong coding assistance, polished Windows UI/UX and safe authorized defensive cybersecurity learning/testing. Use small tested changes, protect user data, preserve the changeable password gate, require approval for risky actions, and report exact files changed and test results. Do not add offensive cyber capabilities.

---

End of VIPPER1 context pack.
