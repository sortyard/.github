<p align="center">
  <img src="https://raw.githubusercontent.com/sortyard/.github/main/assets/sortyard-horizontal-on-dark.svg" alt="Sortyard" width="420">
</p>

# Sortyard

**An open-source delivery harness that runs software work through AI agents, unattended, to a
standard you can audit.**

You hand Sortyard an item: a spec for one change to one repository. It admits the item to a lane,
runs an agent in an isolated Kubernetes Job to build the change, runs a second agent to review it,
runs fix rounds until the review and CI are satisfied, and merges the pull request. Every step is
a recorded state transition, every Job's log and result is kept, and every credential use is
sealed evidence.

### What runs today

- **It runs its own backlog.** Sortyard builds itself: items in its own tracker, from admitted to
  merged, with no hand action per merge.
- **Self-hosted.** One Helm chart on any conformant Kubernetes. You hold your own credentials,
  tokens and audit records. The project ships no hosted service.
- **One door.** The API is the only interface; the console is served at `/console/` with built-in
  views for the item timeline, eval runs, the decision log, and Settings → Access. Notifications
  go over SMTP.
- **Public images.** `ghcr.io/sortyard/sortyard` and `-replica-worker` pull with no credential.

### Try it in one command

`replica/replica.sh up` boots the whole system on a throwaway kind cluster and drives items to
merged against a fake GitHub, in about five minutes.

### Start here

- **[sortyard/sortyard](https://github.com/sortyard/sortyard)** — the code: API, kernel, console,
  Helm chart. Start with its `README.md` and `AGENTS.md`.
- **[CONTRIBUTING](https://github.com/sortyard/sortyard/blob/main/CONTRIBUTING.md)** — how to
  contribute, and the issues labelled `good first issue`.
- **[Discussions](https://github.com/orgs/sortyard/discussions)** — proposals and questions.

### Built in the open

Sortyard is developed with its own machinery, in public. Contributions from people and their
agents are welcome: a contribution is an item like any other, verified behind the gate, never
trusted on arrival.

**Licence:** Apache-2.0. Maintained by Joe Graham. The name and marks are the project's; forks are
welcome, rename a fork rather than ship it as Sortyard.
