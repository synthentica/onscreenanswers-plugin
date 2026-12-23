# OnScreenAnswers for Hermes Agent

Rehearse a job interview one question at a time. Start with a general question, prepare from a job posting or compare two versions of an answer. The interview-practice skill works in plain text. No OnScreenAnswers account or API key is required.

## Try it

- “Ask me one technical interview question. Wait for my answer before giving hints.”
- “I’m applying for a QA role involving API tests, bug triage and regression tests. I wrote tests for checkout. Help me prepare three questions.”
- “How did you verify the fix? Compare ‘I tested it’ with ‘I reproduced the duplicate order, added a failing test and reran it after the fix.’”

Your chat model assesses clarity, relevance and evidence. The feedback tool calculates the score and the change between actual attempts at the same question. Scores are practice aids. They do not predict hiring decisions.

## Connection and privacy

This portable Agent Plugins v1 package contains configuration and an interview skill. It has no executable code, local tools, hooks, background tasks or dependencies. It does not read local files or store credentials. Hermes connects over Streamable HTTP to https://onscreenanswers.com/mcp. There are three remote tools, supplied at runtime outside the pinned package.

| Tool | What goes to OnScreenAnswers |
| --- | --- |
| practice_interview_question | One question topic |
| prepare_job_interview | A short role summary and three priorities with questions and coaching notes |
| show_interview_feedback | A paraphrased question, ratings, reasons and suggestions |

Leave out personal identifiers and confidential information. The chat provider processes the conversation. The hosted service processes tool inputs to return results without saving their contents. Cloudflare handles network requests and sees the connecting IP address. The service counts successful calls by tool and month without user identifiers. There is no client-side telemetry in this package. Optional website conversion statistics require consent.

## Beyond text practice

On the separate website, you can upload or paste a CV and add a job description, project examples and personal notes for tailored voice practice or live suggestions. Live mode shows short answer suggestions during a permitted interview and highlights words as you speak. Get everyone’s permission to transcribe. The plugin never listens to audio, starts a paid session or makes a purchase. Website sessions are paid separately.

[Setup guide](https://onscreenanswers.com/plugins) · [Privacy](https://onscreenanswers.com/privacy) · [Support](mailto:support@onscreenanswers.com)
