---
status: exploring
---

# Reviewer coordination server

Source: a review session on 2026-11-27 that ran in the user's home directory and not in this repository. Two reviewers on different hosts reviewed the same text independently: a Claude Code reviewer on the model Fable and a Codex reviewer on the model Astra. The user then had them work out one joint fix proposal. The controller of that session relayed every message between the two reviewers by hand. The user's idea is that an MCP server in this repository could carry those messages, so that the reviewers talk to each other directly. The user has decided the turn rules in the section "Decided so far". Everything else in this draft is open.

## The idea

The server gives each reviewer a small set of tools, such as one tool that posts a message and one tool that waits for the peer's next message. Both hosts can call MCP tools, so the same server serves a Claude Code reviewer and a Codex reviewer. The server keeps the record of the conversation and can enforce the rules of the exchange. The controller starts the reviewers, and afterwards it reads the agreed proposal from the server. The user still decides which fixes the controller applies.

## Why the user prefers a server over the alternatives

The session considered three other ways to let the reviewers talk:

- **A relay by the controller.** This is what the session did. It works, but the controller has to pass every message on and combine the replies.
- **A shared file that both reviewers append to.** The file tools of both hosts replace or patch a file, so each reviewer would need a helper command for appending, and with it shell access.
- **Reviewers that resume each other from the command line.** The Codex reviewer would then have to leave its read-only sandbox, because a Claude Code session needs network access and writes to its own data folder.

A server avoids the permission problem of the last two ways, if one assumption holds: a host runs an MCP tool call itself, outside the sandbox that limits the reviewer's own shell commands. Nobody has verified that assumption for Codex.

## What the manual relay showed

- **The exchange converged.** In five steps the two reviewers agreed on five changes, and each confirmed the complete proposal word for word in its own message to the controller. One reviewer withdrew one of its own findings, because it found that its own fix would cause harm.
- **Each reviewer caught faults in the other's wording.** Three successive texts for one sentence failed against a concrete case from the peer. In the earlier rounds of the same session, such faults surfaced only one round later, after the user had already decided on the fix.
- **Neither reviewer gave way without a case.** The instructions required a concrete case for a disagreement and a check of the whole text for an agreement.
- **Parallel rounds caused extra work.** Both reviewers wrote at the same time in every round, so each one answered a message that its peer was already replacing. On one topic the two rulings crossed: one reviewer accepted a text in the same round in which its author gave that text up. The controller had to combine the rulings mechanically and add a step that it had not planned. The user's view is that alternating turns would probably avoid those merges.
- **Sessions paused between the steps.** The controller resumed each reviewer for every step. A resumed Claude Code subagent keeps its prompt cache for only five minutes by default, so a conversation with pauses needs a longer cache lifetime on that host. A server that keeps both sessions in one long turn changes this cost, and nobody has measured how.

## Decided so far

The user decided these three rules on 2026-11-27, after the manual relay.

- **Independent reviews first, without fixes.** Both reviewers review the text at the same time, and neither sees the other's work. A review contains findings only. Fixes come later, in the conversation.
- **Alternating turns after that.** The reviewers then take turns. The first turn receives both reviews and posts the first complete proposal. Every later turn either accepts the current proposal unchanged or posts a new complete proposal. Only one proposal is current at any time, so nobody has to merge two texts.
- **A coin flip picks the first reviewer.** The controller or the server chooses at random which reviewer takes the first turn, and it writes the choice into the record. The first proposal sets the wording that every later turn starts from, so a fixed order would tilt the results toward one model over many runs.

## Protocol elements that came up

These elements are not decided.

- **Exact text.** Every proposed fix gives the exact old text and the exact new text, so that the controller can apply it mechanically.
- **Evidence.** A reviewer that disagrees gives a concrete case. A reviewer that agrees first checks the new text against the whole text under review and against the user's decisions.
- **Severity.** A reviewer may withdraw its own finding and says why. It may not lower the severity of its peer's finding.
- **The user's decisions.** Both reviewers receive them, and neither may reopen one. A fix that needs a new decision is marked as such, with the options.
- **Numbered proposals and a common end.** Each proposal has a number. The conversation ends when a turn accepts the current proposal unchanged, because both reviewers then support the same numbered proposal.
- **Separate reports.** Each reviewer reports the accepted proposal to the controller on its own. The controller takes the agreed text from the server's record and not from either report, so neither reviewer can misreport the agreement. The user asked for this property.
- **Limits.** A maximum number of messages and a deadline end a conversation that does not converge. The reviewers then state the remaining differences, and the user decides.

## Open questions

- **Waiting.** A server cannot wake a session that has stopped. Each reviewer must therefore stay in its turn and call a tool that blocks until the peer has posted. How long may such a call block on each host? The registration-time check for `MCP_TOOL_TIMEOUT` in `README_CONSULTANT.md` concerns the same limit.
- **The sandbox assumption.** Can a Codex reviewer in a read-only sandbox call the server's tools? See the section on alternatives above.
- **Where the feature belongs.** The server is machinery for a review workflow, and the Nightshift plugin owns such workflows. The draft [second-opinion gate integration](second-opinion-gate-integration.md) raises the same question for `consult`.
- **Which server hosts the tools.** The tools could live in a new server or in an existing one.
- **Start and end.** How does the controller start both reviewers, and how does it learn that the conversation has ended?
- **More than two reviewers.** The session had two. Whether the protocol should allow more is open.
