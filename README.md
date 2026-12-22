# OnScreenAnswers

For Claude Code, load the unpacked folder with `claude --plugin-dir ./claude`. For Claude web or desktop, use the remote connector URL https://onscreenanswers.com/mcp with no authentication where custom connectors are enabled.

Try “Prepare me for this job using the posting and my experience below.” Claude identifies three priorities and prepares an interview question for each. You can also ask for a general question and feedback on an answer or a comparison of two attempts.

The connector receives a topic or concise model-generated summaries, questions and assessments. Keep identifying details out of the conversation. Drafts stay in the card until you choose to share a message. If the host cannot send messages, copy the preview to your chat. No account, payment or voice session is needed.

[Privacy](https://onscreenanswers.com/?view=privacy) · [Support](https://onscreenanswers.com/?view=help)

## Example requests

- Give me one technical interview question.
- Prepare three questions for a QA role involving API tests, bug triage and regression tests. I wrote tests for checkout.
- Compare my answers to “How did you verify the fix?” First, “I tested it.” Then, “I reproduced duplicate orders with concurrent requests and verified the regression test passed after the fix.”

## Connection and privacy

This plugin uses the remote OnScreenAnswers MCP server over HTTPS. No local commands run. The server processes tool inputs to return the card and text without saving them to a user profile or passing them to a separate AI service. Your chat provider handles the conversation under its own policies. Avoid confidential details. For clients without cards, use the text result. If tools are unavailable, check that the connector is enabled and retry in a new chat.

[Setup and troubleshooting](https://onscreenanswers.com/plugins) · [Contact support](mailto:support@onscreenanswers.com)
