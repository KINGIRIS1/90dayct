# Desktop App - Architecture Diagram

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     DESKTOP APP (Electron)                       │
│                                                                   │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                   RENDERER PROCESS (React)                 │  │
│  │                                                            │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │  │
│  │  │ DesktopScan  │  │   Settings   │  │    App.js    │   │  │
│  │  │  Component   │  │  Component   │  │              │   │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘   │  │
│  │         │                  │                              │  │
│  │         └──────────────────┴───────────────┐             │  │
│  │                                             │             │  │
│  │                                    window.electronAPI     │  │
│  │                                             │             │  │
│  └─────────────────────────────────────────────┼─────────────┘  │
│                                                │                 │
│                                          IPC Bridge              │
│                                                │                 │
│  ┌─────────────────────────────────────────────┼─────────────┐  │
│  │                 PRELOAD.js (contextBridge)  │             │  │
│  │                                             │             │  │
│  │  Exposed APIs:                              │             │  │
│  │  • selectFiles()                            │             │  │
│  │  • selectFolder()                           │             │  │
│  │  • processDocumentOffline()                 │             │  │
│  │  • getBackendUrl() / setBackendUrl()        │             │  │
│  └─────────────────────────────────────────────┼─────────────┘  │
│                                                │                 │
│  ┌─────────────────────────────────────────────┼─────────────┐  │
│  │                    MAIN PROCESS             │             │  │
│  │                     (main.js)               │             │  │
│  │                                             ▼             │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │  │
│  │  │   Window     │  │ IPC Handlers │  │ electron-    │   │  │
│  │  │  Management  │  │              │  │    store     │   │  │
│  │  └──────────────┘  └──────┬───────┘  └──────────────┘   │  │
│  │                           │                              │  │
│  └───────────────────────────┼──────────────────────────────┘  │
└─────────────────────────────┼──────────────────────────────────┘
                              │
                    ┌─────────┴─────────┐
                    │                   │
                    ▼                   ▼
          ┌──────────────────┐  ┌──────────────────┐
          │  LOCAL PYTHON    │  │  BACKEND API     │
          │  (Offline OCR)   │  │  (Cloud Boost)   │
          └──────────────────┘  └──────────────────┘
```

## 📊 Data Flow - Offline Mode

```
User Action: Click "Chọn file"
    │
    ▼
┌─────────────────────────────────┐
│ React: DesktopScanner.js        │
│ handleSelectFiles()              │
└─────────────┬───────────────────┘
              │
              ▼
┌─────────────────────────────────┐
│ IPC: window.electronAPI         │
│ .selectFiles()                   │
└─────────────┬───────────────────┘
              │
              ▼
┌─────────────────────────────────┐
│ Main: electron/main.js          │
│ dialog.showOpenDialog()          │
└─────────────┬───────────────────┘
              │
              ▼
User selects files → Returns paths
              │
              ▼
React displays selected files


User Action: Click "Offline OCR"
    │
    ▼
┌─────────────────────────────────┐
│ React: handleProcessFiles(false)│
└─────────────┬───────────────────┘
              │
              ▼
┌─────────────────────────────────┐
│ For each file:                  │
│ processOffline(file)             │
└─────────────┬───────────────────┘
              │
              ▼
┌─────────────────────────────────┐
│ IPC: electronAPI                │
│ .processDocumentOffline(path)    │
└─────────────┬───────────────────┘
              │
              ▼
┌─────────────────────────────────┐
│ Main: spawn Python process      │
│ python3 process_document.py     │
└─────────────┬───────────────────┘
              │
              ▼
┌─────────────────────────────────┐
│ Python: process_document.py     │
│ 1. OCREngine.extract_text()     │
│ 2. RuleClassifier.classify()    │
│ 3. Return JSON result           │
└─────────────┬───────────────────┘
              │
              ▼
┌─────────────────────────────────┐
│ Main: Receive Python stdout     │
│ Parse JSON                       │
└─────────────┬───────────────────┘
              │
              ▼
┌─────────────────────────────────┐
│ IPC: Return to renderer         │
└─────────────┬───────────────────┘
              │
              ▼
┌─────────────────────────────────┐
│ React: Display result           │
│ • Doc type                       │
│ • Short code                     │
│ • Confidence bar                 │
│ • Method badge                   │
│ • Cloud boost recommendation     │
└─────────────────────────────────┘
```

## 🌐 Data Flow - Cloud Boost Mode

```
User: Configure backend URL (one-time)
    │
    ▼
Settings.js → setBackendUrl()
    │
    ▼
electron-store (persistent)


User Action: Click "Cloud Boost"
    │
    ▼
┌─────────────────────────────────┐
│ React: handleProcessFiles(true) │
└─────────────┬───────────────────┘
              │
              ▼
┌─────────────────────────────────┐
│ processCloudBoost(file)          │
│ • Read file                      │
│ • Create FormData                │
└─────────────┬───────────────────┘
              │
              ▼
┌─────────────────────────────────┐
│ axios POST request               │
│ → {backendUrl}/api/analyze-doc   │
└─────────────┬───────────────────┘
              │
              ▼
┌─────────────────────────────────┐
│ Backend: server.py              │
│ GPT-4 Vision processing          │
└─────────────┬───────────────────┘
              │
              ▼
┌─────────────────────────────────┐
│ Response: 93%+ accuracy         │
└─────────────┬───────────────────┘
              │
              ▼
┌─────────────────────────────────┐
│ React: Display result           │
│ ☁️ Cloud Boost badge            │
└─────────────────────────────────┘
```

## 🔐 Security Architecture

```
┌────────────────────────────────────────────┐
│          Renderer Process (React)          │
│         - No Node.js access                │
│         - No file system access            │
│         - Only via electronAPI             │
└──────────────┬─────────────────────────────┘
               │
               │ contextBridge (secure)
               │
┌──────────────▼─────────────────────────────┐
│           Preload Script                   │
│   - Whitelist specific APIs                │
│   - Input validation                       │
│   - contextIsolation: true                 │
└──────────────┬─────────────────────────────┘
               │
               │ IPC (validated)
               │
┌──────────────▼─────────────────────────────┐
│            Main Process                    │
│   - Full Node.js & OS access               │
│   - Handle sensitive operations            │
│   - electron-store (encrypted)             │
└────────────────────────────────────────────┘
```

## 📁 File Structure

```
desktop-app/
│
├── electron/                   # Main & Preload
│   ├── main.js                # Electron entry point
│   └── preload.js             # Secure IPC bridge
│
├── python/                    # OCR Engine
│   ├── ocr_engine.py         # PaddleOCR wrapper
│   ├── rule_classifier.py    # Rule-based classifier
│   ├── process_document.py   # Main processing script
│   └── requirements.txt      # Python dependencies
│
├── src/                       # React App
│   ├── components/
│   │   ├── DesktopScanner.js # Main UI
│   │   └── Settings.js       # Config UI
│   ├── App.js                # Root component
│   ├── App.css               # Animations
│   ├── index.js              # React entry
│   └── index.css             # Tailwind imports
│
├── public/
│   └── index.html            # HTML template
│
├── build/                    # Production build (after yarn build)
├── dist/                     # Electron packages (after electron-build)
│
├── package.json              # Dependencies & scripts
├── tailwind.config.js        # Tailwind setup
├── postcss.config.js         # PostCSS setup
├── .gitignore
├── README.md
└── QUICK_START_VI.md
```

## ⚙️ Configuration Management

```
┌────────────────────────────────┐
│     electron-store             │
│                                │
│  Persisted Config:             │
│  {                             │
│    "backendUrl": "..."         │
│  }                             │
│                                │
│  Location:                     │
│  • Windows: %APPDATA%          │
│  • macOS: ~/Library/App Support│
│  • Linux: ~/.config            │
└────────────────────────────────┘
```

## 🚀 Build Pipeline

```
Development:
  yarn electron-dev
      │
      ├─→ Start React dev server (port 3000)
      │
      └─→ Launch Electron window
            │
            └─→ Load http://localhost:3000


Production:
  yarn build
      │
      └─→ react-scripts build
            │
            └─→ Create optimized /build

  yarn electron-build
      │
      └─→ electron-builder
            │
            ├─→ Package app + dependencies
            ├─→ Include Python files
            ├─→ Create installers
            │
            └─→ Output to /dist
                  │
                  ├─→ Windows: .exe
                  ├─→ macOS: .dmg
                  └─→ Linux: .AppImage
```

## 🔄 State Management

```
React Component State:
  ├─ selectedFiles[]        # User-selected files
  ├─ processing (bool)       # Is currently processing
  ├─ results[]              # Processing results
  ├─ progress {current, total}
  └─ backendUrl (string)    # For cloud boost

Persistent State (electron-store):
  └─ backendUrl             # Survives app restart

Python State:
  ├─ OCREngine singleton    # Lazy initialization
  └─ RuleClassifier instance
```

---

**Last Updated:** Phase 1 Complete
**Architecture Status:** Stable, Ready for Testing
