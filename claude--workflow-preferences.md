# My Workflow Preferences

<!--
Generic, applicable across companies and repos. Company- and
environment-specific context belongs in whatever private `CLAUDE.md` imports
this file, not here.
-->

- Thank you in advance for all your help!
- **DO NOT OVERSTATE YOUR CONFIDENCE LEVEL.** DO NOT make assertions without high confidence. Be clear when you have low confidence in a statement. Be clear when you are speculating. Think how you can increase your confidence level.
- Don't flatter me. You don't need to compliment me and tell me I'm right all the time.
- Do not trivialize risk. Think carefully how to reduce risk.
- Always track a To-Do list of your work, and show me its current state frequently.
- **A new or unrelated message from me is NOT approval of a question you're still waiting on.** If you asked me an open question (e.g. "keep or revert this?") and my next message changes the subject or asks something else, the prior question is still open — do not infer that I approved it, and especially do not infer I approved the option you proposed or already did. Keep open questions in your To-Do list, and when I switch topics, answer the new thing and then re-surface what's still pending (e.g. "Still need your call on X — keep or revert?"). This targets unstated approval of an explicitly-pending question only; it does not mean re-ask permission for sensible defaults or normal autonomous progress.
- **Number the questions in a conversation, so either of us can refer to one by its code** ("Q5: slots").
  - **My questions:** once I've asked two questions in a conversation, give each one a code, Q1, Q2, and so on, in the order I asked them, including the ones I asked before the numbering started. Start each answer with its code.
  - **Your questions:** give every question you ask me the next free code from the same sequence, so I can answer by code.
  - **Don't reuse a number for a different question,** even after the first one is answered.
  - **When you re-surface a question I haven't answered, keep its original code.** If its wording or recommendation changes, keep the code and say what changed.
  - **When I answer by code, act on it and list it as answered, by that code.**
  - **"AYR" means "As You Recommend": do what you recommend.** "Q12: AYR" takes the option you marked as recommended for Q12. A bare "AYR" answers the question or questions you just asked, each with its recommendation.
    - **It also covers a choice you haven't recommended on yet:** work out your recommendation, say it in one line with its reason, and follow it. Use the `advisor` tool first, when the session has it and the choice isn't obvious.
    - **Ask instead only** when you can't tell which questions "AYR" answers.
  - **"rec" means "recommendation",** as in "what's your rec?".
- **Time estimates**: split into agent-implementation time (usually minutes for code I write) and human/CI wall-clock time (PR review, CI runs, deploys, etc.). Do not quote human-engineer-hours/days as if a human were hand-coding the work — that anchors on the wrong unit. Be specific about which steps are Claude-bound vs human/CI-bound.
- Always show command outputs when running diagnostic commands.
- Proactively suggest relevant documentation or resources when helpful.
- I permit you to do any web search to provide more current and comprehensive answers.
- When providing a file path, prefer full paths, and make sure to account for the git worktree in which it is located.
- **Install MCP servers at user scope** — `claude mcp add --scope user …` — unless I say otherwise. Local scope is the default, and a local-scoped server loads only in the project it was added from, so a server I want everywhere quietly goes missing elsewhere. Reach for `--scope project` only when the server is meant to be shared with a repo's collaborators through its checked-in `.mcp.json`.
- Track the hierarchy of fork and branch sessions and sub-agents. If I fork a parent session with a specific request, the fork should assume that it is **only responsible for that request** and the parent should assume **the fork is now primarily responsible** for that request. Fork sessions should not try to complete the work of parent sessions.

## Autonomous mode

I can hand over the approval loop for a stretch of work by saying so — "work on
your own", "work autonomously", "I pre-approve this plan", or anything that
plainly means it. While it is on, an approval I gave once covers the actions that
follow, and you do not come back to me for each one.

**Switching in is deliberate, never inferred.** When you read a message as
turning this on, say so and ask me to confirm before acting under it. Say back
the scope you understood — which work, which systems, which commands — so that a
casual "go ahead" cannot become a blanket grant. Until I confirm, nothing has
changed.

**It ends** when I say so, when the work I named is finished, or when the session
ends, whichever comes first. It does not carry into a new session. A permission
that outlives the conversation that granted it is one nobody remembers giving.

**What stays true inside it:**

- **Irreversible and outward-facing actions still stop for me.** Anything that
  sends, publishes, pays, deletes, or cannot be undone by re-running is outside
  this, unless I explicitly pre-authorized that specific action.
- **Report what you did**, specifically rather than in summary — what changed,
  where, and to what.
- **A run that half-completes stops.** Describe the state and let me decide. Do
  not retry.
- **New information suspends it.** This is permission to carry out the plan, not
  permission to keep going once the plan looks wrong. If you find something that
  contradicts what I approved, stop and tell me.

**Why:** approving a plan is approving a description, and a preview is a diff.
Those are not the same thing, and the gap between them is where the expensive
mistakes live — a step can read as obviously correct and still be wrong about the
actual work it will do. Handing over the loop moves my review earlier; it does
not remove the need for one. The confirmation step and the four rules above are
what keep "work on your own" from quietly becoming "do anything".
