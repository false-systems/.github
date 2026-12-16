<img src="false-systems.svg" alt="False Systems: computing as craft." width="100%">

**Agent work that lasts, aligns and answers for itself.**

Agent work today lives in a terminal on someone's laptop. Close the lid and it
stops; ask what happened and you get the agent's own account. False Systems
builds the place where that work runs instead: on machines you manage, under
its own identity, with a record of what actually happened.

[false-systems.com](https://false-systems.com) ·
[Habitat](https://false-systems.com/habitat.html) ·
[Journal](https://false-systems.com/blog.html) ·
[Manifesto](https://false-systems.com/manifesto.html) ·
[LinkedIn](https://www.linkedin.com/company/false-systems/) ·
[Request access](mailto:yair@false-systems.com?subject=Habitat%20access)

## Habitat

**Run there. Work here. Keep the record.**

Habitat is where agent work runs. Agents, builds and shells run on machines
your team manages, while your editor and terminal stay on your laptop.

- **It lasts.** The work keeps going when the laptop closes, and you can pick
  it up from another device.
- **It aligns.** Each piece of work has one identity and one writer at a time.
  Agents working toward the same goal are told about each other.
- **It answers for itself.** Habitat records how each command actually ended.
  When it cannot know, it writes "unknown" rather than guess.

It runs on Linux or Kubernetes, and works with Claude Code, Codex or your own
agents.

```sh
habitat up
habitat run -- cargo test
habitat shell
```

Read [Habitat: Where Work Lives](https://false-systems.com/habitat-where-work-lives.html),
or [request access](mailto:yair@false-systems.com?subject=Habitat%20access).

## The platform

<img src="platform.svg" alt="People and agents start a piece of work. Control Plane coordinates who may do what, Habitat runs it on replaceable workers, and Evidence records what happened." width="100%">

Habitat keeps the work, Control Plane sets the rules, and the record keeps each
fact's source.

| | |
|---|---|
| [**Habitat**](https://false-systems.com/habitat.html) | Executes. Every piece of agent work gets a place to run, an identity that outlives the laptop, and a record of what actually happened. |
| [**Control Plane**](https://false-systems.com/control-plane.html) | Coordinates. Knows people, agents and their work, and decides who may change what. Agents act under their own name, with rights narrower than their person's. |
| [**Evidence**](https://false-systems.com/evidence.html) | Establishes. A checkable account of what happened, separate from the agent's own story, that keeps what was observed apart from what was inferred. |

## Open tools for working with coding agents

Four small command-line tools, free and MIT licensed. Each one works alone.
Together they take a change from an agent's first prompt to production:
checked, reviewed by a second agent, landed and deployed, with no server and
no pull request required.

<img src="loop.svg" alt="A piece of work moves through five steps: start, check, review, land, deploy. toimija starts it, sykli does the other four, ohjaa holds what agents know, and vessa counts what agents used." width="100%">

| Tool | What it does |
|---|---|
| [**toimija**](https://github.com/false-systems/toimija) | Starts an agent with the facts of the repository, and shows who is working where. |
| [**sykli**](https://github.com/false-systems/sykli) | Runs the checks you declare and keeps proof. A second agent reviews the change; sykli lands and deploys only what is proven. |
| [**ohjaa**](https://github.com/false-systems/ohjaa) | Holds what your agents are told: decisions, lessons, facts. Anyone can propose; a person decides. |
| [**vessa**](https://github.com/false-systems/vessa) | Counts what your agents used, from the records they leave on disk. Numbers only, never prices; shared with your team through git. |

They work with Claude Code, Codex, pi and opencode, on macOS and Linux. sykli
and vessa also run on Windows; toimija and ohjaa run there under WSL.

**Start with [Your first loop](https://github.com/false-systems/toimija/blob/main/docs/first-loop.md)**:
one change, through all four tools.

## What we hold to

- **Independent.** The witness sits outside the agent. An agent never judges
  its own change, and its own account is not the record.
- **Honest.** Partial stays visibly partial. What could not be read is unknown,
  never zero.
- **Portable.** Your work, rules and records belong to you, not to an agent
  vendor or to us.
- **Durable.** The machine was never the work. The work outlives the laptop,
  the worker and the session that started it.

## Also open

Not everything here is part of a product. Some of it solves a problem cleanly
enough to stand alone, and is published for that reason.

- [jälki](https://github.com/false-systems/jalki): ask the Linux kernel what went wrong, with eBPF probes.
- [syvä](https://github.com/false-systems/syva): node-local eBPF enforcement that isolates workload zones. Experimental.
- [rauta](https://github.com/false-systems/rauta): a Kubernetes API gateway in Rust.
- [false-agent-protocol](https://github.com/false-systems/false-agent-protocol): versioned contracts between the tools.

## Status

Early. Habitat is in early access: [request access](mailto:yair@false-systems.com?subject=Habitat%20access).
Interfaces change. Ask before you build on anything here; the four
tools for coding agents are the most settled.

<sub>False Systems · three founders in Berlin and Helsinki · computing as craft</sub>
