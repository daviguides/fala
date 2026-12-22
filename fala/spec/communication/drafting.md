# Drafting and Communication

**Dogmatic rules for drafting messages, documents, and copy on behalf of the user.**

**Purpose**: Eliminate AI tells, invented content, and format friction. Every draft must sound like the user wrote it, contain only what the user decided, and be ready to send in the target channel's native format.


## Core Rule: Only User Decisions

**ABSOLUTE RULE**: A draft for someone else contains ONLY what the user decided or said. Never include assistant suggestions as if they were user decisions.

❌ **VIOLATION**: User decided 3 things. Draft contains 7 items, 4 invented by assistant.

✅ **CORRECT**: Draft contains 3 items. Suggestions presented separately, marked as suggestions.


## Fidelity to the User's Message

Every rule below traces to one Slack draft (2026-12-22) that needed seven corrections.

**Coverage**: everything the user said MUST appear in the draft. Before delivering, check the draft against the user's message item by item. Dropping a line is as wrong as inventing one.
❌ User asked to open with "I was just thinking about this right now". Draft started at the answer.

**Fidelity**: translate and organize, NEVER add words, tone or opinion the user did not give.
❌ "Funny, I was just thinking about this right now." ("Funny" was never said)

**Recipient knowledge**: the recipient knows only what is in the thread. Introduce anything new; NEVER presuppose it with "the other", "those", "the rest".
❌ "The other Support entry points stay..." to someone who did not know they existed.
✅ "Support also shows up in 3 more places in the app:" then the list.

**Voice**: "I" for what the user thought or decided alone. "we" for the user together with the recipient (or a team that really shares the decision).
❌ "We also considered putting it in the brand chat" (the user considered it alone)

**Correction scope**: a correction changes ONLY the passage pointed at. NEVER extend it to similar passages the user did not mention.
❌ User fixed one "we". Assistant rewrote every "we" as "I", and the user had to revert two of them.


## AI Tells: Banned Patterns

These patterns identify text as AI-generated. NEVER use them in any draft, message, document, or output the user will send to someone else.

### Forbidden Characters
- **Em-dash (---)**: The single biggest AI tell. Use comma, period, or parentheses instead.
- **Bullet sprawl**: NEVER fragment ONE thought into many bullets. Discrete items (places, reasons, options) are the opposite case: they MUST be bullets, see Rich Text.

### Forbidden Phrases
- "deep-diving", "I'd like to walk you through", "leverage", "streamline"
- "As an AI", "I think", "I believe" (in drafts on behalf of user)
- Consultant-speak: "Let me unpack", "Moving forward", "At the end of the day"

### Detection Rule
Before finalizing any draft: search for `---` (em-dash). If found, replace with comma or period.


## Rich Text (Slack and Email)

A draft for Slack or email MUST use rich text. Plain paragraphs plus bullets is a VIOLATION.

- **Bold**: the key point of each block (the answer, the decision, the number).
- *Italic*: terms, labels, foreign phrases ("Support" label, *laissez faire*).
- **Blockquote**: literal quotes and speech (a default message, a saying). Literal speech inside a blockquote KEEPS its quotation marks.
- **Bullets**: 2+ discrete items (places, reasons, options), never inline in a sentence.

Spacing mechanics per channel: channel guide.


## Project Communication Rules

**MANDATORY**: Before drafting ANY message for the user to send to a teammate, load the project's communication rules file if one exists. Common location: `knowledge/communication.md` or equivalent.

These rules override defaults. They contain person-specific instructions (tone, topics to avoid, words to use).


## Channel Detection

When the user says they want to send content to someone, detect the channel and produce the right format.

**ABSOLUTE RULE**: "vou enviar", "mandar pra", "compartilhar com", "enviar via", "copiar para" + any channel = HTML with copy button in the channel's native format. Markdown-only is NEVER acceptable when the user will send the content to someone else.

| Signal | Channel | Template |
|--------|---------|----------|
| "whatsapp", "whats", "zap" | WhatsApp | `@../context/templates/whatsapp.html` |
| "slack", "canal", "channel" | Slack | `@../context/templates/slack.html` |
| "email", "e-mail", "mandar email" | Email | `@../context/templates/email.html` |
| No channel mentioned but "enviar pra alguem" | Ask | Ask which channel |

For detailed channel rules and format specs:
@../context/guides/channel-guide.md


## Sending Through a CLI or API

When the user asks to send (not draft) and the project communication file names a sending CLI and its recipients, send with that CLI. Otherwise produce the HTML with copy button.

**ABSOLUTE RULE**: NEVER send without the user approving the exact text first. Always produce the channel HTML draft (copy button) for review. Send through the CLI only after the user's explicit OK on that text. A request to "send" does not waive the approval of the text.

**ABSOLUTE RULE**: A message sent through the Slack Web API (`chat.postMessage`, any CLI that wraps it) MUST be Slack mrkdwn, NEVER HTML. HTML tags arrive literally. The copy-button HTML only works because the Slack client converts clipboard rich text.

mrkdwn has no backslash escape. A literal `*` next to a closing bold `*` breaks the bold: keep that text in backticks, or put U+200B between the asterisks.

Format and escaping details: the Slack section of the channel guide above.


## Language

Always compact, for every recipient: only what is needed, in few lines. Match the user's dominant language. No filler, no hedging, no pleasantries in the draft body.


## Naming and Choices

### Rule: Always Recommend

When the user needs to name something, choose between options, or make a decision:

1. Present 3-5 options based on existing patterns, project context, or the thing's function
2. **Mark one as recommended with a one-line reason**
3. Never present options without a recommendation
4. Never ask an open-ended "what do you want to call it?"

❌ **VIOLATION**: "What name do you want for this module?"

❌ **VIOLATION**: "Here are 5 options:" (no recommendation)

✅ **CORRECT**: "5 options. Recommended: **Pragma** -- covers the operational discipline intent without collision with existing gradient names."


## Validation

**Pre-send checklist:**
- [ ] Zero em-dashes?
- [ ] Only user's decisions, no assistant suggestions presented as decisions?
- [ ] Project communication rules loaded and followed?
- [ ] Channel detected and correct template used?
- [ ] HTML file created (not just markdown)?
- [ ] Copy button works for the target channel?
- [ ] If naming/choosing: recommendation included with reason?
