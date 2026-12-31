# ERES — Product specification (approved questionnaire baseline)

Status: implementation baseline, 2026-12-31
Target: Android-first Flutter application, Uzbek-first, local-first, modular.

This document consolidates the user's answers from questions 1–61. It is the source of truth for implementation. A feature is not considered complete merely because a screen or control exists; it must be connected to a real capability and pass the applicable tests.

## Product direction

ERES is one universal personal assistant, not a collection of disconnected demo agents. It combines AI chat, voice, local memory, Android-supported actions, productivity, web research, vision, files, and privacy controls. It should be premium and futuristic while remaining readable, responsive, accessible, and practical on Android phones.

## Visual system

- Themes: dark and light, automatically following Android system theme.
- Primary palette: Solar Amber.
  - Deep background: #17130D
  - Elevated surface: #332719
  - Main accent: #C58A36
  - Highlight: #F0C77D
  - Light text/surface: #FFF7E8
- Style: Holographic + Liquid Glass + Spatial 3D + Cinematic UI.
- Overall character: Luxury Premium.
- Motion: subtle and fluid, with selected 3D/physics/reactive AI motion. Adapt effects to device performance and support reduced motion.
- Startup: living interface / adaptive startup; short, staged reveal, reduced automatically on slower devices.
- Orb: hybrid 3D particle orb with audio-reactive and state-reactive behavior. Position adapts by context: prominent on Home, compact in chat, central in voice.
- Navigation: glass sidebar, expanded with labels and compact icon-only collapsed mode. Mobile layout must remain thumb-friendly.
- Home: adaptive, modular workspace. Users can add/remove, reorder, resize, hide/show widgets, save layouts, and use multiple pages. Initial layout includes AI state/model, tasks/reminders, phone permission/status, local/cloud AI status, and quick chat.
- Windows: floating glass windows where useful; avoid obstructing core mobile navigation.
- Response rendering: adaptive text, code, cards, charts, and checklists.

## Navigation and modules

Sidebar sections: Home, AI Chat, Voice, Agents, Models, Memory, Tasks, Automation, Files, Security, Activity, Skills, Settings. Phone Control is not a separate top-level section; Android actions and permission controls live under Security/Automation.

## AI and agents

- One universal ERES agent with shared conversation context and local memory.
- Agent capability areas: coding assistance, research, writing, analysis, and available tools.
- Provider/model selection: manual selection per conversation. Do not silently switch model or provider.
- AI Studio: provider cards, model catalogue, local/cloud distinction, API-key management, connection tests, status and usage information. Only integrations actually implemented and verified may be shown as connected.
- Initial provider setup: simple flow — choose provider, enter key, securely save, test connection, update/remove key. Advanced configuration stays optional.
- Local AI: Ollama endpoint integration, model listing/selection and health check. Do not assume Ollama runs natively on the phone; allow a reachable local/LAN host where configured.
- Existing Gemini integration should be preserved and migrated carefully, not discarded.

## Chat and files

- Full AI chat: text, image, file, voice input, code, Markdown, tables, charts, conversation history, model selection, copy and regenerate.
- Composer: floating capsule with mic, attachments and send; expands smoothly.
- Attachments: bottom drawer for image, camera, PDF/documents, general files, voice and ERES files; preview before sending.
- Files workspace: viewer, AI document reader, and file manager. Support common formats where actual parsers are available; show unsupported format states clearly.
- Code assistance is intentionally lightweight: detect code errors, explain causes, propose fixes and edit code. Show a diff/preview before applying. No full IDE or terminal requirement in the initial scope.

## Voice

- Primary conversation UI: compact floating orb + glass capsule, microphone state, live subtitles, end-session and return-to-chat.
- Voice Studio: voice profiles, Uzbek/Russian/English where device voices support them, speed, pitch/tone/volume, pronunciation preview and voice service status.
- Voice intelligence: understand commands, natural conversation and context.
- Wake system: hybrid — configurable “Hey ERES” wake phrase plus manual microphone button and smart listening modes.
- Background listening is opt-in, off by default, visible while active, and subject to Android foreground-service and microphone restrictions. A persistent notification and in-app Stop control are mandatory. No hidden recording or attempts to bypass Force Stop.
- Offline voice and basic offline actions are required. Speech language/offline availability depends on installed Android services and model assets; do not promise unsupported languages.
- Wake-word model must be genuinely trained/licensed for “Hey ERES” and physically tested before being advertised as reliable.

## Memory and local data

- Simple Memory: conversation history and user-created notes, with view/search/delete controls.
- Storage: local on-device only for the initial memory implementation.
- Sensitive data is not silently stored. Provide clear controls and deletion.
- Structured local data should use a stable persistence layer; secrets remain in Android secure storage.

## Productivity and automation

- Tasks/reminders: calendar day/week/month view.
- Basic automation only in the initial version: simple triggers, scheduled rules and actions, enable/disable and run history. Avoid a complex visual workflow builder for now.
- Notifications: basic reminders and ERES messages plus a full notification center with history, filters, clear actions and important-message grouping.
- Background work: smart/adaptive service behavior, starting only when needed and allowed by Android; stop unnecessary services and account for battery policy.

## Android control and safety

- Universal Hybrid Control: basic supported actions, Accessibility-backed UI actions where allowed, and voice control.
- Use Android-supported APIs/intents and request permissions only when the relevant feature is used.
- Smart Approval: low-risk actions may run within granted permissions; consequential actions require confirmation. Examples requiring confirmation include sending, publishing, deleting, changing security settings, and purchases.
- Never claim unrestricted control over Android. Some system settings and OEM restrictions cannot be changed by third-party apps.
- Security UI: permission-by-permission controls and status.
- Data protection: encrypted local storage plus a privacy dashboard. Include permission review, data access visibility, export and deletion.

## Backup and reliability

- Complete Backup: manual backup, scheduled automatic backup, export/import, restore and backup history.
- Backups should be encrypted where feasible and never include provider secrets in plaintext.
- Error handling: use Smart Diagnostics as the provisional default for unanswered question 62 — understandable error messages, diagnostic details and suggested fixes. Add safe retry/recovery only when idempotent and non-destructive. Ask before destructive recovery.
- Include loading, empty, offline, permission-denied, error and success states.

## Accessibility, performance and quality gates

- Compact Android-first layouts; touch targets at least 48dp.
- Support text scaling, contrast and screen readers.
- Respect system insets, keyboard resizing and Android back navigation.
- Reduce or disable motion when requested or when performance requires it.
- Test Flutter analyze, unit/widget tests, Android build, and physical-device behavior before claiming release readiness.
- Maintain clear separation between implemented, experimental, and planned capabilities.
- Never commit API keys, signing keys, personal tokens or user data.

## Existing repository preservation

Keep the current Flutter app and its working services as the starting point. Refactor incrementally. Preserve existing Gemini chat, local reminders, voice input/output, app actions, vision and productivity features where valid. Do not delete working features merely to achieve a visual redesign.

## Delivery sequence

1. Design tokens and app shell (Solar Amber, adaptive themes, glass sidebar, responsive Home).
2. Home dashboard and navigation.
3. Chat composer and attachment experience.
4. Provider/model studio and Ollama adapter.
5. Local memory and backup.
6. Voice Studio, compact voice and safe background lifecycle.
7. Android control/security and approval gate.
8. Files, web intelligence and lightweight code assistant.
9. Automation, notifications and activity history.
10. Automated QA, physical-device QA and release packaging.

## Definition of done

A module is done only when:
- its UI is implemented and responsive;
- its actions connect to real services or clearly identify unavailable integrations;
- permission, loading, empty, error and success states are handled;
- data persistence and security behavior are tested;
- Flutter analysis/tests and applicable Android build checks pass;
- user-facing status accurately describes what works and what remains experimental.
