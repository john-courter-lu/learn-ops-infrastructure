# Debug AI Prompts

Prompts used with Claude to investigate the "Slack handle update doesn't persist" bug.

1. Read LearningAPI/views/student_view.py and focus on the `update` method.

   A user reports that updating their Slack handle appears to succeed, but the change is gone after a page refresh. Walk me through what the `update` method does step by step, and identify what would cause a change to `slack_handle` to not persist to the database.

2. find it in the sibling directory

3. what Django concept explains why the change does not reach the database without it?

4. Copy all full explanations so far into a new file debug-ai.md under a heading like ## Step 2: Claude's trace of the update method. Save the prompts I used to a new file debug-ai-prompts.md.
