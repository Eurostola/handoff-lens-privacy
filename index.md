# Handoff Lens privacy notice — draft

This notice is a draft and remains subject to review.

## Data processed
When a user requests a handoff, the action reads a Jira issue key, summary, status, assignee display name, due date, description, last-updated time and linked-issue data through the Jira API as that user. The agent uses the returned context to generate a response in Atlassian Rovo.

## Storage and processing
The current app code has no app-owned database or Jira write endpoint and does not send this context to a non-Atlassian endpoint. Jira, Forge and Rovo process the request. Site administrators control the underlying Jira data. Atlassian's applicable logging, conversation retention and AI processing terms also apply.

Atlassian states that Chat and agent conversations are stored for 12 months after the last message, with earlier deletion available and a 28-day option via an administrator and Atlassian Support. Inputs and outputs are separately retained for 30 days for security investigations. See [Rovo data, privacy and usage guidelines](https://support.atlassian.com/rovo/docs/rovo-data-privacy-and-usage-guidelines/). Forge follows Atlassian's internal retention and disposal policy; see the [Forge privacy and security FAQ](https://developer.atlassian.com/platform/forge/faq-privacy-security/).

## Contact
Operator: ling ai
Support and privacy contact: eurostola@gmail.com
