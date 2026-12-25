---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it (and its spec, if any) from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Read the complete file `C:\Users\wataru\.dsh\skills\tdd\SKILL.md` with your file-reading tool and follow its Markdown body (everything below the YAML frontmatter) as instructions to follow now. Resolve any relative companion-file links against that skill’s own folder. This helper is manual-only: read its file directly; do not call the `skill` tool for it. Use it where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, commit your work to the current branch.

Read the complete file `C:\Users\wataru\.dsh\skills\code-review\SKILL.md` with your file-reading tool and follow its Markdown body (everything below the YAML frontmatter) as instructions to follow now. Resolve any relative companion-file links against that skill’s own folder. This helper is manual-only: read its file directly; do not call the `skill` tool for it. Use it to review all commits made in this session, then commit any fixes on top.
