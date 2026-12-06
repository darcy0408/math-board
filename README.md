# Math Board

A one-page math tutor. Type a problem and it gets worked out one step at a time on a dark "board", each step in its own color, with stacked fractions (MathJax) and a plain-English reason for every move.

- **Next step / Show all steps**: reveal at your own pace.
- **Explain this a different way** and **Ask about this step**: follow-up questions, answered with rendered math.
- **Talk instead**: dictate a question.
- **Read it to me** and **Talk me through it**: read steps and answers aloud; the switch plays the steps like a video.

It runs as a Claude artifact and uses the artifact runtime capabilities `sample` (ask Claude), `tts` (read aloud) and `dictation` (speech to text). Opened outside Claude, only the built-in example works.

Published artifact: https://claude.ai/artifact/TPNTUeFXhT4ai8W793Lq1h (private to the owner).

To update the live page, edit `index.html` and republish it to that artifact.
