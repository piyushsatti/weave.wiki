# Foundry holds no plugins

What Foundry holds, and what it refuses to hold, is settled here.

> **Status:** accepted 2026-08-09, decided by Pi · **Built:** yes · Supersedes the monorepo shape recorded in the superseded decision noted in [Decisions](Decisions)

## The decision

Foundry holds two things: the starting shape of a plugin repository, and the tooling that turns a plugin repository into a shippable folder. Every plugin lives in its own repository, with its own version and its own releases. A plugin declares the oldest Foundry it works with and takes all of Foundry or none of it.

## Why

The previous shape was one repository with an internal shared `library/`, and it recorded its own cost: a shared capability change required bumping every consumer, manually, to be automated later. Automating it needs three things a monorepo cannot express: a per-plugin version, a per-plugin declaration of what it consumes, and a release boundary to pin against.

The test for whether anything belongs in Foundry: **would somebody building a completely unrelated plugin need this?** If no, it is not Foundry.

Half of the old propagation model died with the monorepo. Foundry cannot notify anyone, because it cannot enumerate the strangers who use it. It publishes a release, consumers watch and upgrade when they choose, and propagation is pull with no push in front of it.

## Foundry reaches a repository two ways, and only one of them can be fixed afterwards

Which way a thing travels is decided by whether it can still be fixed once the repository exists.

| Kind | Contents | Delivery | Updating |
|---|---|---|---|
| Starting shape | Directory layout, CI workflow, the plugin `CLAUDE.md`, an empty manifest, the bootstrap stub | Copied once, when the repository is created | Rare, and only by a hand merge from Foundry |
| Build tool | `resolve.py`, `build.py`, the manifest format, and every check they enforce | Fetched on every build, from the Foundry release the manifest names | One line changes in the manifest |

**Must not:** the starting shape must not hold anything a plugin will later need a fix to, because there is no path from Foundry back into a repository that already exists.
Anything that has to reach repositories already created belongs in the build tool.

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

## Still open

These were open when the decision was accepted and are open now. The first is the sharpest, and it is a defect rather than a question: a pin and the check measure the same tree, and that tree moves the first time anybody builds inside the dependency's checkout, so a pin that was correct is refused.

| # | Open question | Who decides |
|---|---|---|
| 1 | A pin names the fingerprint of the dependency's source checkout, and `check_pins` in `resolve` compares it against a fingerprint of that same checkout, so the two never measure different trees. The checkout moves instead: `--out dist` is the command the template hands everybody, and the output directory it writes sits inside the source and so inside the fingerprint, so a dependency that has been built once refuses a pin read from that same source freshly cloned. `.foundry`, the cache the bootstrap stub writes, is exempt in `SKIP_DIRS` for exactly this reason, and an output directory cannot be, because `--out` takes any name and treating `dist` as special would be a guess about somebody else's repository. What is open is whether anything is done beyond telling people to build outside the tree, or delete the output, before reading a pin | Pi |
| 2 | `docs/migrations/` does not exist, although the build's own refusal on a first-number change already names a file inside it | Pi |
| 3 | Where the extracted plugins, the shared review skills, the manifold package and the web application land | Pi, in a later session |
| 4 | Whether a single plugin repository still publishes its built folder to a `release` branch, served by a marketplace `git-subdir` source, now that the one-repository-for-everything version of that shape is superseded | Pi |
| 5 | How a repository is created from the starting shape, including adding Foundry as a remote so the starting shape can be merged again later | Pi |
