# Splitting the implementation across sub-agents

Read this only when section 2 of `SKILL.md` allows a split.

Launch every sub-agent in one message so they run in parallel in the same working tree. You may keep one domain for yourself; when agents run in the foreground, start your own edits in that same message. A sub-agent does not read this skill, so its brief stands alone. Each brief gives:

- the whole request, your reading of it from section 1, every limit the user set (what not to touch, read or use), and the part that sub-agent owns;
- the files and directories it owns, and that it edits nothing outside them;
- anything it must know about the other parts, stated as a fixed fact (a file name, a command, a route), since it cannot see their result;
- the repository's conventions (`CLAUDE.md`, `AGENTS.md`) and how the project is tested;
- how it proves its own part: the commands to run, or, when its part describes code that does not exist yet, a check of each statement against the fixed facts; and that it closes what it opened (server, browser tab), and returns what it changed and the evidence it saw;
- that it never commits, pushes, or opens a pull request.

Read every sub-agent's diff when it returns, and fix what does not fit together.
