<div align="center">

<img src="../docs/hero.png" alt="Omni Professional — AI chat with GPT-5, DeepSeek, Gemini, Claude, Grok & Llama" width="720">

# ∞ Omni Professional
**A native SwiftUI AI chat app for iPhone, iPad, Mac, Apple Watch & Vision Pro — GPT-5, Claude 4, Gemini 2.5 Pro, Grok 4, DeepSeek & Llama in one clean interface**

![platform](https://img.shields.io/badge/platform-iOS%20·%20iPadOS%20·%20macOS%20·%20watchOS%20·%20visionOS-000000?logo=apple)
![framework](https://img.shields.io/badge/framework-SwiftUI-0091EA?logo=swift)
![ai](https://img.shields.io/badge/models-GPT--5%20·%20Claude%204%20·%20Gemini%20·%20Grok%20·%20DeepSeek%20·%20Llama-3AA655)
![ads](https://img.shields.io/badge/monetization-IAP%20%2B%20AdMob-8A6CFF)

</div>

---

**Omni Professional** is a multi-platform SwiftUI AI assistant: one beautiful chat interface, six frontier model families, streaming responses, conversation history, and monetization (StoreKit 2 subscriptions + AdMob) already wired in. Ships with **four targets** — iPhone/iPad, macOS, watchOS and visionOS — from a single codebase.

## ✨ Features

| | |
|---|---|
| 🤖 **Six model families** | GPT-5 / 5-mini / 5-nano & GPT-4.1 line (OpenAI Responses API), DeepSeek Reasoner, Gemini 2.5 Pro, Claude 4 Opus, Grok 4, Llama 4 Maverick — switchable from an in-app model picker |
| 💬 **Streaming chat** | token-by-token responses, conversation memory (`previous_response_id`) |
| 🧭 **Multi-provider routing** | OpenAI · DeepSeek · OpenRouter with per-provider auth handling |
| 🍎 **Apple Foundation Models** | imports `FoundationModels` for on-device Apple Intelligence where available |
| ♾ **Saved conversations** | full history list; resume any thread |
| 💰 **StoreKit 2 IAP** | premium unlock ("Omni AI" paywall) + `Restore Purchases`, tested with StoreKit configuration |
| 📣 **AdMob ready** | banner, interstitial & app-open ads — Google **test IDs** pre-filled in `AdmobAds.swift` |
| ⌚️ **watchOS companion** | ask from your wrist (`Omni-Professional-watchOS Watch App` target) |
| 🥽 **visionOS target** | spatial variant with a RealityKit content package |
| 🔑 **Bring-your-own key** | API keys are read from environment/Keychain constants — **no keys are committed to this repo** |

## 📁 Structure

```
Omni-Professional/
├── Omni-Professional.xcodeproj     # 4 targets: iOS · macOS · visionOS · watchOS
├── Omni-Professional/              # iOS/iPad app — chat UI, streaming, model picker
│   ├── ContentView.swift           # OmniAIDemoView — main chat interface
│   ├── OmniModels.swift            # OmniAI — providers, streaming, batch requests
│   ├── ModelPicker.swift           # model selection sheet (GPT-5 … Llama 4)
│   ├── AppStore.swift / In-App Purchases.swift   # StoreKit 2 paywall
│   └── AdmobAds.swift              # banner/interstitial/app-open ads
├── Omni-Professional-macOS/        # Mac target
├── Omni-Professional-visionOS/     # Vision Pro target (+ Packages/RealityKitContent)
└── Omni-Professional-watchOS Watch App/
```

## 🚀 Build

1. Open **`Omni-Professional.xcodeproj`** in Xcode 16+ (packages resolve automatically)
2. Pick the `Omni-Professional` scheme and run on a simulator/device
3. **Add your keys** (repo ships with none):
   - `OmniModels.swift` reads `OPENAI_APIKEY`, `DEEPSEEK_APIKEY`, `OPENROUTER_APIKEY` from the environment — set them in the scheme's Run → Arguments → Environment Variables (or swap for Keychain)
4. For App Store testing: replace AdMob test IDs with your own unit IDs
5. IAP: configure products in App Store Connect, or add a StoreKit Configuration file for local testing

## 🔒 What's NOT in this repo

| | |
|---|---|
| API keys | only env-var references — commit nothing |
| AdMob revenue IDs | Google test IDs only |
| Signing certificates | none bundled |

## 📄 License

MIT — see [LICENSE.txt](LICENSE.txt).

---

<div align="center">
<b>Developed by Awais Ur Rehman</b> · <a href="mailto:Awaisdev5765@gmail.com">Awaisdev5765@gmail.com</a> · <a href="https://github.com/Awaisdev01">github.com/Awaisdev01</a>
</div>
```
```
