# SMU IT Helpdesk Chatbot

A progressive chatbot development project that demonstrates fundamental data programming concepts through building a conversational AI system for IT support.

## Overview

This project showcases the development of a multi-stage chatbot for handling SMU IT Helpdesk queries. It demonstrates practical applications of Python programming concepts ranging from basic data structures to advanced NLP techniques.

## Interaction screenshot
<img width="1436" height="662" alt="image" src="https://github.com/user-attachments/assets/ca7a6f84-9e94-410a-b851-b2d35ef71918" />

## Demo video
https://drive.google.com/file/d/1rig3aPQW5ys2eNNV62kVbFFBDNFVod7V/view?usp=sharing

**Key Features:**
- Context-aware responses with user personalization
- Emotion detection and empathetic responses
- Pattern matching using regular expressions
- Data-driven architecture using JSON configuration
- Natural language processing with NLTK

## Project Structure

```
├── README.md                                          # This file
├── [Midterm Assignment] Chatbot-Labs_2025_(Part 1 - Part 4).ipynb  # Implementation notebook
├── intents.json                                       # Intent patterns and responses
└── moods.json                                         # Emotional state detection
```

## Architecture

### Data Files

**intents.json** - Defines chatbot intents with:
- Intent tags (greeting, help, login_issue, password_reset, etc.)
- Regex patterns for user input matching
- Response templates with placeholders

Supported intents:
- Login troubleshooting
- Password resets
- Wi-Fi connectivity issues
- Helpdesk hours and contact info
- General assistance

**moods.json** - Detects and responds to user emotions:
- **Angry**: Recognizes frustration and offers patience
- **Scared**: Detects security concerns and provides reassurance
- **Confused**: Identifies uncertainty and offers clear guidance
- **Neutral**: Default responses

### Implementation

The chatbot is implemented in 4 progressive stages:

1. **Part 1**: Basic chatbot using Python lists and conditional logic
2. **Part 2**: Enhanced matching with dictionaries and regex patterns
3. **Part 3**: Data-driven approach loading JSON configuration files
4. **Part 4**: Advanced NLP with NLTK for text preprocessing and tokenization

## Sample Interaction

```
User: Hello

Bot: Hello! I am the SMU IT Helpdesk bot. How can I help you today?

User: I can't login to my account

Bot: It sounds like a login issue. Try clicking on 'clear cache' and follow instructions.

User: Thanks!

Bot: You are welcome.
```

## Technologies & Concepts

- **Python 3.x** - Core language
- **Regular Expressions** - Pattern matching for flexible input recognition
- **JSON** - Data serialization and configuration
- **Jupyter Notebook** - Interactive development environment
- **NLTK** - Natural language toolkit for text processing

## Key Programming Concepts Demonstrated

- Data structures (lists, dictionaries)
- Control flow (conditionals, loops)
- String manipulation and concatenation
- File I/O operations
- Regular expression patterns
- Natural language processing fundamentals

## Usage

```bash
# Open the notebook
jupyter notebook "[Midterm Assignment] Chatbot-Labs_2025_(Part 1 - Part 4).ipynb"
```

For Part 4 NLP features, ensure NLTK is installed:
```bash
pip install nltk
```

## What This Project Demonstrates

✅ **Problem-solving**: Building a conversational system from scratch  
✅ **Data handling**: Working with JSON files and structured data  
✅ **Pattern recognition**: Using regex for flexible input matching  
✅ **Error handling**: Graceful responses to unexpected inputs  
✅ **Progressive development**: Iterative improvement across 4 stages  
✅ **Real-world application**: IT support automation  

## Learning Outcomes

- Applied Python fundamentals to a practical project
- Implemented pattern matching for natural language understanding
- Designed data-driven systems using JSON configuration
- Integrated NLP libraries for text processing
- Built interactive conversational interfaces

---

**Course**: CM2015 - Programming With Data  
**Assignment**: Mid-term Coursework 2025

## Author
Le Duy Anh (Danny Lee)
Email: dal17@student.london.ac.uk
GitHub: https://github.com/DannyLeeCS
