# PeerLearningAI 🎓🤖

An immersive VR classroom experience that brings AI-powered learning to life. Interact with intelligent peer avatars and teachers in a realistic 3D educational environment built for Meta Quest.

## 📖 Overview

PeerLearningAI is a Unity-based virtual reality application that simulates a real-life classroom environment. Students can engage with AI-powered peer characters who can answer questions and assist with learning, while a virtual teacher conducts lessons within an interactive 3D building.

## ✨ Features

- **🎭 Realistic VR Classroom**: Fully immersive 3D classroom environment with interactive elements
- **🤖 AI-Powered Peers**: Virtual classmates equipped with LLM capabilities to answer questions and engage in conversations
- **👨‍🏫 Virtual Teacher**: AI teacher that conducts lessons and provides educational content
- **🎤 Voice Interaction**: Speech-to-text using Whisper AI for natural voice conversations
- **🔊 Text-to-Speech**: Natural voice responses from AI characters
- **👤 Custom Avatars**: Ready Player Me integration for personalized avatar creation
- **🥽 Meta Quest Support**: Optimized for Meta Quest VR headsets

## 🛠️ Technologies Used

- **Unity Engine** - Game development platform
- **Meta XR SDK** - VR functionality for Oculus/Meta Quest devices
- **Ready Player Me** - Avatar creation and customization
- **Llama 3.2 3B** - Local LLM for intelligent peer responses
- **Whisper AI** - Speech recognition and transcription
- **Unity XR Interaction Toolkit** - VR interactions and locomotion
- **TextMeshPro** - Enhanced text rendering

## 📁 Project Structure

```
PeerLearningAI/
├── VRVoice/              # Voice interaction components
├── Classroom Newest/     # Main classroom scene and assets
├── TEST WhisperAI/       # Whisper AI integration
├── TTS test/             # Text-to-speech testing
├── Classroom/            # Classroom prefabs and models
├── Avator/               # Ready Player Me avatar system
└── My project/           # Additional project resources
```

## 🚀 Getting Started

### Prerequisites

- **Unity** 2021.3 LTS or newer
- **Meta Quest** headset (Quest 2/3/Pro)
- **Local LLM Server** running Llama 3.2 3B on `http://localhost:1234`
- **Windows/macOS** development environment

### Installation

1. Clone this repository:
```bash
git clone https://github.com/yourusername/PeerLearningAI.git
cd PeerLearningAI
```

2. Open the project in Unity Hub:
   - Add the `Classroom Newest` folder as a Unity project
   - Let Unity import all assets and dependencies

3. Set up the LLM server:
   - Install and run a local LLM server (e.g., LM Studio, Ollama)
   - Load the Llama 3.2 3B Instruct model
   - Ensure it's running on `http://localhost:1234`

4. Configure Meta Quest development:
   - Enable Developer Mode on your Quest device
   - Install Oculus/Meta Quest app on your PC
   - Connect your headset via USB or Air Link

### Building for Quest

1. Go to **File > Build Settings**
2. Switch platform to **Android**
3. Select your connected Quest device
4. Click **Build and Run**

## 🎮 How to Use

1. **Put on your VR headset** and launch the application
2. **Create your avatar** using the Ready Player Me interface
3. **Enter the classroom** and explore the 3D environment
4. **Approach AI peers** to start conversations
5. **Ask questions** using your voice - Whisper AI will transcribe your speech
6. **Receive answers** from AI-powered peers through text-to-speech
7. **Attend lessons** taught by the virtual teacher

## 🔧 Configuration

### API Settings
The LLM API endpoint can be configured in `APItransfer.cs`:
```csharp
private string apiUrl = "http://localhost:1234/v1/chat/completions";
```

### Model Selection
Change the AI model in the API request:
```csharp
model = "llama-3.2-3b-instruct"
```

## 📝 Key Scripts

- `APItransfer.cs` - Handles communication with the LLM API
- `Connectscript.cs` / `TextTransfer.cs` - Manages text transfer between UI components
- `Whisper.cs` - Speech-to-text integration
- Various Meta XR and Ready Player Me scripts for VR functionality

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Submit pull requests

## 📄 License

This project is open source and available under the MIT License.

## 🙏 Acknowledgments

- **Ready Player Me** for avatar technology
- **Meta** for XR development tools
- **OpenAI** for Whisper AI
- **Meta AI** for Llama models
- Unity Asset Store contributors for classroom assets

## 📧 Contact

For questions or feedback, please open an issue on GitHub.

---

*Built with ❤️ using Unity and AI*

