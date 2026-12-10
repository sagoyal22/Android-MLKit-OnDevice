<h1 align="center">Android On-Device Computer Vision</h1>

<p align="center"><strong>Optical character recognition, facial feature detection and image classification — directly on an Android device.</strong></p>

<p align="center">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?logo=kotlin&amp;logoColor=white" />
  <img alt="Android" src="https://img.shields.io/badge/Android-API%2026%2B-3DDC84?logo=android&amp;logoColor=white" />
  <img alt="ML Kit" src="https://img.shields.io/badge/Google%20ML%20Kit-On--Device-4285F4?logo=google&amp;logoColor=white" />
  <img alt="Jetpack Compose" src="https://img.shields.io/badge/Jetpack%20Compose-UI-4285F4?logo=jetpackcompose&amp;logoColor=white" />
</p>

## Overview

An Android computer vision application developed as a UW–Madison CS 407 mobile development lab. The application integrates three pretrained Google ML Kit vision models and presents their outputs through an interactive Jetpack Compose interface.

Users can navigate between eight bundled sample images or capture a photo using the device camera, select a vision task, and inspect the resulting predictions and visual annotations.

The implementation combines **mobile machine learning integration, asynchronous inference, image-coordinate transformations and reactive application state**. Models are provided by ML Kit and run on the device; this project does not train its own models or require a remote inference server.

## Vision capabilities

| Task | Model configuration | Application output |
| --- | --- | --- |
| Text recognition (OCR) | Default Latin-script text recognizer | Recognized text and one enclosing text-region bounding box |
| Face detection | Accurate mode; landmarks, contours and classification enabled | Face count, individual bounding boxes, available contours and smile probabilities |
| Image labeling | Default image labeler | Predicted image labels and confidence percentages |

### Bundled sample images

<p align="center">
  <img src="./app/src/main/res/drawable/pic1.jpeg" width="28%" alt="Bundled sample image 1" />
  <img src="./app/src/main/res/drawable/pic2.jpeg" width="28%" alt="Bundled sample image 2" />
  <img src="./app/src/main/res/drawable/pic3.jpeg" width="28%" alt="Bundled sample image 3" />
</p>

<p align="center"><em>Example input assets from the repository, not screenshots or model predictions.</em></p>

The interface discovers drawable resources whose names begin with `pic` at runtime and sorts them numerically. All eight checked-in sample images are available through the Previous and Next controls.

## System architecture

```mermaid
flowchart TD
    A["Bundled images"] --> C["Android Bitmap"]
    B["Camera photo preview"] --> C
    C --> U["Jetpack Compose screen"]
    U --> V["MLKitViewModel"]
    V --> M["MLKitManager"]
    M --> I["InputImage"]
    I --> T["Text recognition"]
    I --> F["Face detection"]
    I --> L["Image labeling"]
    T --> R["Text and bounding box"]
    F --> S["Faces, contours and smile probabilities"]
    L --> Q["Labels and confidence"]
    R --> ST["UI StateFlow"]
    S --> ST
    Q --> ST
    ST --> O["Compose image, Canvas overlays and results"]
```

The application uses a ViewModel-driven separation of concerns:

| Component | Responsibility |
| --- | --- |
| [MLKitManager.kt](app/src/main/java/com/cs407/lab08/ml/MLKitManager.kt) | Configure model clients, invoke inference and transform ML Kit outputs |
| [MLKitViewModel.kt](app/src/main/java/com/cs407/lab08/MLKitViewModel.kt) | Manage current image, invoke asynchronous operations and publish result state |
| [MLKitScreen.kt](app/src/main/java/com/cs407/lab08/ui/MLKitScreen.kt) | Image navigation, camera permissions, task selection and custom overlay rendering |
| [MainActivity.kt](app/src/main/java/com/cs407/lab08/MainActivity.kt) | Initialize the Android application and Compose screen |

## Engineering highlights

### 1. Optical character recognition

The application converts a bitmap into an ML Kit `InputImage` and invokes the Latin-script text recognizer. It traverses the returned text blocks and lines to collect their bounding rectangles.

Instead of displaying a separate box for every line, the implementation computes the union of all detected line boxes:

```math
B_{\text{union}}=\left(
\min_i l_i,\;
\min_i t_i,\;
\max_i r_i,\;
\max_i b_i
\right)
```

This creates a single rectangle enclosing the recognized text. The full extracted text is displayed beneath the image. Empty detection and failure responses are handled explicitly.

```mermaid
flowchart LR
    A["Input image"] --> B["ML Kit OCR"]
    B --> C["Text blocks"]
    C --> D["Text lines"]
    D --> E["Collect line rectangles"]
    E --> F["Calculate union rectangle"]
    B --> G["Full recognized text"]
    F --> H["Canvas overlay"]
    G --> I["Text result panel"]
```

### 2. Face detection and facial feature contours

The face detector requests accurate performance mode, all landmarks, all contours and all classifications. For each returned face, the application extracts its bounding box and smiling probability.

A smile is labeled present when the returned probability is at least 0.5. If the SDK does not return a probability, the current implementation substitutes zero. This is a model-based facial expression classification, not a determination of a person's emotions or identity.

The application requests 11 contour types, including face outlines, eyebrows, eyes and lip boundaries. Available contour points are converted into integer coordinate pairs for custom rendering. Although landmark detection is enabled, the result model does not separately expose landmark coordinates.

ML Kit may not return all contour or classification data for every face. The renderer draws only the available results.

### 3. Image labeling and confidence scores

The image labeler uses ML Kit's default pretrained classification model. The manager converts each returned confidence value into a percentage with two decimal places and displays the resulting labels in the output panel.

These are image-level semantic labels, not object detections or bounding boxes. Confidence scores are model outputs, not measured classification accuracy.

### 4. Image-to-screen coordinate transformation

A key implementation challenge is preserving alignment between ML Kit's image-space coordinates and the displayed image.

The Compose image is fitted inside a square container without changing its aspect ratio. The overlay Canvas computes a uniform scale and centering offsets from the original bitmap and display dimensions:

```math
s=\min\left(\frac{W_c}{W_i},\frac{H_c}{H_i}\right)
```

```math
o_x=\frac{W_c-sW_i}{2},
\qquad
o_y=\frac{H_c-sH_i}{2}
```

Every predicted point is then mapped into display coordinates:

```math
x_c=sx_i+o_x,
\qquad
y_c=sy_i+o_y
```

<p align="center">
  <img src="./docs/overlay-transform.svg" alt="Illustration of fitting a rectangular bitmap into a square viewport and transforming prediction coordinates with scale and centering offsets" width="780" />
</p>

*Illustrative geometry showing the exact coordinate mapping used in the source; not an inference screenshot.*

Bounding boxes are rendered in cyan and contour paths in magenta. The same transformation is applied to both, allowing overlays to remain aligned even when the bitmap and viewport have different aspect ratios.

### 5. Asynchronous inference and reactive state

ML Kit exposes asynchronous task callbacks. The manager adapts these callbacks into Kotlin suspend functions using `suspendCancellableCoroutine`.

The ViewModel launches operations in `viewModelScope`, clears old predictions, publishes a task-specific progress message and updates the immutable UI-state data class when results arrive. Compose observes the StateFlow to render the image, annotations and textual output.

```mermaid
sequenceDiagram
    actor User
    participant UI as Compose screen
    participant VM as MLKitViewModel
    participant M as MLKitManager
    participant SDK as On-device ML Kit
    User->>UI: Select image and vision task
    UI->>VM: Request analysis
    VM-->>UI: Publish progress state
    VM->>M: Launch suspend inference
    M->>SDK: Process InputImage
    SDK-->>M: Success or failure callback
    M-->>VM: Formatted result
    VM-->>UI: Publish updated StateFlow
    UI-->>User: Render annotations and output
```

### 6. Camera capture and sample-image navigation

The screen uses Android's Activity Result APIs to request camera permission and invoke `TakePicturePreview()`. The returned bitmap can be passed to the same inference pipeline used for bundled images.

Camera hardware is declared optional in the Android manifest, allowing bundled images to be used on supported devices without a camera. The app analyzes still images on demand; it does not implement continuous live camera-frame inference.

## Technology stack

| Layer | Technology / version |
| --- | --- |
| Language | Kotlin 2.0.21, JVM target 17 |
| UI | Jetpack Compose, Material 3, Canvas |
| State and concurrency | Android ViewModel, Kotlin coroutines, StateFlow |
| OCR | `com.google.mlkit:text-recognition:16.0.1` |
| Face detection | `com.google.mlkit:face-detection:16.1.7` |
| Image labeling | `com.google.mlkit:image-labeling:17.0.9` |
| Camera | Android Activity Result APIs |
| Build | Gradle 8.13, Android Gradle Plugin 8.13.1 |
| Android support | Minimum API 26; compile and target API 36 |

The vision dependencies are the bundled ML Kit artifacts declared by the project, rather than a custom model or a cloud vision API.

## Repository structure

```text
Android-MLKit-OnDevice/
├── app/src/main/
│   ├── java/com/cs407/lab08/
│   │   ├── MainActivity.kt       Application entry point
│   │   ├── MLKitViewModel.kt     UI state and inference orchestration
│   │   ├── ml/
│   │   │   └── MLKitManager.kt   Three ML Kit inference clients
│   │   └── ui/
│   │       ├── MLKitScreen.kt    Image selection and visual overlays
│   │       └── theme/            Compose styling
│   ├── res/drawable/             Eight sample images and app assets
│   └── AndroidManifest.xml       Camera declarations
├── app/build.gradle.kts           Android and ML Kit dependencies
├── docs/
│   └── overlay-transform.svg     Coordinate mapping illustration
├── gradle/                       Build wrapper and version catalog
└── README.md
```

## Run locally

Requirements: Android Studio, JDK 17, Android SDK 36 and an Android device or emulator running API 26 or later.

```bash
git clone https://github.com/sagoyal22/Android-MLKit-OnDevice.git
cd Android-MLKit-OnDevice
./gradlew assembleDebug
```

On Windows, use `gradlew.bat assembleDebug`.

Alternatively, open the repository in Android Studio, sync Gradle and run the app on a device.

1. Select a bundled image using Previous or Next, or capture a camera preview.
2. Select **Text**, **Face** or **Label** to run the corresponding inference task.
3. Inspect the text output and available visual annotations.

The initial build requires dependency downloads. The application uses on-device vision clients and does not implement an image-upload inference backend.

## Current scope and future improvements

- No custom model training, identity recognition, real-time camera streaming or accuracy/latency benchmark is implemented.
- Camera capture uses a preview bitmap rather than a full-resolution image. The current sample-index effect can also overwrite a captured bitmap when its camera sentinel index maps to a different sample; separating camera state from sample navigation would make the flow more robust.
- Input images are passed to ML Kit with a rotation value of zero; explicit orientation handling would improve support for rotated images.
- Face-detection failures currently return an empty list, making errors indistinguishable from successful detections of zero faces.
- Future work could close model clients when no longer needed, guard against stale asynchronous results after switching images, distinguish missing smile probabilities from a negative prediction, and add measured on-device inference benchmarks.
- This README is based on source inspection. The Android app was not built or executed here, so no example predictions, accuracy values or latency measurements are claimed.

## Skills demonstrated

On-device ML integration · Computer vision · OCR · Image classification · Coordinate geometry · Kotlin coroutines · Reactive UI architecture · Android camera integration

Developed by [Saniya Goyal](https://github.com/sagoyal22) as a CS 407 coursework project.
