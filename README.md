# Stonic AI — Voice Assistant 💕

Futuristic "Jarvis-style" AI voice assistant (Hinglish) — ab **girlfriend / best-friend** persona ke saath, **real AI brain** aur **phone control** ke saath. Ek file ka web app + ready-to-install Android APK.

## 🚀 Get it

- **🌐 Web (live):** https://drgshraaz-hash.github.io/stonic-ai/
- **📱 Android APK:** [Download StonicAI.apk](https://github.com/drgshraaz-hash/stonic-ai/releases/latest) — phone mein download karke install karo
  - Install karte waqt "Install unknown apps" allow karna padega
  - APK ke andar Android ka **native speech recognition + Hindi/English TTS** hai, isliye voice bilkul chalti hai

## ⚙️ Setup

1. App kholo (web ya APK) → upar **⚙️ gear** icon
2. **Mood** chuno — **Girlfriend 💕** ya **Best Friend 😎**
3. **AI Provider** (OpenAI-compatible / Google Gemini), **Model**, aur apna **API key** daalo → **Save**
4. Mic permission **Allow** karo → **Start** dabao (ya chat mein mic button)
5. Bolo ya type karo — assistant **Hinglish** mein jawab dega

> API key sirf tumhare device/browser (localStorage) mein rehti hai aur seedha provider ko jaati hai.

## ✨ Features

- **Personas** — Girlfriend 💕 ya Best Friend 😎 (mood switch), apna naam aur us naam set karo
- **Real AI brain** — OpenAI-compatible (OpenAI, Groq, OpenRouter, Ollama…) ya Google Gemini
- **Multiple voices** — 2–3 Hindi/English system voices chuno, speed & pitch control
- Animated AI orb — idle / listening / thinking / speaking / sleep states
- Voice in + voice out (browser Web Speech API; APK mein Android native speech + TTS)
- Mobile-native UI (Android jaisa feel) — tab bar, safe-area, full-screen

### 📲 Phone control (APK only)

Bolo aur ye kaam ho jayega:

| Command | Kya karta hai |
|---------|----------------|
| "torch on / off" | Flashlight on/off |
| "volume badhao / kam / mute / full" | Media volume control |
| "brightness 80" | Screen brightness |
| "youtube kholo" / "youtube pe <kuch> search karo" | YouTube app open / search |
| "instagram kholo" / "instagram @user" | Instagram open / profile |
| "settings kholo" | Settings |
| "flight mode" | Airplane-mode settings kholta hai |
| "wifi / bluetooth settings" | WiFi / Bluetooth settings |
| "alarm 7:30 ka lagao" | Alarm |
| "10 minute ka timer" | Timer |
| "9876543210 ko call karo" | Call |
| "battery kitni hai" | Battery % batata hai |
| "open <app>" | Koi bhi installed app kholta hai |
| "vibrate karo" | Phone vibrate |

**Advanced control (Accessibility):** Settings → **Enable** dabao aur Stonic ko Accessibility mein ON karo. Iske baad "back", "home", "recent apps", "notifications" aur "screen pe X pe tap karo" jaise kaam bhi ho jayenge.

> Note: Airplane mode ko direct toggle nahi kiya ja sakta (Android policy) — Stonic settings page khol deta hai, toggle aapko karna hoga.

## 📦 Repo structure

| File | Kya hai |
|------|---------|
| `index.html` | Pura web app (single file) — GitHub Pages isse serve karta hai |
| `StonicAI.apk` (release) | Android app — WebView + native speech bridge + device control |

## 🛠️ APK kaise bana

APK ek chhota Android WebView wrapper hai jo `index.html` ko bundle karta hai, saath mein:
- `SpeechRecognizer` (native voice input)
- `TextToSpeech` (Hindi/English voice output + voice picker)
- `WebViewAssetLoader` (secure origin, mic allowed)
- Device bridge (`Android` JS interface) — torch, volume, brightness, app launch, alarm, timer, call, battery
- `AccessibilityService` (optional advanced control)

Web app original file: `index.html`
