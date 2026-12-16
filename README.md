# Claude Code engineering skills

Seven independent Markdown skills for everyday software engineering. Each folder in `skills/` works on its own. The package has no hooks, plugins, executable files or account settings. It neither connects to services nor grants permissions. The two custom skills are `elon-principles` and `diff-review`.

## Install on a Mac or Linux machine

Review the files in [skills](skills/) first. If your project or a plugin provides a skill with the same purpose, choose one version to avoid conflicting instructions. Personal skills can take precedence over a repository skill of the same name.

To install all seven from a fresh checkout, run the following commands. Existing skill folders are skipped.

```sh
git clone https://github.com/sdcarlson/claude-engineering-skills.git &&
cd claude-engineering-skills &&
mkdir -p "$HOME/.claude/skills" &&
for folder in skills/*; do
  dest="$HOME/.claude/$folder"
  if [ ! -e "$dest" ] && [ ! -L "$dest" ]; then
    cp -R "$folder" "$dest" || break
  fi
done
```

For a selective install, copy only the folders you want from `skills/` to `~/.claude/skills/`. Keep one folder per skill, for example `~/.claude/skills/diff-review/SKILL.md`.

Start a new Claude Code session. Type `/` and look for the skill names. If local skills are managed or unavailable, use the configuration your organization provides. To remove a skill you just added, move its individual folder out of the skills directory.

## Use ordinary language

Claude can select these skills based on the task. Type a slash command when you want to choose one yourself. There is no trigger on every edit or commit. Repository procedures, access controls, and review requirements still apply.

| What you ask | Skill | What to expect |
| --- | --- | --- |
| “Do we need another queue? Challenge the design and ownership.” | `/elon-principles` | A recommendation, a simplification, and the evidence that would change the call |
| “Make the smallest change to support the new field.” | `/karpathy-guidelines` | Focused edits and a verifiable outcome |
| “This test only fails on the second run. Find out why.” | `/systematic-debugging` | A reproduction and a test that distinguishes explanations |
| “Implement this behavior with a regression test.” | `/test-driven-development` | A failing example, a fix, and a rerun |
| “Review the staged changes before I open a PR.” | `/diff-review` | Correctness and scope findings, sorted by impact |
| “The reviewer suggests removing the retry. Does that hold up?” | `/receiving-code-review` | Evidence for adopting, changing, or challenging the suggestion |
| “Verify the fix before we call this done.” | `/verification-before-completion` | Checks run, actual results, and remaining gaps |

For a quick check, try `/diff-review Review only this hypothetical change. A cache used to accept newer revisions only. The change unconditionally overwrites the current entry. Delivery can be out of order. Explain the risk without using tools.` Expect a concrete example of an older revision replacing a newer one. No line numbers or executed tests should be invented.

## What changed

- `elon-principles` retains direct communication, ownership, technical leadership, hiring, urgency, and high standards. Its engineering examples cover software delivery, measurement, and reliability.
- `diff-review` examines correctness across the whole change before considering scope. Review conclusions have explicit limits.
- `karpathy-guidelines` is the unchanged [upstream file](https://github.com/multica-ai/andrej-karpathy-skills/blob/main/skills/karpathy-guidelines/SKILL.md).
- Four self-contained versions of the [Superpowers](https://github.com/obra/superpowers) workflows avoid plugin references, external scripts, destructive test resets, and assumptions about who owns the code. The original folders are [systematic-debugging](https://github.com/obra/superpowers/tree/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/systematic-debugging), [test-driven-development](https://github.com/obra/superpowers/tree/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/test-driven-development), [verification-before-completion](https://github.com/obra/superpowers/tree/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/verification-before-completion), and [receiving-code-review](https://github.com/obra/superpowers/tree/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/receiving-code-review). Use one version of each workflow.

See [Claude Code skills](https://code.claude.com/docs/en/skills) for discovery, precedence, and invocation. Source credits are in [NOTICE.md](NOTICE.md).
