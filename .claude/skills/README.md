# Project skills

The skills in this folder load in every Claude Code session on this repo,
cloud sessions included, which is why they're committed here rather than
installed as a plugin (a cloud container drops anything installed outside
the repo when it resets).

## Matt Pocock's skills

All 27 skill folders here are copied unchanged from
[mattpocock/skills](https://github.com/mattpocock/skills), plugin version
1.3.2 (commit `b2fb441`). The per-repo setup that
`/setup-matt-pocock-skills` writes lives in `docs/agents/` and in the
"Agent skills" section of `CLAUDE.md`.

Four names match skills Claude Code already ships: `code-review`,
`diagnosing-bugs`, `grilling`, `to-questionnaire`.

**Updating them:** clone the repo, then copy over every folder that its
`.claude-plugin/plugin.json` lists under `skills`, replacing the copies here.
Don't edit the copies in place unless you mean to fork them; an update
overwrites the edits.

### License

The copied skills are MIT-licensed:

    MIT License
    
    Copyright (c) 2026 Matt Pocock
    
    Permission is hereby granted, free of charge, to any person obtaining a copy
    of this software and associated documentation files (the "Software"), to deal
    in the Software without restriction, including without limitation the rights
    to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
    copies of the Software, and to permit persons to whom the Software is
    furnished to do so, subject to the following conditions:
    
    The above copyright notice and this permission notice shall be included in all
    copies or substantial portions of the Software.
    
    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
    IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
    FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
    AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
    LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
    OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
    SOFTWARE.
