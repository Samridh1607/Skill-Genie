# 🧞‍♂️ Skill-Genie: AI-Powered Conversational Assistant

<div align="center">

![License](https://img.shields.io/badge/License-MIT-blue.svg)
![Python](https://img.shields.io/badge/Python-3.9+-yellow.svg)
![Flask](https://img.shields.io/badge/Flask-3.0.3-green.svg)
![Dialogflow](https://img.shields.io/badge/Dialogflow-CX-orange.svg)
![Status](https://img.shields.io/badge/Status-Active-success.svg)

</div>

## 📋 Overview

Skill-Genie is an intelligent conversational assistant built with Google's Dialogflow CX and Flask. The application provides a modern, responsive chat interface where users can interact with an AI assistant through text or voice input, facilitating natural and engaging conversations.

## 🏗️ System Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        A[Web Browser] --> B[Chat Interface]
        B --> C[Voice Input]
        B --> D[Text Input]
        B --> E[File Upload]
    end
    
    subgraph "Application Layer"
        F[Flask Server] --> G[Route Handlers]
        G --> H[Chat Endpoint]
        G --> I[Upload Endpoint]
        G --> J[Page Routes]
    end
    
    subgraph "AI/NLU Layer"
        K[Dialogflow API] --> L[Session Manager]
        L --> M[Intent Recognition]
        M --> N[Response Generation]
    end
    
    subgraph "Storage"
        O[Static Files]
        P[Uploaded Files]
        Q[Templates]
    end
    
    B --> F
    H --> K
    I --> O
    I --> P
    F --> Q
    
    style A fill:#e1f5ff
    style F fill:#fff4e6
    style K fill:#f3e5f5
    style O fill:#e8f5e9
```

## ✨ Features

| Feature | Description | Status |
|---------|-------------|--------|
| 🤖 **AI-Powered Conversations** | Leverages Google's Dialogflow CX for natural language understanding | ✅ Active |
| 🎙️ **Voice Input Support** | Speak directly to the assistant with speech-to-text capabilities | ✅ Active |
| 💬 **Chat History** | Maintains conversation history for easy reference | ✅ Active |
| 📎 **File Upload** | Support for attachments in conversations (up to 16MB) | ✅ Active |
| 📱 **Responsive Design** | Mobile-friendly interface using Tailwind CSS | ✅ Active |
| 🔊 **Text-to-Speech** | Voice responses for accessibility | ✅ Active |
| 🎨 **Modern UI** | Clean, intuitive interface with Accenture-inspired theming | ✅ Active |
| 🌍 **Multi-Language** | English language support with extensible architecture | ✅ Active |

## 🔄 Conversation Flow

```mermaid
sequenceDiagram
    participant User
    participant Browser
    participant Flask
    participant Dialogflow
    
    User->>Browser: Enter message/voice input
    Browser->>Flask: POST /chat
    Flask->>Dialogflow: Send text query
    Note over Dialogflow: Process intent<br/>Match patterns<br/>Generate response
    Dialogflow-->>Flask: Return response
    Flask-->>Browser: JSON response
    Browser-->>User: Display message
    
    opt File Upload
        User->>Browser: Attach file
        Browser->>Flask: POST /upload
        Flask->>Flask: Validate & save file
        Flask-->>Browser: File URL
        Browser-->>User: Confirm upload
    end
```

## 🛠️ Technology Stack

| Layer | Component | Technology | Version | Purpose |
|-------|-----------|------------|---------|---------|
| **Backend** | Web Framework | Flask | 3.0.3 | HTTP server and routing |
| | WSGI Server | Gunicorn | 23.0.0 | Production server |
| | HTTP Library | Werkzeug | 3.0.3 | Request/response handling |
| **AI/NLU** | Conversational AI | Google Dialogflow CX | Latest | Natural language understanding |
| | SDK | google-cloud-dialogflow-cx | Latest | API integration |
| **Frontend** | UI Framework | Tailwind CSS | Latest | Responsive styling |
| | JavaScript | Vanilla JS | ES6+ | Client-side logic |
| | Templates | Jinja2 | (Flask) | Server-side rendering |
| **Storage** | File System | Local/Cloud | - | Static assets & uploads |
| **Language** | Runtime | Python | 3.9+ | Core application logic |

## 🚀 Getting Started

### Prerequisites

- Python 3.9 or higher
- Google Cloud account with Dialogflow CX enabled
- Google Cloud credentials configured

### Installation

1. **Clone the repository**

```bash
git clone https://github.com/Yash-Kavaiya/Skill-genie.git
cd Skill-genie
```

2. **Create and activate a virtual environment (recommended)**

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install dependencies**

```bash
pip install -r requirements.txt
```

4. **Set up environment variables**

For Google Cloud authentication, you'll need to set up credentials:

```bash
export GOOGLE_APPLICATION_CREDENTIALS="path/to/your-credentials.json"
```

On Windows:
```cmd
set GOOGLE_APPLICATION_CREDENTIALS=path\to\your-credentials.json
```

5. **Run the application**

```bash
python main.py
```

The application will be available at `http://localhost:8080`.

## 🧩 Project Structure

```mermaid
graph LR
    A[skill-genie/] --> B[main.py]
    A --> C[dialogflow_api.py]
    A --> D[requirements.txt]
    A --> E[static/]
    A --> F[templates/]
    
    E --> E1[css/]
    E --> E2[js/]
    E --> E3[uploads/]
    
    F --> F1[index.html]
    F --> F2[my-trips.html]
    F --> F3[destinations.html]
    F --> F4[travel-information.html]
    F --> F5[executive-club.html]
    
    style B fill:#ffeb3b
    style C fill:#ffeb3b
    style D fill:#4caf50
    style E fill:#2196f3
    style F fill:#ff9800
```

### Directory Details

| Path | Type | Description |
|------|------|-------------|
| `main.py` | File | Flask application entry point with routes and configuration |
| `dialogflow_api.py` | File | Dialogflow CX API integration and session management |
| `requirements.txt` | File | Python package dependencies |
| `static/` | Directory | Static assets (CSS, JavaScript, uploads) |
| `static/css/` | Directory | Stylesheet files |
| `static/js/` | Directory | Client-side JavaScript |
| `static/uploads/` | Directory | User-uploaded files storage |
| `templates/` | Directory | Jinja2 HTML templates |
| `templates/index.html` | File | Main chat interface |
| `templates/my-trips.html` | File | User trips management page |
| `templates/destinations.html` | File | Travel destinations browser |
| `templates/travel-information.html` | File | Travel information resources |
| `templates/executive-club.html` | File | Executive club features |

## 📡 API Endpoints

| Method | Endpoint | Description | Request Body | Response |
|--------|----------|-------------|--------------|----------|
| `GET` | `/` | Main chat interface | - | HTML page |
| `POST` | `/chat` | Send message to chatbot | `{"message": "string"}` | `{"response": "string"}` |
| `POST` | `/upload` | Upload file attachment | FormData with file | `{"success": true, "filename": "...", "url": "..."}` |
| `GET` | `/my-trips` | User trips page | - | HTML page |
| `GET` | `/destinations` | Destinations page | - | HTML page |
| `GET` | `/travel-information` | Travel info page | - | HTML page |
| `GET` | `/executive-club` | Executive club page | - | HTML page |

## 🔧 Configuration

### Application Settings

| Setting | Value | Location | Description |
|---------|-------|----------|-------------|
| **Project ID** | gen-ai-guru-gdg-pune | `dialogflow_api.py` | Google Cloud project identifier |
| **Agent ID** | ffff32e4-24a6-44de-9450-2475f80cc583 | `dialogflow_api.py` | Dialogflow CX agent ID |
| **Location** | global | `dialogflow_api.py` | Agent region/location |
| **Language** | en-us | `dialogflow_api.py` | Default conversation language |
| **Port** | 8080 | `main.py` | Application server port |
| **Debug Mode** | True | `main.py` | Development debug mode |

### File Upload Settings

| Parameter | Value | Description |
|-----------|-------|-------------|
| **Max File Size** | 16 MB | Maximum upload size limit |
| **Upload Directory** | `static/uploads/` | File storage location |
| **Allowed Extensions** | txt, pdf, png, jpg, jpeg, gif, doc, docx, xls, xlsx | Permitted file types |

To modify these configurations, update the settings in `main.py` and `dialogflow_api.py`.

## 🌐 Deployment

The application can be deployed to any cloud platform that supports Python applications.

### Deployment Options

| Platform | Complexity | Cost | Best For |
|----------|------------|------|----------|
| **Google Cloud App Engine** | Low | Pay-as-you-go | Seamless GCP integration |
| **Google Cloud Run** | Medium | Very low | Containerized deployments |
| **Heroku** | Low | Free tier available | Quick prototyping |
| **AWS Elastic Beanstalk** | Medium | Pay-as-you-go | AWS ecosystem |
| **DigitalOcean App Platform** | Low | Starting at $5/mo | Simple hosting |
| **Azure App Service** | Medium | Pay-as-you-go | Microsoft ecosystem |

### Google Cloud Platform Deployment

```mermaid
flowchart TD
    A[Install gcloud CLI] --> B[Initialize Project]
    B --> C{Choose Platform}
    
    C -->|App Engine| D[Configure app.yaml]
    C -->|Cloud Run| E[Create Dockerfile]
    
    D --> F[gcloud app deploy]
    E --> G[gcloud run deploy]
    
    F --> H[Application Live]
    G --> H
    
    H --> I[Configure Custom Domain]
    H --> J[Set Environment Variables]
    H --> K[Monitor Logs]
    
    style A fill:#4285f4
    style H fill:#0f9d58
    style I fill:#f4b400
    style J fill:#f4b400
    style K fill:#f4b400
```

#### App Engine Deployment

1. Make sure you have the gcloud CLI installed
2. Initialize your project:
```bash
gcloud init
```
3. Deploy to App Engine:
```bash
gcloud app deploy
```

#### Cloud Run Deployment

1. Build the container:
```bash
gcloud builds submit --tag gcr.io/PROJECT_ID/skill-genie
```
2. Deploy to Cloud Run:
```bash
gcloud run deploy skill-genie --image gcr.io/PROJECT_ID/skill-genie --platform managed
```

## 💡 Usage Example

Once the application is running, you can interact with Skill-Genie through various features:

### User Interaction Flow

```mermaid
flowchart TD
    Start([User Opens App]) --> A{Choose Input Method}
    
    A -->|Text| B[Type Message]
    A -->|Voice| C[Click Microphone]
    A -->|File| D[Click Attachment]
    
    B --> E[Send Message]
    C --> F[Record Audio]
    F --> G[Convert to Text]
    G --> E
    
    D --> H[Select File]
    H --> I[Upload File]
    I --> J[File Confirmed]
    
    E --> K[AI Processing]
    J --> K
    
    K --> L[Display Response]
    L --> M{Continue?}
    
    M -->|Yes| A
    M -->|No| End([End Session])
    
    style Start fill:#4caf50
    style End fill:#f44336
    style K fill:#ff9800
    style L fill:#2196f3
```

### Quick Start Guide

| Step | Action | Description |
|------|--------|-------------|
| 1️⃣ | **Start Conversation** | Click "New Conversation" to begin |
| 2️⃣ | **Choose Input** | Type message or use voice input |
| 3️⃣ | **Send Message** | Press Enter or click Send button |
| 4️⃣ | **Attach Files** | Click paperclip icon to upload documents |
| 5️⃣ | **View History** | Navigate through conversation history |
| 6️⃣ | **Voice Response** | Enable audio to hear responses |

## 📚 Contributing

Contributions are welcome! We appreciate your help in making Skill-Genie better.

### Contribution Process

```mermaid
gitGraph
    commit id: "main"
    branch feature/amazing-feature
    checkout feature/amazing-feature
    commit id: "Add feature"
    commit id: "Add tests"
    commit id: "Update docs"
    checkout main
    merge feature/amazing-feature
    commit id: "Release"
```

### How to Contribute

| Step | Command | Description |
|------|---------|-------------|
| 1️⃣ **Fork** | Click "Fork" on GitHub | Create your own copy |
| 2️⃣ **Clone** | `git clone https://github.com/YOUR_USERNAME/Skill-genie.git` | Clone to local machine |
| 3️⃣ **Branch** | `git checkout -b feature/amazing-feature` | Create feature branch |
| 4️⃣ **Code** | Make your changes | Implement your feature |
| 5️⃣ **Test** | `python -m pytest` | Ensure tests pass |
| 6️⃣ **Commit** | `git commit -m 'Add some amazing feature'` | Commit with clear message |
| 7️⃣ **Push** | `git push origin feature/amazing-feature` | Push to your fork |
| 8️⃣ **PR** | Open Pull Request | Submit for review |

### Contribution Guidelines

- ✅ Follow existing code style and conventions
- ✅ Add tests for new features
- ✅ Update documentation as needed
- ✅ Keep commits atomic and well-described
- ✅ Ensure all tests pass before submitting PR
- ✅ Reference related issues in PR description

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🔒 Security Considerations

| Area | Measure | Status |
|------|---------|--------|
| **Authentication** | Google Cloud credentials required | ✅ |
| **File Upload** | Extension validation & size limits | ✅ |
| **Session Management** | UUID-based session IDs | ✅ |
| **Environment Variables** | Sensitive data in env vars | ✅ |
| **HTTPS** | Recommended for production | ⚠️ Configure |
| **Rate Limiting** | Consider implementing | 📝 TODO |

## 📊 Performance Metrics

```mermaid
graph LR
    A[Request] --> B{Processing}
    B --> C[< 100ms Local]
    B --> D[< 500ms Dialogflow]
    B --> E[< 2s File Upload]
    
    style C fill:#0f9d58
    style D fill:#f4b400
    style E fill:#f4b400
```

### Expected Response Times

| Operation | Average Time | Max Time |
|-----------|--------------|----------|
| Page Load | 50-100ms | 200ms |
| Text Message | 200-500ms | 1000ms |
| Voice Input | 300-800ms | 1500ms |
| File Upload (1MB) | 500-1000ms | 2000ms |

## 🐛 Troubleshooting

### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| **Connection Error** | Missing credentials | Set `GOOGLE_APPLICATION_CREDENTIALS` |
| **Upload Fails** | File too large | Check file size (max 16MB) |
| **No Response** | Dialogflow timeout | Check network and API quota |
| **Port in Use** | Another service running | Change port in `main.py` or stop conflicting service |
| **Import Error** | Missing dependencies | Run `pip install -r requirements.txt` |

## 📈 Roadmap

```mermaid
timeline
    title Project Roadmap
    section Q1 2024
        Enhanced NLU : Multi-language support
                    : Custom entity recognition
    section Q2 2024
        Analytics : User behavior tracking
                 : Performance monitoring
    section Q3 2024
        Integration : Third-party APIs
                   : Webhook support
    section Q4 2024
        Mobile App : iOS and Android apps
                  : Push notifications
```

## 🙏 Acknowledgements

| Resource | Purpose | Link |
|----------|---------|------|
| **Google Cloud Dialogflow CX** | Conversational AI capabilities | [Documentation](https://cloud.google.com/dialogflow) |
| **Flask** | Web framework | [Website](https://flask.palletsprojects.com/) |
| **Tailwind CSS** | UI styling framework | [Website](https://tailwindcss.com/) |
| **Font Awesome** | Icon library | [Website](https://fontawesome.com/) |
| **Gunicorn** | WSGI HTTP Server | [Documentation](https://gunicorn.org/) |

---

<div align="center">

**Made with ❤️ by the Skill-Genie Team**

[Report Bug](https://github.com/Yash-Kavaiya/Skill-genie/issues) • [Request Feature](https://github.com/Yash-Kavaiya/Skill-genie/issues) • [Documentation](https://github.com/Yash-Kavaiya/Skill-genie/wiki)

</div>
