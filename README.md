# Mind the AI Gap 🚇

**Workshop starter project for "Mind the AI Gap — Building Hybrid Experiences with Firebase AI Logic"**
*GDG London Build with AI X IWD 2026*

An Android AI travel companion for the London Underground that demonstrates **hybrid inference**: on-device AI (Gemini Nano) when offline, and cloud AI (Gemini via Firebase AI Logic) when online. Built with Kotlin + Jetpack Compose + Material 3.

---

## What this app does

| Feature | Detail |
|---------|--------|
| **Text chat** | Ask Tube travel questions — answered by a grumpy-but-helpful veteran |
| **Hybrid inference** | Runs on-device when underground/offline, falls back to cloud automatically |
| **Photo analysis** | Attach a station map, service board, or signage — the cloud model explains it |
| **Inference badge** | Every AI response shows "On-Device ⚡" or "Cloud ☁️" |

---

## Prerequisites

- **Android Studio** Hedgehog (2023.1.1) or later (Ladybug/Meerkat recommended)
- **Android device or emulator** running API 26+ (minSdk = 26)
  - For on-device inference: a physical device with Google Play Services and AICore support (Android 10+, Pixel 6+ or similar)
- **A Google account** with access to the [Firebase Console](https://console.firebase.google.com)
- **Git** (to clone the repo)

---

## Setup steps

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/mind-the-ai-gap-android.git
cd mind-the-ai-gap-android
```

Or open **Android Studio → File → New → Project from Version Control** and paste the repo URL.

---

### 2. Create a Firebase project

1. Go to [console.firebase.google.com](https://console.firebase.google.com) and click **Add project**
2. Give it a name (e.g. `mind-the-ai-gap`) and follow the wizard
3. You do **not** need Google Analytics for this workshop

---

### 3. Enable Firebase AI Logic (Gemini Developer API)

1. In your Firebase project, click **Build → AI Logic** in the left sidebar
2. Click **Get started**
3. Under **Choose a provider**, select **Gemini Developer API** (free tier, no billing required)
4. Click **Enable** — this activates the Gemini API for your project

> **Note:** If you don't see "AI Logic" in the sidebar, make sure you're using the latest version of the Firebase console. It may also appear under "Build" → "Generative AI".

---

### 4. Register your Android app

1. On the Firebase project overview, click **Add app → Android**
2. Enter the package name exactly: `com.example.mindtheaigap`
3. (Optional) Enter a nickname like `Mind the AI Gap`
4. Click **Register app**
5. On the next screen, click **Download google-services.json**

---

### 5. Add google-services.json to the project

Place the downloaded file in the **`app/`** directory:

```
MindTheAIGap/
├── app/
│   ├── google-services.json   ← put it here
│   ├── src/
│   └── build.gradle.kts
├── build.gradle.kts
└── ...
```

> **Security note:** `google-services.json` contains your Firebase project ID and API keys. The `.gitignore` is already configured to exclude it from source control.

---

### 6. Open the project in Android Studio

1. Open Android Studio
2. **File → Open** → select the `MindTheAIGap` folder
3. Wait for the Gradle sync to complete (this will download all dependencies — may take a few minutes on first run)
4. If prompted about missing SDK versions, click **OK** to install them

---

### 7. Run the starter app (before filling in TODOs)

At this point the app should **build and run** successfully. You'll see:

- The London Underground themed chat UI
- The welcome screen with suggestion chips
- Placeholder responses (not connected to AI yet — that's the workshop!)

If it doesn't build, check that:
- `google-services.json` is in the `app/` directory
- Gradle sync completed without errors
- Your device/emulator is running API 26+

---

### 8. Complete the workshop TODOs

Open `app/src/main/java/com/example/mindtheaigap/viewmodel/ChatViewModel.kt` — you'll find three clearly marked TODOs:

#### TODO 1 — Initialize Firebase AI models

Uncomment and complete the model declarations using the Firebase AI Logic SDK:

```kotlin
// At the top of the file, add imports:
import com.google.firebase.Firebase
import com.google.firebase.ai.ai
import com.google.firebase.ai.type.GenerativeBackend
import com.google.firebase.ai.type.content
import com.google.firebase.ai.inference.InferenceMode  // from firebase-ai-ondevice
```

```kotlin
// Hybrid model — uses on-device Gemini Nano when possible
private val hybridModel by lazy {
    Firebase.ai(backend = GenerativeBackend.googleAI())
        .generativeModel(
            modelName = "gemini-2.0-flash",
            systemInstruction = content { text(TUBE_VETERAN_PERSONA) },
            inferenceMode = InferenceMode.PREFER_ON_DEVICE
        )
}

// Cloud model — for image analysis (on-device doesn't support images)
private val cloudModel by lazy {
    Firebase.ai(backend = GenerativeBackend.googleAI())
        .generativeModel(
            modelName = "gemini-2.5-flash",
            systemInstruction = content { text(TUBE_VETERAN_PERSONA) }
        )
}
```

Also uncomment the `warmup()` call in `init {}`.

#### TODO 2 — Send a text message

Inside `generateTextResponse()`, replace the placeholder return with a real API call:

```kotlin
val response = hybridModel.generateContent(userMessage)
val responseText = response.text ?: "Sorry, I've gone quiet."
return ChatMessage(
    content = responseText,
    isUser = false,
    inferenceSource = InferenceSource.ON_DEVICE  // update this if needed
)
```

#### TODO 3 — Analyse an image

Inside `generateImageResponse()`, use the `content {}` builder:

```kotlin
val response = cloudModel.generateContent(
    content {
        image(bitmap)      // pass the Bitmap directly
        text(userMessage)
    }
)
val responseText = response.text ?: "I can't make head nor tail of this."
return ChatMessage(
    content = responseText,
    isUser = false,
    inferenceSource = InferenceSource.CLOUD
)
```

---

### 9. Run and test

Build and run the app on a physical device or emulator with API 26+.

**Testing text chat:**
- Type a question or tap one of the suggestion chips
- You should see a response from "The Tube Veteran"
- The inference badge shows which model responded

**Testing image analysis:**
- Tap the photo icon in the input bar
- Choose **Take Photo** or **Choose from Gallery**
- Ask a question about the image (or send with no text — the model will describe it)

---

## On-device inference: device support

On-device inference uses **Gemini Nano via Google AI Edge** (AICore). It is:

- Available on **Android 10+** (API 29+) devices with AICore support
- Supported on Pixel 6 and newer, and select other devices
- **NOT available on emulators** — cloud inference will be used instead
- The model weights are downloaded in the background by AICore on first run (`warmup()` triggers this)

For the full list of supported devices, see the [ML Kit documentation](https://developers.google.com/ml-kit/guides/on-device-ai).

> ⚠️ **Note:** `firebase-ai-ondevice` is currently `@Experimental`. The API may change in future releases.

---

## Project structure

```
app/src/main/java/com/example/mindtheaigap/
├── MainActivity.kt                     Entry point
├── model/
│   └── ChatMessage.kt                  Data class + InferenceSource enum
├── viewmodel/
│   └── ChatViewModel.kt                Business logic + Firebase AI calls (TODOs here!)
└── ui/
    ├── theme/
    │   ├── Color.kt                    London Underground color palette
    │   ├── Theme.kt                    Dark Material 3 theme
    │   └── Type.kt                     Typography
    ├── screens/
    │   └── ChatScreen.kt               Main chat screen + top app bar
    └── components/
        ├── MessageBubble.kt            Chat bubble (user + AI)
        ├── InputBar.kt                 Text field + camera/gallery + send
        ├── EmptyState.kt               Welcome screen with suggestion chips
        ├── TypingIndicator.kt          Animated "..." loading indicator
        └── InferenceChip.kt            "On-Device ⚡" / "Cloud ☁️" badge
```

---

## Key dependencies

| Library | Purpose |
|---------|---------|
| `com.google.firebase:firebase-ai` | Firebase AI Logic — cloud Gemini inference |
| `com.google.firebase:firebase-ai-ondevice:16.0.0-beta01` | On-device / hybrid inference support |
| `androidx.compose.material3` | Material You UI components |
| `io.coil-kt:coil-compose` | Image loading in Compose |
| `androidx.lifecycle:lifecycle-viewmodel-compose` | ViewModel integration with Compose |

---

## Troubleshooting

**Gradle sync fails with "google-services.json not found"**
→ Make sure `google-services.json` is in the `app/` directory (not the root).

**"Default FirebaseApp is not initialized"**
→ Same as above — the Google Services plugin reads `google-services.json` at build time.

**Build error: `Unresolved reference: InferenceMode`**
→ Make sure `com.google.firebase:firebase-ai-ondevice` is in your dependencies and Gradle has synced.

**On-device inference not working / always uses cloud**
→ This is expected on emulators and unsupported devices. The SDK silently falls back to cloud.

**Camera permission denied**
→ Go to Settings → Apps → Mind the AI Gap → Permissions → Camera and enable it.

**App crashes on API 26–27 when picking from gallery**
→ The app handles this gracefully with the legacy `MediaStore` API. If you see a crash, check logcat for the specific error.

---

## Resources

- [Firebase AI Logic documentation](https://firebase.google.com/docs/ai-logic)
- [Firebase AI Logic Android quickstart](https://firebase.google.com/docs/ai-logic/get-started?platform=android)
- [Hybrid inference guide](https://firebase.google.com/docs/ai-logic/on-device)
- [Gemini Developer API](https://ai.google.dev/)

---

*Made with ☕ and mild frustration at signal delays for GDG London DevFest*
