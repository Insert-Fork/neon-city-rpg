# Neon city RPG

Choices, gangs and implants in a city that never switches off.

**Nothing to play yet.** The project opens, the checks run and the first tasks are waiting.

**[Download the latest version for Windows](https://github.com/Insert-Fork/neon-city-rpg/releases/download/latest-build/neon-city-rpg-windows.zip).** It updates every time a change is accepted. For now it only shows a start screen. Windows may warn you that it doesn't know the app, because we don't sign our builds yet.

[What we're making](VISION.md) explains how the game should feel and look.

## First version

One street and one mission with two different endings. In the first version you can:

- walk down one street at night
- talk to people and choose what to say
- finish one mission in two different ways
- use one implant that changes how you play

## Point your agent at it

Paste this into Codex, Claude Code, Cursor or the coding agent you use:

```
Clone https://github.com/Insert-Fork/neon-city-rpg and read AGENTS.md first. Suggest one or two open tasks from the Core milestone that nobody has taken, with a short plan, and wait for my answer. Then do the one I choose, run tools/check.sh, and help me try it before opening a pull request from my fork.
```

It will follow [AGENTS.md](AGENTS.md). You choose the task, you play the result and you answer for it.

## Work by hand

1. Install [Godot 4.7.2](https://godotengine.org/download/archive/4.7.2-stable/).
2. Fork this repo, clone your fork and open `project.godot`.
3. Choose a task and comment on it.
4. Run `bash tools/check.sh` before you open a pull request.

## Progress

- **[Core](https://github.com/Insert-Fork/neon-city-rpg/issues?q=is%3Aissue+milestone%3ACore):** what the first version needs. We build all of it, with no vote.
- **[Community](https://github.com/Insert-Fork/neon-city-rpg/issues?q=is%3Aissue+milestone%3ACommunity+sort%3Areactions-%2B1-desc):** what comes next. Add a 👍 to the ideas you want, and the most voted ones go first.
- **Mac and Linux:** each has its own milestone, for people who want to bring the game there.
- **[Milestones](https://github.com/Insert-Fork/neon-city-rpg/milestones):** how far along we are.

## Looking for a lead

This game needs someone to decide what goes in, play it often and review what people send. If that's you, [say so here](https://github.com/Insert-Fork/.github/issues/4) and tell us what you'd build first.

Built in Godot. It can build on the streets and traffic from Open city.

Read [how to contribute](https://github.com/Insert-Fork/.github/blob/main/CONTRIBUTING.md) and the [AI policy](https://github.com/Insert-Fork/.github/blob/main/AI_POLICY.md). Code is under the [MIT license](LICENSE), and art and sound under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) unless a file says otherwise.
