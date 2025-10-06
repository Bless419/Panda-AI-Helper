# Panda-AI-Helper
A cute, intelligent, and helpful companion for Termux powered by AI.!

# 🐼 Panda Helper - AI Assistant for Termux

<div align="center">

![Panda Helper](https://img.shields.io/badge/Panda-Helper-ff69b4?style=for-the-badge&logo=android&logoColor=white)
![Version](https://img.shields.io/badge/version-2.0.0-blue?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)
![Python](https://img.shields.io/badge/python-3.8+-yellow?style=for-the-badge&logo=python&logoColor=white)

**Your friendly, intelligent AI companion for Termux**

*Created by [Agent Security](https://github.com/AgentSecurityWayo)*

[Features](#-features) • [Installation](#-installation) • [Usage](#-usage) • [API Support](#-api-providers) • [Screenshots](#-screenshots) • [Contributing](#-contributing)

</div>

---

## 📖 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Installation](#-installation)
- [Quick Start](#-quick-start)
- [API Providers](#-api-providers)
- [Usage Guide](#-usage-guide)
- [Configuration](#-configuration)
- [Troubleshooting](#-troubleshooting)
- [FAQ](#-faq)
- [Contributing](#-contributing)
- [Credits](#-credits)
- [License](#-license)

---

## 🌟 Overview

**Panda Helper** is an intelligent, feature-rich AI assistant designed specifically for Termux on Android. It combines the power of modern AI APIs (Google Gemini, Groq, OpenRouter, DeepSeek) with a cute, friendly interface to help you with coding, system management, learning, and daily tasks.

### Why Panda Helper?

- 🤖 **AI-Powered**: Integrates with multiple free AI providers
- 🐼 **Friendly**: Cute personality with emoji responses
- 🔊 **Voice Support**: Text-to-speech for responses
- 📝 **Task Management**: Built-in todo list and notes
- 🛠️ **System Tools**: Package management, network tools, and more
- 🎮 **Fun**: Games, jokes, and interactive features
- 🔒 **Secure**: API keys stored with 600 permissions
- 🆓 **Free**: No cost, 100% open source

---

## ✨ Features

### 🤖 AI Assistant
- **Smart Conversations**: Natural language chat with AI
- **Code Help**: Generate, debug, and explain code
- **Command Explanations**: Learn Termux/Linux commands
- **Problem Solving**: Get solutions and suggestions
- **Multi-Provider Support**: Gemini, Groq, OpenRouter, DeepSeek

### 📝 Productivity
- **Task Manager**: Create, complete, and organize tasks
- **Notes & Reminders**: Save important information
- **Command Snippets**: Store frequently used commands
- **Chat History**: Review past conversations

### 🛠️ System Tools
- **Package Assistant**: Search, install, update packages
- **Storage Cleaner**: Free up disk space
- **Network Tools**: Check connections, diagnose issues
- **Battery Monitor**: View battery status
- **Process Manager**: View and manage processes
- **DNS Fixer**: Resolve network issues

### 🎯 Learning & Fun
- **Command Tutorials**: Interactive learning
- **Code Examples**: Practical demonstrations
- **Games**: Number guessing, jokes, quotes
- **Fortune Cookies**: Daily motivation

### 🔊 Voice & Customization
- **Text-to-Speech**: Panda speaks responses
- **Voice Settings**: Adjust pitch, speed, language
- **Custom Names**: Personalize Panda and yourself
- **Theme Options**: Cute panda personality
- **Tips System**: Helpful hints and tricks

---

## 📥 Installation

### Prerequisites

- **Android device** with Termux installed
- **Termux app** from [F-Droid](https://f-droid.org/packages/com.termux/) or [GitHub](https://github.com/termux/termux-app/releases)
- **Python 3.8+** (usually pre-installed in Termux)
- **Internet connection** for AI features

### Step 1: Update Termux

```bash
pkg update && pkg upgrade -y
```

### Step 2: Install Dependencies

```bash
# Install required packages
pkg install python git curl -y

# Optional: For voice support
pkg install termux-api -y
```

### Step 3: Download Panda Helper

```bash
# Clone repository
git clone https://github.com/AgentSecurityWayo/panda-helper.git
cd panda-helper

# Or download directly
curl -O https://raw.githubusercontent.com/AgentSecurityWayo/panda-helper/main/panda_helper.py
```

### Step 4: Make Executable

```bash
chmod +x panda_helper.py
```

### Step 5: Create Alias (Optional but Recommended)

```bash
echo "alias panda='python ~/panda-helper/panda_helper.py'" >> ~/.bashrc
source ~/.bashrc
```

### Step 6: Run Panda!

```bash
panda
# or
python panda_helper.py
```

---

## 🚀 Quick Start

### 1. First Launch

When you first run Panda, you'll see:
- Welcome screen with cute panda art
- Main menu with 9+ features
- Tips and helpful information

### 2. Setup AI (Optional but Recommended)

```bash
# Launch Panda
panda

# Go to AI Settings
→ a (AI Settings)

# Select Provider (Gemini recommended)
→ 2 (Select AI Provider)
→ 1 (Google Gemini)

# Set API Key
→ 3 (Set/Change API Key)
→ [Paste your API key]
→ y (Enable AI)

# Test Connection
→ 4 (Test AI Connection)
```

### 3. Start Chatting!

```bash
# From main menu
→ 1 (Chat with Panda)

# Now talk to Panda!
You: hello
🐼 Panda: Hi there! I'm Panda, ready to help! 🐼

You: write a python hello world
🐼 Panda: Here's a simple one:
print("Hello, World! 🐼")
```

---

## 🤖 API Providers

Panda supports multiple AI providers. Choose based on your needs:

### 🌟 Google Gemini (Recommended)

**Best for: Everything!**

- **Cost**: 100% FREE
- **Speed**: Very Fast ⚡⚡⚡⚡
- **Quality**: Excellent ⭐⭐⭐⭐⭐
- **Limits**: 15 req/min, 1,500/day
- **Get Key**: [aistudio.google.com/apikey](https://aistudio.google.com/apikey)
- **Key Format**: `AIzaSy...`

**Why Choose Gemini:**
- By Google - Very reliable
- Extremely smart & capable
- Great at coding & explanations
- Long context (1M tokens)
- No credit card required

### ⚡ Groq

**Best for: Speed**

- **Cost**: 100% FREE
- **Speed**: Fastest ⚡⚡⚡⚡⚡
- **Quality**: Excellent ⭐⭐⭐⭐
- **Limits**: 30 req/min, 14,400/day
- **Get Key**: [console.groq.com](https://console.groq.com/)
- **Key Format**: `gsk_...`

### 🌐 OpenRouter

**Best for: Testing Multiple Models**

- **Cost**: FREE models available
- **Speed**: Fast ⚡⚡⚡
- **Quality**: Good ⭐⭐⭐
- **Limits**: Varies by model
- **Get Key**: [openrouter.ai/keys](https://openrouter.ai/keys)
- **Key Format**: `sk-or-v1-...`

### 🧠 DeepSeek

**Best for: Advanced Coding**

- **Cost**: $0.14-0.28 per 1M tokens
- **Speed**: Fast ⚡⚡⚡⚡
- **Quality**: Excellent ⭐⭐⭐⭐⭐
- **Limits**: Pay-as-you-go
- **Get Key**: [platform.deepseek.com](https://platform.deepseek.com/)
- **Key Format**: `sk-...`

---

## 📖 Usage Guide

### Main Menu Options

```
🐼 PANDA HELPER - Main Menu

1. 💬 Chat with Panda      - AI conversations
2. 📝 Task Manager          - Manage todos
3. 📔 Notes & Reminders     - Save important info
4. 🛠️  System Helper        - System tools
5. 📚 Learn Commands        - Command tutorials
6. 🎮 Fun & Games           - Entertainment
7. 🔧 Package Assistant     - Package management
8. 📊 System Info           - View system stats
9. 🔊 Voice Settings        - Configure TTS
a. 🤖 AI Settings           - Configure AI
s. ⚙️  Settings             - General settings
0. 👋 Goodbye               - Exit
```

### Chat with Panda (AI Required)

```bash
# Smart conversations with AI
panda → 1

Examples:
• "explain git commands"
• "write a python script to backup files"
• "how do I install node.js in termux"
• "debug this error: [paste error]"
• "teach me about REST APIs"
```

### Task Manager

```bash
# Manage your todos
panda → 2

Options:
1. Add Task       - Create new task
2. Complete Task  - Mark as done
3. Delete Task    - Remove task
```

### Notes & Reminders

```bash
# Save important information
panda → 3

Options:
1. New Note    - Create note
2. View Note   - Read saved notes
3. Delete Note - Remove note
```

### System Helper

```bash
# System maintenance tools
panda → 4

Features:
• Clean storage
• Check disk space
• Network info
• Battery status
• Run custom commands
```

### Package Assistant

```bash
# Manage packages easily
panda → 7

Options:
• Search packages
• Install packages
• Update all packages
• List installed
```

### Voice Settings

```bash
# Configure text-to-speech
panda → 9

Adjust:
• Voice ON/OFF
• Pitch (0.5-2.0)
• Speed (0.5-2.0)
• Language
```

---

## ⚙️ Configuration

### Config Files Location

```bash
~/.panda_helper/
├── config.json          # Main settings
├── chat_history.json    # Conversation history
├── tasks.json           # Your tasks
├── notes.json           # Your notes
└── .api_key             # Secure API key (600 permissions)
```

### config.json Structure

```json
{
  "panda_name": "Panda",
  "user_name": "Friend",
  "auto_greet": true,
  "tips_enabled": true,
  "voice_enabled": true,
  "voice_pitch": 1.0,
  "voice_speed": 1.0,
  "ai_enabled": false,
  "ai_provider": "gemini",
  "ai_model": "auto"
}
```

### Customization

```bash
# Change Panda's name
panda → s → 1

# Change your name
panda → s → 2

# Toggle tips
panda → s → 3

# Toggle voice
panda → s → 4
```

---

## 🔧 Troubleshooting

### Issue: "No address associated with hostname"

**Solution: Fix DNS**

```bash
panda → a → 8 → 1 (Fix DNS with Google)

# Or manually:
echo "nameserver 8.8.8.8" > $PREFIX/etc/resolv.conf
```

### Issue: API Error 403/401

**Solution: Check API Key**

```bash
# Verify key is correct
panda → a → 5 (View API Key)

# Try recreating key
Visit your provider's website
Create new key → Set in Panda
```

### Issue: Voice not working

**Solution: Install Termux:API**

```bash
# 1. Install Termux:API app from F-Droid or GitHub
# 2. In Termux:
pkg install termux-api

# 3. Grant permissions to Termux:API app
# 4. Test in Panda:
panda → 9 → 2 (Test Voice)
```

### Issue: Slow responses

**Solutions:**

1. **Switch to faster provider** (Groq)
2. **Check internet speed**
3. **Reduce response length**
4. **Try different model**

### Issue: Command not found

**Solution:**

```bash
# Make sure alias is set
echo "alias panda='python ~/panda-helper/panda_helper.py'" >> ~/.bashrc
source ~/.bashrc

# Or run directly
python ~/panda-helper/panda_helper.py
```

---

## ❓ FAQ

### Q: Is Panda Helper free?

**A:** Yes! 100% free and open source. AI providers like Gemini and Groq also offer generous free tiers.

### Q: Which AI provider should I use?

**A:** 
- **Gemini** - Best overall (recommended)
- **Groq** - Fastest responses
- **OpenRouter** - Multiple models
- **DeepSeek** - Best for coding (paid)

### Q: Does Panda work offline?

**A:** Basic features (tasks, notes, system tools) work offline. AI chat requires internet.

### Q: Can I use multiple API keys?

**A:** Yes! Switch providers anytime in AI Settings and set different keys.

### Q: Is my API key secure?

**A:** Yes! Keys are stored with 600 permissions (only you can read) and never logged or displayed.

### Q: Can Panda run Python code?

**A:** Panda can generate Python code for you, but doesn't execute it directly for security.

### Q: How do I update Panda?

**A:**
```bash
cd ~/panda-helper
git pull origin main
```

### Q: Can I contribute?

**A:** Absolutely! See [Contributing](#-contributing) section.

---

## 🤝 Contributing

We welcome contributions! Here's how:

### Ways to Contribute

1. **Report Bugs** - Open an issue
2. **Suggest Features** - Share your ideas
3. **Submit PRs** - Fix bugs or add features
4. **Improve Docs** - Help others understand
5. **Share Feedback** - Tell us what you think

### Development Setup

```bash
# Fork the repository
git clone https://github.com/YourUsername/panda-helper.git
cd panda-helper

# Create a branch
git checkout -b feature/amazing-feature

# Make changes and test
python panda_helper.py

# Commit and push
git add .
git commit -m "Add amazing feature"
git push origin feature/amazing-feature

# Open Pull Request
```

### Code Style

- Follow PEP 8 guidelines
- Add comments for complex logic
- Use descriptive variable names
- Test before submitting

---

## 🏆 Credits

### Created By

**Agent Security**
- GitHub: [@AgentSecurityWayo](https://github.com/AgentSecurityWayo)
- Role: Creator & Lead Developer

### Special Thanks

- **Google Gemini** - For amazing free AI API
- **Groq** - For lightning-fast inference
- **OpenRouter** - For model aggregation
- **DeepSeek** - For powerful coding AI
- **Termux Community** - For the amazing terminal
- **All Contributors** - For improvements and feedback

### Powered By

- Python 3.8+
- Google Gemini API
- Groq API
- OpenRouter API
- DeepSeek API
- Termux:API

---

## 📄 License

MIT License

Copyright (c) 2025 Agent Security (Wayo)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

---

## 🌟 Star History

If you like Panda Helper, please star the repository! ⭐

[![Star History Chart](https://api.star-history.com/svg?repos=AgentSecurityWayo/panda-helper&type=Date)](https://star-history.com/#AgentSecurityWayo/panda-helper&Date)

---

## 📞 Support

### Get Help

- **Issues**: [GitHub Issues](https://github.com/AgentSecurityWayo/panda-helper/issues)
- **Discussions**: [GitHub Discussions](https://github.com/AgentSecurityWayo/panda-helper/discussions)
- **Email**: agentsec41@gmail.com

### Stay Updated

- ⭐ Star the repository
- 👁️ Watch for updates
- 🔔 Enable notifications

---

## 🎉 Acknowledgments

Special thanks to:
- Claude AI for assistance in development
- The open-source community
- All users and testers
- Everyone who contributed

---

<div align="center">

**Made with ❤️ by Agent Security**
**Developed by Wayo**

🐼 **Panda Helper** - Your Friendly AI Companion

[⬆ Back to Top](#-panda-helper---ai-assistant-for-termux)

</div>

---

## 📸 Screenshots

### Main Menu
```
╔════════════════════════════════════════════════════════════╗
║     🐼  PANDA HELPER - Your Friendly AI Assistant  🐼      ║
╚════════════════════════════════════════════════════════════╝

              ●︿●
            ⊂(◉‿◉)つ
             Panda Helper

What can I help you with today?
────────────────────────────────────────────────────────
  1. 💬 Chat with Panda
  2. 📝 Task Manager
  3. 📔 Notes & Reminders
  ...
```

### AI Chat
```
You: explain git commands

🐼 Panda ^_^: Git is a version control system! Here are key commands:
• git init - Create new repo
• git add - Stage changes
• git commit - Save changes
• git push - Upload to remote
Want to learn more? 🚀
```

### Task Manager
```
Your Tasks:
────────────────────────────────────────────────────────
  ○ 1. Study Python
  ○ 2. Build a project
  ✓ 3. Read documentation

Options:
  1. Add Task
  2. Complete Task
  3. Delete Task
```

---

**Version**: 2.0.0  
**Last Updated**: 2025
**Status**: Active Development 🚀