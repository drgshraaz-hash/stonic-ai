# Stonic AI — Voice Assistant

Futuristic "Jarvis-style" AI voice assistant (Hinglish). Ek hi file ka web app + ready-to-install Android APK.

## 🚀 Get it

- **🌐 Web (live):** https://drgshraaz-hash.github.io/stonic-ai/
- **📱 Android APK:** [Download StonicAI.apk](https://github.com/drgshraaz-hash/stonic-ai/releases/latest) — phone mein download karke install karo
  - Install karte waqt "Install unknown apps" allow karna padega
  - APK ke andar Android ka **native speech recognition + Hindi TTS** hai, isliye voice bilkul chalti hai

## ⚙️ Setup

1. App kholo (web ya APK) → upar **⚙️ gear** icon → **Provider** (OpenAI-compatible / Google Gemini), **Model**, aur apna **API key** daalo → Save.
2. Mic permission **Allow** karo → **Start AI** dabao (ya push-to-talk mic button).
3. Bolo ya type karo — assistant **Hinglish** mein jawab dega.

> API key sirf tumhare device/browser (localStorage) mein rehti hai aur seedha provider ko jaati hai.

## ✨ Features

- Animated AI orb — idle / listening / thinking / speaking / sleep states
- Voice in + voice out (browser Web Speech API; APK mein Android native speech + TTS)
- Conversation panel (chat + typing indicator)
- Schedule card, Memory Signals graph, System Core panel
- Bottom audio waveform visualizer
- Ek hi `index.html` — koi build step nahi

## 📦 Repo structure

| File | Kya hai |
|------|---------|
| `index.html` | Pura web app (single file) — GitHub Pages isse serve karta hai |
| `StonicAI.apk` (release) | Android app — WebView + native speech bridge |

## 🛠️ APK kaise bana

APK ek chhota Android WebView wrapper hai jo `index.html` ko bundle karta hai, saath mein:
- `SpeechRecognizer` (native voice input)
- `TextToSpeech` (Hindi voice output)
- `WebViewAssetLoader` (secure origin, mic allowed)

Web app original file: `index.html`
