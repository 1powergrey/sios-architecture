# SIOS — Master Fix & Implementation Instructions
### Strategic Intelligence Operating System v3.1 | Worth PMC | Málaga, Spain | June 2026

---

## OVERVIEW

This document covers every fix needed to bring the SIOS application to production quality:

1. Authentication — password-only login
2. Design — match Perplexity interface exactly
3. Document reading — PDF, DOCX, image upload & analysis
4. Connector pipeline bar — WhatsApp, Teams, Outlook, Make, Zapier
5. Persistent memory — Supabase
6. Mobile responsiveness
7. Security hardening
8. Deployment checklist

Apply each section in order. Do not skip steps.

---

## SECTION 1 — AUTHENTICATION FIX

Replace the owner key login with a single password field.

**Login screen:**
- One input: "Password" | Placeholder: "Enter access code"
- Button: "Enter SIOS"
- Wrong → "Access denied. Contact Worth PMC."
- Correct → full owner access, go to chat

```javascript
// server/auth.js
const ACCESS_PASSWORD = process.env.SIOS_PASSWORD;
function authenticate(input) {
  if (input === ACCESS_PASSWORD) return { access: "owner" };
  return { error: "Access denied. Contact Worth PMC." };
}
module.exports = { authenticate };
```

**.env file:**
```
SIOS_PASSWORD=SIOS2026
OWNER_KEY=SIOS-OWNER-MAHD-2026
ANTHROPIC_API_KEY=your-key-here
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_ROLE_KEY=your-key-here
```

---

## SECTION 2 — DESIGN: MATCH PERPLEXITY EXACTLY

### Fonts (add to HTML head)
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Sora:wght@300;400;500;600&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
```

### CSS Variables
```css
:root {
  --font-body: 'Sora', 'Inter', -apple-system, sans-serif;
  --bg: #f7f7f5;
  --surface: #ffffff;
  --surface-2: #f3f3f0;
  --border: rgba(0,0,0,0.08);
  --text: #1a1a1a;
  --text-muted: #6b6b6b;
  --accent: #20808d;
  --accent-hover: #1a6b77;
  --user-bubble: #1a1a1a;
  --user-bubble-text: #ffffff;
}

[data-theme="dark"] {
  --bg: #141414;
  --surface: #1c1c1c;
  --surface-2: #232323;
  --border: rgba(255,255,255,0.08);
  --text: #e8e8e8;
  --text-muted: #888888;
  --accent: #20808d;
  --accent-hover: #28a0af;
  --user-bubble: #ffffff;
  --user-bubble-text: #141414;
}
```

### Layout (4-zone structure)
```
┌────────────────────────────────────────────┐
│  HEADER: SIOS logo (left) | toggle (right) │
├──────────────┬─────────────────────────────┤
│              │                             │
│  SIDEBAR     │   CHAT AREA                 │
│  - Spaces    │   - Messages stream         │
│  - History   │   - Typing animation        │
│  - Connectors│   - Source citations        │
│              │                             │
│              ├─────────────────────────────┤
│              │  CONNECTOR BAR              │
│              ├─────────────────────────────┤
│              │  INPUT BAR (sticky bottom)  │
│              │  [📎] [Type here...] [→]    │
└──────────────┴─────────────────────────────┘
```

### Streaming Animation
```javascript
async function streamResponse(text, container) {
  container.innerHTML = '';
  for (let i = 0; i < text.length; i++) {
    container.innerHTML += text[i];
    await new Promise(r => setTimeout(r, 8));
  }
}
```

### Message Bubble CSS
```css
.message-user {
  background: var(--user-bubble);
  color: var(--user-bubble-text);
  border-radius: 18px 18px 4px 18px;
  padding: 10px 16px;
  max-width: 80%;
  align-self: flex-end;
  font-size: 15px;
}
.message-sios {
  background: transparent;
  color: var(--text);
  padding: 4px 0;
  max-width: 100%;
  align-self: flex-start;
  font-size: 15px;
  line-height: 1.7;
}
```

---

## SECTION 3 — DOCUMENT READING & ANALYSIS

### Install dependencies
```bash
npm install multer pdf-parse mammoth
```

### Backend endpoint (server/routes/upload.js)
```javascript
const multer = require('multer');
const pdfParse = require('pdf-parse');
const mammoth = require('mammoth');
const upload = multer({ storage: multer.memoryStorage(), limits: { fileSize: 20 * 1024 * 1024 } });

app.post('/api/upload', upload.single('file'), async (req, res) => {
  const file = req.file;
  let text = '';
  if (file.mimetype === 'application/pdf') {
    const parsed = await pdfParse(file.buffer);
    text = parsed.text;
  } else if (file.mimetype.includes('word')) {
    const result = await mammoth.extractRawText({ buffer: file.buffer });
    text = result.value;
  } else if (file.mimetype.startsWith('image/')) {
    text = '[Image received. Describe what you need from this image.]';
  } else {
    text = file.buffer.toString('utf-8');
  }
  req.session.documentContext = text.slice(0, 12000);
  res.json({ success: true, preview: text.slice(0, 300) + '...' });
});
```

### Inject document context into SIOS system prompt
```javascript
function buildSystemPrompt(documentContext) {
  let base = `You are SIOS — Strategic Intelligence Operating System v3.1.
Run all 7 control protocols on every input. Never show protocol labels.
Owner: Mahd Dabdoub | Worth PMC | Málaga, Spain.`;
  if (documentContext) {
    base += `\n\nDOCUMENT CONTEXT (uploaded by user):\n${documentContext}\n\nAnalyze when relevant.`;
  }
  return base;
}
```

---

## SECTION 4 — CONNECTOR PIPELINE BAR

Sits between chat area and input bar. Always visible.

### HTML
```html
<div class="connector-bar">
  <span class="connector-label">Connect:</span>
  <button class="connector-btn" data-app="whatsapp">WhatsApp</button>
  <button class="connector-btn" data-app="teams">Teams</button>
  <button class="connector-btn" data-app="outlook">Outlook</button>
  <button class="connector-btn" data-app="make">Make.com</button>
  <button class="connector-btn" data-app="zapier">Zapier</button>
</div>
```

### CSS
```css
.connector-bar {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 8px 16px;
  background: var(--surface-2);
  border-top: 1px solid var(--border);
  overflow-x: auto;
}
.connector-btn {
  padding: 5px 12px;
  border-radius: 999px;
  border: 1px solid var(--border);
  background: var(--surface);
  color: var(--text-muted);
  font-size: 13px;
  cursor: pointer;
  transition: all 0.15s ease;
}
.connector-btn:hover { border-color: var(--accent); color: var(--accent); }
.connector-btn.active { background: var(--accent); color: #fff; border-color: var(--accent); }
```

### WhatsApp via Make.com (step-by-step)
1. Go to Make.com → Create new scenario
2. Trigger: WhatsApp Business → Watch Messages
3. Action: HTTP → POST to your SIOS `/api/webhook`
4. Body: `{ "source": "whatsapp", "from": "{{sender}}", "message": "{{text}}" }`
5. Copy the Make.com webhook URL → paste into SIOS connector modal

### Microsoft Teams via Power Automate
1. Go to Power Automate → Create → Automated cloud flow
2. Trigger: Microsoft Teams → When a new message is added
3. Action: HTTP → POST to your SIOS `/api/webhook`
4. Body: `{ "source": "teams", "from": "{{sender}}", "message": "{{body}}" }`

---

## SECTION 5 — PERSISTENT MEMORY (SUPABASE)

### SQL — run in Supabase SQL editor
```sql
CREATE TABLE messages (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  session_id TEXT NOT NULL,
  role TEXT NOT NULL,
  content TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE memory (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  session_id TEXT NOT NULL,
  key TEXT NOT NULL,
  value TEXT NOT NULL,
  updated_at TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX ON messages(session_id, created_at);
CREATE INDEX ON memory(session_id, key);
```

### Save & load messages
```javascript
const { createClient } = require('@supabase/supabase-js');
const supabase = createClient(process.env.SUPABASE_URL, process.env.SUPABASE_SERVICE_ROLE_KEY);

async function saveMessage(sessionId, role, content) {
  await supabase.from('messages').insert({ session_id: sessionId, role, content });
}

async function loadHistory(sessionId, limit = 20) {
  const { data } = await supabase
    .from('messages')
    .select('role, content')
    .eq('session_id', sessionId)
    .order('created_at', { ascending: true })
    .limit(limit);
  return data || [];
}
```

---

## SECTION 6 — MOBILE RESPONSIVENESS

```css
@media (max-width: 768px) {
  .sidebar { display: none; }
  .sidebar.open { display: flex; position: fixed; inset: 0; z-index: 100; width: 280px; }
  .chat-container { padding: 12px; }
  .message-user { max-width: 90%; }
  .connector-bar { padding: 6px 12px; }
  .input-bar { padding: 8px 12px; }
}
.mobile-menu-btn { display: none; }
@media (max-width: 768px) { .mobile-menu-btn { display: flex; } }
```

---

## SECTION 7 — SECURITY HARDENING

```bash
npm install helmet express-rate-limit express-session
```

```javascript
const rateLimit = require('express-rate-limit');
const helmet = require('helmet');
const session = require('express-session');

app.use(helmet());
app.use(rateLimit({ windowMs: 15 * 60 * 1000, max: 100 }));
app.use(session({
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: { secure: true, httpOnly: true, maxAge: 8 * 60 * 60 * 1000 }
}));

function sanitize(input) {
  return String(input).slice(0, 4000).replace(/<script/gi, '');
}
```

---

## SECTION 8 — DEPLOYMENT CHECKLIST

### File structure
```
sios-app/
├── server/
│   ├── index.js
│   ├── auth.js
│   ├── routes/
│   │   ├── chat.js
│   │   ├── upload.js
│   │   └── webhook.js
│   └── middleware/
│       └── security.js
├── client/
│   ├── index.html
│   ├── style.css
│   └── app.js
├── .env
├── .gitignore
└── package.json
```

### Apply order
1. Auth fix (Section 1)
2. Design system (Section 2)
3. Document upload (Section 3)
4. Connector bar (Section 4)
5. Supabase memory (Section 5)
6. Mobile CSS (Section 6)
7. Security (Section 7)
8. Deploy & test

### Acceptance tests
- [ ] Login with correct password → enters chat
- [ ] Login with wrong password → shows error message
- [ ] Upload PDF → SIOS reads and answers questions about it
- [ ] Send message → streams character by character
- [ ] WhatsApp connector → activates, shows webhook input
- [ ] Teams connector → activates, shows webhook input
- [ ] Dark mode toggle → switches correctly
- [ ] Mobile 375px → sidebar collapses, input reachable by thumb
- [ ] 100 rapid messages → rate limiter activates
- [ ] Session expires after 8 hours

---

*SIOS v3.1 — Worth PMC | Mahd Dabdoub | Málaga, Spain | June 2026*
