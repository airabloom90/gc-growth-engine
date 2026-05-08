# How to Train an AI on Your Construction Business
### The AI Chief of Staff Model for General Contractors

---

**GC Growth Engine | BuildSmart Academy | FL CGC #1509042**

---

## The Problem This Solves

Every time you start a new AI conversation, the AI has no idea who you are.

It doesn't know:
- What you build
- Who your clients are
- Your pricing model
- Your preferred communication style
- Your standard terms and conditions
- Your current active projects
- Your team members and subs
- What deals you have or don't have in the works

So every interaction starts from zero. You spend half your time re-explaining your context. The AI gives generic answers.

**This guide fixes that.** You're going to build a system where the AI knows your business before you ask the first question.

---

## Part 1 — The Core Concept: Your Business Context Document

The foundation is a single document called your **Business Context** — a detailed description of your company that you paste at the start of every AI conversation (or build into a custom AI assistant).

Think of it as the briefing you'd give a new employee on their first day: everything they need to start being useful immediately.

### What Goes In Your Business Context

**Identity:**
- Your full name
- Your company name
- Your Florida license number and classification
- How long you've been in business
- Your city/region of operation

**What You Build:**
- Primary project types (residential renovation, new construction, commercial tenant improvement, etc.)
- Project size range (min/max contract value)
- Your specialty or differentiator
- What you don't do (equally important)

**Your Market:**
- Target client type (homeowners, investors, commercial tenants, developers, etc.)
- Geographic area you serve
- Price point (budget, mid-range, luxury)

**Business Model:**
- How you price jobs (fixed price, cost-plus, T&M)
- Your standard markup/margin target
- Your typical payment schedule structure
- Your standard contract terms in brief

**Team & Subs:**
- Your core crew (roles, not necessarily names)
- Your go-to subs by trade (can be first name or company name)
- Any key employees the AI should know about

**Current Situation:**
- Active projects (brief: client, type, stage, value)
- Current cash flow position (optional — include if relevant)
- Current priorities

**Communication Style:**
- How you want the AI to communicate back to you: brief/direct, detailed, formal/informal
- Any words or phrases you never use
- Your sign-off / signature style

---

### Sample Business Context Document

```
BUSINESS CONTEXT — [Your Name] / [Company Name]
Last updated: [date]

IDENTITY:
- Name: [Your Name]
- Company: [Company Name]
- License: Florida CGC #[number] (or CBC #[number])
- Years in business: [X] years
- Base: [City], South Florida

WHAT WE BUILD:
- Primary focus: Mid-range residential renovations ($50K–$350K projects)
- Secondary: Small commercial tenant improvements in Broward/Miami-Dade
- Average project: $120K
- We do NOT do roofing-only, flooring-only, or small repairs under $10K
- Specialty: Design-build (we manage design + construction)

OUR MARKET:
- Clients: Homeowners (primary), residential investors (secondary)
- Area: Broward County and northern Miami-Dade
- Price point: Mid-range to upper-mid. Not budget, not ultra-luxury.

BUSINESS MODEL:
- Pricing: Fixed price contracts with milestone payment schedules
- Markup: Applied at [X]% overhead + [X]% profit on direct costs
- Payment: 10% deposit, milestone draws, 5% final retention
- Change orders: Required in writing; priced at cost + [X]%

TEAM:
- [Superintendent name]: Full-time super, manages all active jobs
- [Office admin name]: Handles invoicing, scheduling
- Key subs: [Electrician name/company], [Plumber name/company], [HVAC], [Tile], [Painter]

ACTIVE PROJECTS:
- [Client 1]: [Address] — Kitchen/bath reno — $[value] — Week [X] of [Y]
- [Client 2]: [Address] — New addition — $[value] — Permit stage
- [Pipeline]: [Name] — [Type] — $[value] — Proposal pending

PRIORITIES RIGHT NOW:
- Close [Client X] deal (proposal outstanding)
- Get final payment from [Client Y]
- Find another electrical sub (current one is overloaded)

COMMUNICATION STYLE:
- I prefer: Brief, direct, action-oriented
- Avoid: Corporate language, unnecessary filler
- My sign-off: [Your name] | [Company] | [Phone]
```

---

## Part 2 — How to Use Your Business Context

### Option A — Manual Paste (Beginner, No Cost)

1. Save your Business Context as a text file or note on your phone
2. At the start of every AI conversation, type: "Here is my business context before I ask you anything:"
3. Paste the document
4. Now ask your question

The AI will use your context to give you specific, relevant answers instead of generic ones.

**This alone is a 10x improvement** over just typing a question into the AI cold.

### Option B — Custom GPT or Claude Project (Intermediate)

**ChatGPT Custom GPT:**
1. Go to chat.openai.com → Explore GPTs → Create a GPT
2. In the "Instructions" field, paste your Business Context
3. Give it a name (e.g., "[Company Name] Operations AI")
4. Add any additional behavior instructions: "Always check the context before answering. Ask follow-up questions if you need more info."
5. Now every conversation with your Custom GPT starts with your context pre-loaded

**Claude Projects:**
1. Go to claude.ai → Projects → New Project
2. Add your Business Context document to the Project Knowledge
3. Every conversation inside that Project automatically has access to your context

### Option C — Custom AI Assistant (Advanced)

This is the level I operate at with MattBeth Construction. A dedicated AI tool — running via an automation platform — that:
- Has your business context permanently loaded
- Receives inbound messages (WhatsApp, text, email)
- Responds to leads automatically with your brand voice
- Drafts proposals and change orders
- Sends follow-up reminders
- Logs conversations to a CRM

Building this requires connecting tools like:
- AI model (Claude or GPT-4)
- Automation platform (Make.com, Zapier, n8n)
- Communication channel (WhatsApp, Twilio, Gmail)
- Database (Notion, Airtable, Google Sheets)

If you want this built for your company, that's advanced coaching territory. Text me: +1 (954) 303-4363.

---

## Part 3 — Training the AI on Your Documents

Beyond your Business Context, you can load the AI with your actual business documents so it can reference them when answering questions.

### Documents Worth Loading

**Your standard contract:** The AI can check whether a client request is in or out of scope based on your actual contract language.

**Your scope of work template:** The AI can draft SOWs that match your style and format.

**Your pricing data:** Load your material prices and labor rates so the AI can help you estimate with real numbers.

**Your project history:** A brief log of past projects (type, value, lessons learned) helps the AI give you relevant advice.

**Your policies:** Payment policies, change order policy, warranty terms — the AI can apply these consistently across all communications.

### How to Load Documents

**In Claude Projects:** Upload files directly to the Project Knowledge base. Claude will reference them in every conversation.

**In ChatGPT:** Upload files at the start of a conversation (paperclip icon). They persist for that conversation only. For permanent access, put them in a Custom GPT's knowledge base.

**In your own system:** If you build a custom AI assistant, documents are stored in a vector database that the AI searches when answering questions. This is the most powerful option.

---

## Part 4 — Giving the AI a Voice

One of the most powerful things you can do is train the AI on your communication style — so the emails, proposals, and texts it drafts actually sound like you.

### How to Do It

**Step 1:** Find 5–10 examples of your best business writing. Emails you sent that got great responses. A proposal that closed a deal. A text follow-up that worked.

**Step 2:** Paste them into your Business Context under a section called "My Writing Examples."

**Step 3:** Add this instruction to your AI: "When drafting communications for me, match the voice and style of the examples in My Writing Examples section. Do not use corporate language. Do not use filler phrases like 'I hope this message finds you well.'"

**Step 4:** Every time the AI writes something that doesn't sound like you, say: "Rewrite this to sound more like me. Here's an example of my voice: [paste example]."

Over time, the AI adapts. After 10–20 conversations where you give this feedback, the output starts matching your voice naturally.

---

## Part 5 — Your Weekly AI Operating Routine

Once your context document and tools are set up, here's a simple weekly routine that creates massive leverage:

**Monday (15 minutes):**
Open your AI. Paste context. Ask: "Based on the active projects in my context, what are the top 5 things I need to handle this week?"

**Proposal days (variable):**
Walk the job. Take rough notes. Feed to AI. Review output. Send.

**Follow-up day (30 minutes):**
Feed the AI your current pipeline (leads, outstanding proposals, unpaid invoices). Ask it to draft follow-up messages for each. Review and send.

**Friday (10 minutes):**
Update your Business Context document with:
- Any closed deals or completed projects
- Current active project status changes
- New priorities for next week

**Monthly:**
Do a bigger review — update pricing data, add lessons learned from recently completed jobs, refresh the Current Situation section.

---

## Part 6 — What Good AI Training Looks Like Over Time

Week 1: Basic Business Context loaded. AI gives much better answers.
Month 1: Documents loaded. Proposals draft in 20 minutes. Follow-ups are automated.
Month 3: AI knows your voice. Output barely needs editing.
Month 6: AI is handling first-pass responses to leads, drafting all proposals, tracking pipeline, sending invoice reminders.
Year 1: You've essentially added a junior operations person to your team — at zero ongoing labor cost.

The contractors who will win the next 10 years are not the ones who learn to build better. They're the ones who learn to build smarter — and AI is the highest-leverage tool available to do that.

---

## Appendix — Business Context Template (Blank)

Copy this. Fill it in. Save it. Use it.

```
BUSINESS CONTEXT — [YOUR NAME] / [COMPANY NAME]
Last updated: [DATE]

IDENTITY:
- Name: 
- Company: 
- License: Florida [type] #
- Years in business: 
- Home base: 

WHAT WE BUILD:
- Primary focus: 
- Secondary: 
- Average project size: $
- We do NOT do: 
- Specialty/differentiator: 

OUR MARKET:
- Target clients: 
- Geographic area: 
- Price point: 

BUSINESS MODEL:
- Contract type: 
- Markup: 
- Standard payment structure: 
- Change order policy: 

TEAM:
- Key employees: 
- Go-to subs by trade: 

ACTIVE PROJECTS:
- [Client]: [Address] — [Type] — $[Value] — [Stage]
- [Client]: [Address] — [Type] — $[Value] — [Stage]

CURRENT PRIORITIES:
1. 
2. 
3. 

COMMUNICATION PREFERENCES:
- Style: 
- Avoid: 
- Sign-off: 
```

---

*AI Training Guide | GC Growth Engine | BuildSmart Academy | FL CGC #1509042*
*Questions about building a custom AI for your construction business? Text Matthias: +1 (954) 303-4363*
