# My-first-work
A mini and basic AI Agent which satisfies the user need

https://eu1.make.com/public/shared-scenario/pIFv9FxKz37/integration-rss-google-gemini-ai-json

Problem Statement :
AI Chatbot With Multi-Input Processing Using No-Code Automation

Why agents? 
#Agents can:
#call APIs
#update sheets/databases
#trigger workflows
#send notifications
#read structured data
#analyze JSON
!!!Agents are used because they allow AI systems to think, decide, and take actions automatically, making complex workflows possible without coding.

### What you created -- What's the overall architecture? 
 ┌──────────────────────────────────────────────────────────┐
 │                        USER                                                                                                                  │
 │ (Website / WhatsApp / Telegram / App / Flowise UI)                                                            │
 └──────────────────────────────────────────────────────────┘
                      │  user message + metadata
                     ▼
 ┌──────────────────────────────────────────────────────────┐
 │               1. MAKE.COM – CUSTOM WEBHOOK                                                                      │
 │ Receives all inputs (text, fields, dropdowns, JSON)                                                             │
 └──────────────────────────────────────────────────────────┘
                      │  structured JSON forwarded
                     ▼
 ┌──────────────────────────────────────────────────────────┐
 │                 2. JSON PARSER MODULE                                                                                     │
 │  Extracts: title, hook, angle, keywords, etc.                                                                           │
 └──────────────────────────────────────────────────────────┘
                      │ cleaned parameters
                     ▼
 ┌──────────────────────────────────────────────────────────┐
 │           3. DATA ENRICHMENT & LOGIC LAYER                                                                       │
 │ Use Make tools:                                                                                                                       │
 │ • Gmail                                                                                                                                     │
 │ • RSS feed                                                                                                                               │
 │ • Google Sheets                                                                                                                      │
 │ • Gemini  2.0 Flash     and  Parse JSON                                                                                │
 │ Adds: user profile + history + context                                                                                   │
 └──────────────────────────────────────────────────────────┘
                     │ final structured data
                     ▼
 ┌──────────────────────────────────────────────────────────┐
 │                4. PROMPT BUILDER (Make)                                                                                   │
 │ Generates final prompt for Gemini:                                                                                        │
 │ - User message                                                                                                                       │   
 │ - Context/history                                                                                                                     │
 │ - Many inputs                                                                                                                          │
 │ - Goal                                                                                                                                       │
 └──────────────────────────────────────────────────────────┘
                     │ final prompt
                     ▼
 ┌──────────────────────────────────────────────────────────┐
 │                   5. GEMINI AI MODULE                    │
 │ Make.com's Google Gemini:                                 │
 │ - Generate Text                                           │
 │ - Structured output (JSON mode)                           │
 │ - Few-shot examples                                       │
 └──────────────────────────────────────────────────────────┘
                     │ AI-generated result
                     ▼
 ┌──────────────────────────────────────────────────────────┐
 │                6. RESPONSE FORMATTER                                                                                     │
 │ Converts Gemini output → chat format                                                                                 │
 │                                                                                                                                                   │
 └──────────────────────────────────────────────────────────┘
                     │ formatted reply
                     ▼
 ┌──────────────────────────────────────────────────────────┐
 │              7. SEND MESSAGE BACK TO USER                                                                          │
 │ - Gmail.com                                                                                                                             │
 │                                                                                                                                                   │
 │                                                                                                                                                   │
 │                                                                                                                                                   │
 └──────────────────────────────────────────────────────────┘
                      │ delivery
                     ▼
 ┌──────────────────────────────────────────────────────────┐
 │                         USER                              │
 └──────────────────────────────────────────────────────────┘



### Demo --
Sends the message user's email



### The Build -- How you created it, what tools or technologies you used.
AI technology - Gemini 2.0 flash , google cloud(refereed some videos)  


### If I had more time, this is what I'd do
