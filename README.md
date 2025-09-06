# Code Kata Practice Tool

A meditative coding practice tool for master programmers to maintain fluency through repetitive transcription of exemplary implementations.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue)](https://username.github.io/code-katas/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-brightgreen.svg)](CONTRIBUTING.md)

## Philosophy

Like martial arts kata, this tool emphasizes the meditative practice of writing quality code through repetition. It's designed for experienced developers who want to maintain their coding fluency across multiple languages without cognitive overload.

**Core Principles:**
- 🧘 **Meditative Practice**: Focus on the physical act of writing code
- 📝 **Master Implementations**: Learn from authoritative, high-quality reference code
- 🔄 **Repetitive Refinement**: Build muscle memory through deliberate practice
- 🚀 **Multi-Language**: Practice the same patterns across JavaScript, Python, and C
- 📱 **Portable**: Single HTML file that works anywhere, anytime

## Features

### 🎯 **Practice Modes**
- **Reference Transcription**: Copy master implementations to build muscle memory
- **Timed Sessions**: Pomodoro-style practice sessions (25 minutes default)
- **Language Switching**: Toggle between JavaScript, Python, and C implementations
- **Progress Tracking**: Real-time WPM, completion percentage, and accuracy metrics

### 🧘‍♂️ **Meditative Experience**
- **Distraction-Free Interface**: Clean, minimal design focused on the code
- **Meditation Notes**: Capture insights and observations during practice (`Ctrl+M`)
- **Vim-Like Editing**: Tab indentation, familiar keyboard shortcuts
- **Flow State Support**: Hidden progress tracking to maintain focus

### 📚 **Comprehensive Kata Library**
**Level 1 - Fundamentals (5-10 minutes)**
- Hello World
- Variable Assignment  
- Basic Loop Patterns

**Level 2 - Control Structures (10-20 minutes)**
- Conditional Logic
- Linked List Operations

**Level 3 - Algorithms (15-22 minutes)**
- Bubble Sort
- Quicksort Implementation

**Level 4 - Design Patterns (22-28 minutes)**
- Observer Pattern Implementation

**Level 5 - Advanced** (Coming Soon)
- Merge Sort, Factory Pattern, and more complex implementations

## Quick Start

### Option 1: GitHub Pages (Recommended)
Visit the live demo: [https://username.github.io/code-katas/](https://username.github.io/code-katas/)

### Option 2: Local Download
1. Download `kata-tool.html`
2. Open in any modern web browser
3. Start practicing immediately - no installation required!

### Option 3: Local Development
```bash
git clone https://github.com/username/code-katas.git
cd code-katas
python -m http.server 8000  # or any static file server
# Open http://localhost:8000/kata-tool.html
```

## Usage

1. **Select a Kata**: Choose from the dropdown menu (organized by complexity level)
2. **Choose Language**: Toggle between JavaScript, Python, or C
3. **Load Kata**: Click "Load Kata" to see the reference implementation
4. **Start Session**: Begin a timed practice session
5. **Type Away**: Transcribe the reference code in the practice area
6. **Stay Mindful**: Use `Ctrl+M` to capture thoughts and insights

### Keyboard Shortcuts
- `Tab` / `Shift+Tab` - Indent/unindent code
- `Ctrl+M` - Toggle meditation notes
- `Ctrl+R` - Reset practice area
- `Esc` - Pause/resume timer

## Architecture

### Local-First Design
- **Zero Dependencies**: Everything embedded in a single HTML file
- **Offline Capable**: Works without internet connection
- **Privacy Focused**: All data stays on your device
- **Cross-Platform**: Runs in any modern web browser

### Technology Stack
- **Pure HTML/CSS/JavaScript** - No frameworks or build steps
- **Embedded Data** - Kata library stored as JavaScript objects
- **Web Standards** - Uses standard APIs for maximum compatibility
- **Responsive Design** - Works on desktop, tablet, and mobile

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on:
- Adding new katas
- Improving existing implementations
- Enhancing the user experience
- Reporting bugs and requesting features

### Adding New Katas
New katas should follow our quality standards:
- **Authoritative Sources**: Implementations from language specs, academic papers, or recognized experts
- **Clean Code**: Well-formatted, idiomatic code for each language
- **Progressive Complexity**: Appropriate difficulty level and estimated time
- **Educational Value**: Focus on fundamental patterns and techniques

## Design Philosophy

See [DESIGN.md](DESIGN.md) for the complete design document, including:
- Detailed philosophy and user research
- Technical architecture decisions  
- Future roadmap and extensibility plans
- Kata content guidelines and curation process

## Browser Support

- **Chrome/Chromium** 88+
- **Firefox** 85+
- **Safari** 14+
- **Edge** 88+

## License

MIT License - see [LICENSE](LICENSE) for details.

## Acknowledgments

- Inspired by the martial arts kata tradition
- Reference implementations sourced from language documentation and academic literature
- Built with the principles of calm technology and mindful computing

---

**Practice daily. Code mindfully. Master your craft.**