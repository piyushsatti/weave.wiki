# Foundry holds no plugins

> **Status:** accepted 2026-08-09, decided by Pi · **Built:** yes · Supersedes the monorepo shape recorded in the superseded decision noted in [Decisions](Decisions)

## The decision

Foundry holds two things: the starting shape of a plugin repository, and the tooling that turns a plugin repository into a shippable folder. Every plugin lives in its own repository, with its own version and its own releases. A plugin declares the oldest Foundry it works with and takes all of Foundry or none of it.

## Why

The previous shape was one repository with an internal shared `library/`, and it recorded its own cost: a shared capability change required bumping every consumer, manually, to be automated later. Automating it needs three things a monorepo cannot express: a per-plugin version, a per-plugin declaration of what it consumes, and a release boundary to pin against.

The test for whether anything belongs in Foundry: **would somebody building a completely unrelated plugin need this?** If no, it is not Foundry.

Half of the old propagation model died with the monorepo. Foundry cannot notify anyone, because it cannot enumerate the strangers who use it. It publishes a release, consumers watch and upgrade when they choose, and propagation is pull with no push in front of it.

## What it forecloses

| No longer possible | Because |
|---|---|
| A user's machine resolving anything, or two installed plugins conflicting there | Resolution happens once, in the plugin's own CI, and one self-contained folder ships |
| A build landing on a Foundry version nobody asked for | The build takes the newest version something in the tree actually asked for, and never anything newer |
| A breaking change reaching a plugin with no signal | Only a change to the first number means a break, and the build stops rather than crossing one |
| Two plugin repositories drifting into incompatible subsets of Foundry | A plugin takes all of Foundry or none of it |
| A pin quietly meaning something different next week | Pins are exact fingerprints, and a moving name is refused outright |
| Fixing the build tool in one repository and not the others | The build tool is fetched from a Foundry release, never copied |
| Foundry knowing, or being able to learn, who its consumers are | Nothing in the build reaches out of the repository it runs in |

## Consequences

- **Foundry's version number is a public promise to people who never announced themselves.** A careless second-number bump that actually breaks a consumer destroys the only break signal there is, silently.
- Sharing between plugins stops being Foundry's business. Two parties who want to share code make their own repository and point at it with a pin.
- A plugin with dependents that ships a new build forces those dependents to update their pin. Nobody is told. They find out when they next build.
- **One file is genuinely copied**, because the build tool cannot fetch itself. A bootstrap stub reads the `foundry:` line, shallow-clones that tag, and hands off to the build tool inside it. It is the only file ever re-copied by hand across repositories, so it has to stay small enough never to change.
- A plugin may sit on an old Foundry version indefinitely. Foundry cannot run a plugin's tests, so only that plugin can approve its own upgrade.
