# CLAUDE.md - Project Documentation

## Repository Synopsis

This repository provides a **Gemini API Quickstart** - a Python Flask-based web application that demonstrates how to integrate Google's Gemini AI API (specifically the Gemini 2.0 Flash model) into a chat application. It serves as a learning resource and starter template for developers looking to build applications with Gemini's multi-modal AI capabilities.

---

## Project Purpose

The primary purpose of this repository is to:

1. **Educational**: Teach developers how to integrate Google's Gemini API into their applications
2. **Quick Start**: Provide a working example that can be run in minutes
3. **Multi-modal Demo**: Showcase Gemini's ability to process both text and images
4. **Streaming Implementation**: Demonstrate real-time streaming responses using Server-Sent Events (SSE)
5. **Foundation**: Serve as a base for developers to build more complex Gemini-powered applications

---

## Architecture Overview

### Backend (Flask)
- **Framework**: Flask 3.0.3
- **AI Integration**: Google Gen AI SDK v1.10.0 (`google-genai`)
- **Model**: `gemini-2.0-flash`
- **Streaming**: Server-Sent Events (SSE) for real-time response streaming
- **File Handling**: PIL/Pillow for image processing

### Frontend
- **HTML/CSS**: Simple, clean chat interface
- **JavaScript**: Event-driven architecture with two main scripts:
  - `chat.js`: Handles chat message submission and streaming display
  - `event-listener.js`: Manages file uploads
- **UI Components**:
  - Chat message container
  - File upload section
  - Streaming response display

### File Structure
```
gemini-api-quickstart/
├── app.py                    # Flask application and API endpoints
├── requirements.txt          # Python dependencies
├── .env.example             # Environment variable template
├── static/
│   ├── chat.js              # Chat functionality
│   ├── event-listener.js    # File upload handling
│   ├── main.css             # Styling
│   └── icon.png             # Google Gemini logo
├── templates/
│   └── index.html           # Main chat interface
├── README.md                # Project documentation
└── LICENSE                  # Apache 2.0 License
```

---

## What's Been Done

### Core Functionality (✅ Working)

1. **API Integration**
   - Migrated from legacy Gemini API to new Google Gen AI SDK (commit: cadbe15)
   - Implemented chat session management with `client.chats.create()`
   - Chat history tracking with `chat_session.get_history()`

2. **Text Chat**
   - POST `/chat` endpoint to receive user messages
   - GET `/stream` endpoint for SSE-based response streaming
   - Real-time message display with proper formatting

3. **Multi-modal Support**
   - File upload endpoint `/upload` for images (PNG, JPG, JPEG)
   - Combined text + image message sending
   - PIL-based image processing in memory (no disk storage)

4. **Frontend Features**
   - Clean, modern chat UI with Google Gemini branding
   - Auto-scrolling chat container
   - File upload with success/error banners
   - Textarea-based message input

5. **Security Updates**
   - Jinja2: 3.1.4 → 3.1.5 (security patch)
   - Werkzeug: 3.0.3 → 3.0.6 (security patch)
   - certifi: Updated to 2024.7.4
   - urllib3: 2.2.1 → 2.2.2
   - requests: 2.31.0 → 2.32.2

6. **Developer Experience**
   - `.env.example` file for easy setup
   - Environment variable loading via python-dotenv
   - Clear README with setup instructions
   - Virtual environment support

### Community Contributions
- Multiple security dependency updates via Dependabot
- Typo fixes from community contributors
- README improvements

---

## Known Issues & What's Not Working

### Critical Issues

1. **Missing Endpoint** 🔴
   - `event-listener.js:26` attempts to fetch from `/get_files` endpoint
   - This endpoint doesn't exist in `app.py`
   - File upload succeeds, but the frontend can't refresh the file list
   - **Impact**: Files upload but aren't displayed in the UI

2. **Concurrency/State Issues** 🟡
   - Global variables `next_message` and `next_image` in `app.py:27-28`
   - Shared across all users/requests (no session isolation)
   - **Impact**: In multi-user scenarios, messages could be mixed between users
   - **Example**: User A uploads image, User B sends message, User B's message uses User A's image

3. **Message State Management** 🟡
   - `next_message` is set in `/chat` but only cleared in the image branch of `/stream`
   - Text-only messages don't clear `next_message` (line 102)
   - **Impact**: Potential message duplication or state corruption

4. **Template Rendering Issue** 🟡
   - `templates/index.html:40` uses `{{ message.content }}`
   - But Gemini API messages use `.parts[0].text` structure
   - **Impact**: Chat history may not render correctly on page reload

### Minor Issues

5. **No Session Management**
   - Single global `chat_session` shared by all users
   - No user isolation or conversation persistence
   - All users see the same conversation history

6. **Limited Error Handling**
   - No validation that `GOOGLE_API_KEY` is set
   - Missing try/catch blocks for API failures
   - No rate limiting or quota handling

7. **Security Concerns**
   - No CSRF protection
   - No file size limits on uploads
   - No input sanitization/validation
   - Shared state could leak data between users

8. **No Testing**
   - No unit tests
   - No integration tests
   - No test coverage

---

## What's Working Well

1. **Streaming Implementation** ✨
   - SSE-based streaming provides excellent UX
   - Real-time token-by-token display
   - Proper error handling on stream close

2. **File Upload Flow** ✨
   - Secure filename handling with `werkzeug.utils.secure_filename`
   - In-memory image processing (no disk storage needed)
   - File type validation

3. **Modern SDK Integration** ✨
   - Uses latest Google Gen AI SDK
   - Clean, pythonic API
   - Good example code in README

4. **Developer Experience** ✨
   - Quick setup (< 5 minutes)
   - Clear documentation
   - Example `.env` file
   - Helpful error messages

---

## What's Next To Do

### High Priority (P0)

1. **Fix Missing `/get_files` Endpoint**
   - Add endpoint or remove the fetch call from `event-listener.js`
   - Implement file list display if keeping the feature

2. **Implement Proper Session Management**
   - Replace global variables with session-based storage
   - Use Flask sessions or database-backed sessions
   - Create per-user chat instances
   - Example:
     ```python
     from flask import session
     # Store chat_session in session['chat'] or a session cache
     ```

3. **Fix Message State Clearing**
   - Ensure `next_message` is cleared in all code paths
   - Consider using a request-scoped context instead of globals

4. **Fix Template Rendering**
   - Update `index.html` to properly access message parts:
     ```html
     {{ message.parts[0].text if message.parts else message.content }}
     ```

### Medium Priority (P1)

5. **Add Error Handling**
   - Validate `GOOGLE_API_KEY` on startup
   - Add try/except blocks around API calls
   - Return user-friendly error messages
   - Handle quota exceeded errors

6. **Security Improvements**
   - Add CSRF protection
   - Implement file size limits (e.g., 10MB max)
   - Add rate limiting
   - Sanitize user inputs
   - Add content security policy headers

7. **Add Testing**
   - Unit tests for upload validation
   - Integration tests for endpoints
   - Mock Gemini API responses
   - Test streaming behavior

8. **Conversation Persistence**
   - Add database (SQLite for demo, PostgreSQL for production)
   - Store conversation history
   - Allow users to resume conversations
   - Add conversation management (new, delete, list)

### Low Priority (P2)

9. **Enhanced Features**
   - Support more file types (PDF, video, audio)
   - Add markdown rendering for responses
   - Implement code syntax highlighting
   - Add conversation export (JSON, PDF)
   - Dark mode toggle

10. **Documentation**
    - Add API documentation
    - Create architecture diagrams
    - Add troubleshooting guide
    - Create deployment guides (Docker, Cloud Run, etc.)

11. **Performance**
    - Add response caching
    - Implement connection pooling
    - Optimize frontend bundle size
    - Add lazy loading for chat history

12. **Developer Tools**
    - Add pre-commit hooks
    - Set up CI/CD pipeline
    - Add linting (flake8, black)
    - Add type hints (mypy)

---

## Technical Debt

1. **Global State**: Refactor to use proper session/request scoping
2. **Frontend Architecture**: Consider using a framework (React, Vue) for complex features
3. **Configuration**: Move hardcoded values to config file
4. **Logging**: Add structured logging for debugging
5. **Monitoring**: Add telemetry for production deployments

---

## Recent Migration Notes

The most significant recent change (commit: cadbe15) was the migration from the legacy Gemini API to the new **Google Gen AI SDK**. Key changes:

**Before** (Legacy API):
```python
import google.generativeai as genai
model = genai.GenerativeModel('gemini-pro')
response = model.generate_content('Hello')
```

**After** (New SDK):
```python
from google import genai
client = genai.Client(api_key="...")
chat = client.chats.create(model="gemini-2.0-flash")
response = chat.send_message("Hello")
```

This migration enables:
- Access to newer models (gemini-2.0-flash)
- Better chat session management
- Improved streaming capabilities
- More consistent API patterns

---

## Deployment Considerations

### Local Development
- Uses Flask development server (not production-ready)
- Single-threaded, can't handle concurrent requests properly
- Perfect for learning and prototyping

### Production Deployment
To make this production-ready:

1. **WSGI Server**: Replace Flask dev server with Gunicorn/uWSGI
   ```bash
   gunicorn -w 4 -b 0.0.0.0:8000 app:app
   ```

2. **Fix Concurrency**: Implement proper session management

3. **Environment**: Use production-grade secrets management

4. **Monitoring**: Add logging, metrics, error tracking

5. **Scaling**: Consider:
   - Redis for session storage
   - Load balancer for multiple instances
   - Database for conversation persistence

---

## API Endpoints

| Endpoint | Method | Purpose | Status |
|----------|--------|---------|--------|
| `/` | GET | Render chat interface | ✅ Working |
| `/chat` | POST | Accept user message | ✅ Working |
| `/stream` | GET | Stream Gemini response via SSE | ✅ Working |
| `/upload` | POST | Upload image file | ✅ Working |
| `/get_files` | GET | List uploaded files | ❌ Missing |

---

## Dependencies Overview

**Core Framework**:
- Flask 3.0.3 - Web framework
- Werkzeug 3.0.6 - WSGI utilities (security patched)

**AI/ML**:
- google-genai 1.10.0 - Google Gemini API client
- google-ai-generativelanguage 0.6.2 - Protocol buffers for Gemini

**Image Processing**:
- Pillow 10.3.0 - Image manipulation

**Utilities**:
- python-dotenv 1.0.1 - Environment variable loading
- Jinja2 3.1.5 - Template engine (security patched)

**Notable Security Updates**:
- All dependencies have been updated to patch known vulnerabilities
- Dependabot is active and monitoring for new security issues

---

## Environment Variables

Required:
- `GOOGLE_API_KEY` - Your Gemini API key from https://aistudio.google.com/app/apikey

---

## Contributing

This is a Google Gemini maintained repository. Community contributions have included:
- Security updates via Dependabot
- Documentation improvements
- Bug fixes

---

## License

Apache License 2.0 - Open source and free to use/modify

---

## Quick Start Reminder

```bash
# 1. Clone and setup
git clone <repo-url>
cd gemini-api-quickstart
python -m venv venv
source venv/bin/activate  # or `.\venv\Scripts\activate` on Windows

# 2. Install dependencies
pip install -r requirements.txt

# 3. Configure API key
cp .env.example .env
# Edit .env and add your GOOGLE_API_KEY

# 4. Run
flask run

# 5. Open browser
# Navigate to http://localhost:5000
```

---

## Resources

- **Gemini API Docs**: https://ai.google.dev/gemini-api/docs
- **Get API Key**: https://aistudio.google.com/app/apikey
- **Python SDK Docs**: https://ai.google.dev/gemini-api/docs/libraries#python
- **Google Gen AI SDK**: https://pypi.org/project/google-genai/

---

## Summary

This repository is a **solid starting point** for learning Gemini API integration, with working text/image chat and streaming capabilities. However, it needs **session management fixes** and the **missing `/get_files` endpoint** before being production-ready. The recent SDK migration positions it well for future Gemini features, but architectural improvements around state management are the top priority for next development work.

**Status**: 🟡 Functional for single-user demos, needs work for production

**Recommended Next Step**: Fix session management and global state issues (see High Priority tasks above)
