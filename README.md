# README.md for PandaCoder

# 🐼 PandaCoder

**AI-Powered Code Assistant & Project Management Tool**

PandaCoder is a professional desktop application that bridges the gap between your existing codebase and AI coding assistants. It provides intelligent code analysis, project scaffolding, backup management, and seamless AI integration for modern software development workflows.
## ✨ Key Advantages

### 1. **Intelligent Code Context Extraction**
- **Smart Directory Scanning**: Recursively scans your project structure with real-time progress tracking
- **Flexible File Filtering**: Filter by file extensions or use pre-configured presets (Python, JavaScript, TypeScript, Java, C++, Go, Rust, etc.)
- **Selective Inclusion**: Choose specific files or entire folders via an intuitive checkbox tree
- **Skip Directories**: Exclude build artifacts, caches, or any unwanted directories from analysis

### 2. **AI-Ready Prompt Generation**
- **Template System**: Pre-built templates for popular AI models (DeepSeek, ChatGPT, Gemini, Claude)
- **Custom Templates**: Create, edit, and manage your own prompt templates
- **Placeholder Support**: Use `{requirements}` and `{code_content}` for dynamic content injection
- **One-Click Copy**: Generated prompts are automatically copied to clipboard, ready to paste into any AI assistant

### 3. **Professional Code Management**
- **Code Editor**: Multi-tab code editor with syntax highlighting for 15+ languages
- **Integrated Terminal**: Built-in command-line terminal with command history and auto-completion
- **Multiple Terminals**: Open multiple terminal tabs for different contexts
- **File Preview**: Real-time preview of selected files before processing

### 4. **Robust Backup & Recovery**
- **Session-Based Backups**: All code changes are grouped into timestamped sessions
- **Tag Snapshots**: Create named snapshots of your entire codebase
- **One-Click Restore**: Restore individual files or entire sessions with a single click
- **Smart Comparison**: Compare backup versions with current files, including content diff detection
- **Auto-Cleanup**: Automatically remove backups older than 7 days (configurable)

### 5. **Comprehensive License & Trial System**
- **Activation Code Support**: Enter activation codes for permanent access
- **Free Trial**: 100 trial uses to evaluate all features
- **Online Application**: Built-in application form for license requests
- **QR Code Payment**: Integrated Alipay and WeChat QR codes for easy purchase
- **Server Synchronization**: Trial and license data synced with cloud server

### 6. **Professional UI/UX Design**
- **Modern Web-Style Interface**: Clean, responsive design with card-based layout
- **Dark/Light Mode Support**: Automatic theme adaptation (coming soon)
- **Toast Notifications**: Non-intrusive feedback for all operations
- **Progress Indicators**: Real-time progress bars for long-running operations
- **Search Functionality**: Built-in search in preview dialogs

### 7. **Multi-Language Support**
- **English & Chinese**: Full UI localization in both languages
- **Real-Time Switching**: Toggle between languages without restart
- **Dynamic Updates**: All UI text updates instantly on language change

### 8. **Advanced File Processing**
- **Size Limit Control**: Set maximum output size (default: 512KB) to prevent oversized prompts
- **Truncation Handling**: Automatically truncates content when size limits are exceeded
- **Encoding Detection**: Handles multiple file encodings (UTF-8, GBK, Latin-1, etc.)
- **Binary File Skipping**: Automatically skips binary files during content extraction

### 9. **Backup Intelligence**
- **Duplicate Detection**: Identifies duplicate file paths and prompts user to select correct version
- **Size Reduction Warnings**: Alerts when new code is >40% smaller than original
- **Content Comparison**: Compares file contents when sizes match to detect actual changes
- **Color-Coded Status**: Visual indicators for new, modified, identical, and warning states

### 10. **Seamless Git Integration**
- **Git-Aware**: Respects `.gitignore` patterns (future feature)
- **Version Control Friendly**: Excludes configuration, logs, and backup directories by default

## 🚀 Quick Start

### Prerequisites
- Python 3.9 or higher
- PySide6
- Requests library

### Installation

```bash
# Clone the repository
git clone https://github.com/zhihua4aii/PandaCoder.git
cd PandaCoder

# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install dependencies
pip install PySide6 requests

# Run PandaCoder
python FreeCoder.py
```

### First Use

1. **Select your project directory** using the Browse button or enter path manually
2. **Click Scan** to analyze the directory structure
3. **Filter files** by selecting desired extensions or using presets
4. **Select specific files/folders** in the file tree
5. **Enter your requirements** in the input area
6. **Choose an AI template** or use custom templates
7. **Generate Preview** - your prompt is automatically copied to clipboard
8. **Paste into your AI assistant** (DeepSeek, ChatGPT, etc.)

### Applying AI-Generated Code

1. After receiving AI response, paste it into the Code Apply dialog
2. PandaCoder automatically parses file paths and content
3. Review changes with detailed size and content comparison
4. Select files to apply and confirm
5. Automatic backup before applying changes
6. Restore anytime from Backup Manager

---

## 📋 Use Cases

### For Developers
- **Project Initialization**: Generate project structure from AI suggestions
- **Code Review**: Extract entire codebase context for AI review
- **Refactoring**: Provide existing code as baseline for refactoring requests
- **Documentation Generation**: Feed codebase to AI for documentation generation

### For Teams
- **Code Standardization**: Use templates to enforce consistent AI prompts
- **Knowledge Transfer**: Share project context with AI for onboarding assistance
- **Backup Management**: Track all AI-assisted code changes with session-based backups

### For AI Model Testing
- **Compare Models**: Use different templates to test multiple AI models
- **Prompt Engineering**: Iterate on prompt templates with real code context
- **Performance Evaluation**: Consistent context extraction for fair model comparison

---

## 🛠️ Technical Specifications

| Feature | Specification |
|---------|---------------|
| **Framework** | PySide6 (Qt6 for Python) |
| **Supported OS** | macOS, Windows, Linux |
| **File Encoding** | UTF-8, GBK, Latin-1, CP1252, ISO-8859-1 |
| **Max Output Size** | Configurable (default: 512KB) |
| **Trial Uses** | 100 (server-synced) |
| **Template Format** | JSON with `{requirements}` and `{code_content}` placeholders |
| **Backup Retention** | 7 days (auto-cleanup) |
| **Language Support** | English, Chinese |

---

## 📁 Project Structure

```
PandaCoder/
├── FreeCoder.py              # Main application entry point
├── styles.py                 # UI styles and themes
├── language_manager.py       # Internationalization
├── template_manager.py       # AI prompt template management
├── backup_manager.py         # Backup and restore system
├── license_client.py         # License and trial management
├── code_apply_dialog.py      # AI code application interface
├── code_terminal_dialog.py   # Code editor + terminal
├── about_dialog.py           # About dialog with legal terms
├── announcement_manager.py   # Server announcements
├── version_manager.py        # Update checking
├── config/                   # User configuration (gitignored)
├── logs/                     # Application logs (gitignored)
├── backups/                  # Code backups (gitignored)
└── templates.json            # Custom templates (shared)
```

---

## 🔧 Configuration

### .gitignore for Your Projects
PandaCoder automatically respects these exclusions:
- `config/` - User settings
- `logs/` - Debug logs  
- `backups/` - Code backups

### Custom Templates
Create custom templates in `templates.json`:
```json
{
  "MyTemplate": {
    "name": "MyTemplate",
    "description": "Custom template for my workflow",
    "template": "Context: {code_content}\n\nTask: {requirements}\n\nPlease help..."
  }
}
```

---

## 🤝 Contributing

While PandaCoder is currently a commercial product, we welcome:
- Bug reports and feature requests via GitHub Issues
- Documentation improvements
- Translation contributions

---

## 📄 License

Commercial license. Contact for licensing inquiries.

---

## 📞 Support

- **GitHub Issues**: [Report bugs or request features](https://github.com/zhihua4aii/PandaCoder/issues)
- **Email**: support@pandacoder.com
- **Website**: https://pandacoder.com

---

## 🙏 Acknowledgments

Built with:
- [PySide6](https://www.qt.io/qt-for-python) - Qt for Python
- [Requests](https://docs.python-requests.org/) - HTTP library
- [DeepSeek](https://deepseek.com/) - AI model inspiration

---

## 📊 Version History

### v1.0.0 (Current)
- Initial release
- Directory scanning and file tree
- Template system for AI models
- Backup and restore functionality
- License and trial system
- Multi-language support (EN/ZH)
- Code editor with terminal
- Announcement system

---

**Made with ❤️ for developers who leverage AI in their daily workflow**

[Report Issue](https://github.com/zhihua4aii/PandaCoder/issues) · [Request Feature](https://github.com/zhihua4aii/PandaCoder/issues) · [Contact Support](mailto:support@pandacoder.com)
