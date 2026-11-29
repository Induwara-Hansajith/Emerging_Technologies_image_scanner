# Emerging_Technologies_image_scanner
Emerging Technologies group 44 project (Image embedded malware detector)

Core Features :

Proposal Baseline (F1–F6)

F1 — Desktop Dashboard & Manual Scanner: Drag-and-drop WPF interface for scanning individual images or folders and viewing scan history logs.
F2 — Real-Time Download Folder Watcher: Event-driven monitoring of browser and email download folders using .NET FileSystemWatcher.
F3 — Taskbar System Tray & Auto-Startup: Runs silently in the Windows System Tray (NotifyIcon) with low idle RAM usage and optional Windows startup launch.
F4 — Stage 1 Algorithmic Byte & Math Scanner: Inspects the first 8 Magic Header bytes, EXIF/text metadata scripts, trailing End-of-File (EOF) bytes, and LSB Shannon Entropy / Chi-Square ($\chi^2$) statistics.
F5 — Stage 2 Local ONNX Neural Network: Runs a trained Convolutional Neural Network (CNN) with Spatial Rich Model (SRM) high-pass filters locally via Microsoft.ML.OnnxRuntime.
F6 — Automated Quarantine & Windows Alerts: Moves flagged images into a restricted .quarantine vault and displays native Windows Toast notifications.

Full Application Extensions (F7–F12)

F7 — Cloud AI Security Agent: Uses Semantic Kernel to analyze Stage 1/2 telemetry and provide plain-English threat explanations.
F8 — Messaging App Cache Monitoring: Monitors auto-downloaded images in Discord, WhatsApp Desktop, and Telegram cache folders.
F9 — Image Sanitization ("Clean & Save Safe Copy"): Strips EXIF metadata, truncates extra EOF bytes, and cleans pixel LSBs to recover a safe, viewable copy.
F10 — Multi-Domain AI Training: Trained across real camera photos (ALASKA2), AI-generated art, and graphic designs/screenshots.
F11 — YARA Signature Engine: Scans raw file bytes and metadata against YARA malware rules (image_malware_rules.yar).
F12 — Performance Optimization: Producer-consumer System.Threading.Channels queue, texture-guided $256 \times 256$ patch cropping, and DirectML GPU acceleration.

Project Structure: 

Emerging_Technologies_image_scanner/
├── .gitignore
├── README.md
├── 1_Python_AI_Model/                  # Python AI Training Workspace
│   ├── dataset/                        # Clean & stego image sets (git-ignored)
│   ├── build_multidomain_dataset.py    # Generates LSB & DCT stego training pairs
│   ├── srm_highpass_filters.py         # 30 SRM high-pass residual filters
│   ├── train_cnn_model.py              # Trains PyTorch CNN & outputs metrics
│   ├── export_to_onnx.py               # Exports best_model.pth -> stego_model.onnx
│   └── requirements.txt
│
└── Stego_Image_Detector/               # Visual Studio C# (.NET 8 WPF) Solution
    ├── Stego_Image_Detector.slnx
    └── Stego_Image_Detector/
        ├── App.xaml / MainWindow.xaml
        ├── 1_UI_Views/                 # HomeView, QuarantineView, HistoryView, SettingsView
        ├── 2_Background_And_Watcher/   # SystemTrayService, FolderWatcherService, ScanQueueChannel
        ├── 3_Stage1_ByteScanner/       # HeaderAndEofScanner, MetadataScriptScanner, YaraRuleScanner, LsbAndDctMathScanner
        ├── 4_Stage2_LocalAI/           # TexturePatchCropper, OnnxStegoEngine
        ├── 5_Stage3_AiAgent_And_Actions/ # ScanPipelineOrchestrator, QuarantineManager, ImageSanitizerService, CloudAiSecurityAgent, WindowsToastAlert
        ├── 6_Models_And_Logs/          # ThreatTelemetryReport, ScanLogEntry, HistoryStorageService
        └── Assets/                     # shield_icon.ico, stego_model.onnx, image_malware_rules.yar


Tech Stack: 

Desktop App & Background Service: C# (.NET 8), WPF, System.IO.FileSystemWatcher, System.Threading.Channels, NotifyIcon
Image & Byte Analysis: SixLabors.ImageSharp, YARA rules
AI Training (Lab): Python 3.10+, PyTorch, OpenCV, NumPy, Scikit-learn, ALASKA2 Dataset
Local Inference & Agent: Microsoft.ML.OnnxRuntime, Semantic Kernel