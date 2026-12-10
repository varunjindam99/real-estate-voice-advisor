# Integrated Township AI Voice & Chat Advisor

A dual-mode Conversational AI assistant built with **Dialogflow CX Playbooks** and deployed as a web application featuring both hands-free voice interaction and a silent text chat interface.

**Live Demo:** [Test the Live Voice & Chat Advisor](https://varunjindam99.github.io/real-estate-voice-advisor/)

## Key Features
- **Dual-Mode Interface:** Dedicated **Tap to Speak** voice assistant (Web Speech API) that runs independently from the bottom-right text chat widget.
- **Enterprise Voice Reliability:** Implements sentence-level Text-to-Speech (TTS) chunking, automatic offline OS voice fallback for restricted corporate networks, and on-screen response transcripts.
- **Knowledge Grounding & Guardrails:** Hardened system prompt preventing hallucinations on unverified pricing, home loans, or regulatory details, alongside off-topic redirects, PII boundaries (10-digit mobile validation only), and prompt injection defense.
- **Clean Session Lifecycle:** Automatically clears cached storage and generates a fresh session on every page reload.

## Tech Stack
- **Conversational AI:** Google Cloud Dialogflow CX (Playbooks / Generative AI)
- **Frontend & Voice:** HTML5, CSS3, Vanilla JavaScript, Dialogflow CX Messenger, Web Speech API (STT & TTS)
- **Hosting:** GitHub Pages
