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

Once the `/feedback` skill decided below is built, it joins the CI workflow and the bootstrap stub as a third thing copied by hand rather than fetched. The table above does not list it yet, because it is not there today.

## Foundry holds no catalog, and the one file that looks like one is leaving

`.claude-plugin/marketplace.json` names five plugins served from this repository, in tension with the rule above that Foundry cannot learn who its consumers are. It is a frozen compatibility shim, not a catalog Foundry maintains: its entries resolve from the untouched `release` branch, so anyone who already ran `/plugin marketplace add piyushsatti/foundry` still reads it from the default branch, and deleting it or emptying its list breaks those installs today. It leaves Foundry once each of its five plugins has a repository of its own for its entry to point at, and each entry is repointed before the file itself moves to whoever owns a catalog going forward. That order of work has not started.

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
- **Two files are genuinely copied today, both for the same reason: neither can be fetched by the tool it precedes.** A bootstrap stub reads the `foundry:` line, shallow-clones that tag, and hands off to the build tool inside it, so it cannot fetch itself. The CI workflow copied into every generated repository pins `actions/checkout`, `actions/setup-python` and the Python version, and nothing can be fetched before `actions/checkout` has run, so that runner contract can never move behind Foundry's own fetch however small the rest of the workflow gets. Both are re-copied by hand across repositories rather than fetched, so both have to stay small enough to almost never change.
- **A third is decided and not yet built.** Foundry is to ship a `/feedback` skill, walking a person through filing an issue against the repository the fault actually belongs to, and every plugin is to inherit it. It joins the other two rather than being fetched, for the same reason: a shared skill reaches a plugin's own tree only by being copied into it, since Foundry is the tool a plugin declares against, not a dependency a plugin's manifest can `take` from. It differs from the other two in one way: the bootstrap stub and the CI workflow reach only a repository created after they exist, but `/feedback` also has to reach the six repositories already converted, so its delivery to those is a hand copy done once, retroactively, the same as any other change to the starting shape that predates a repository.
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
| 6 | When `.claude-plugin/marketplace.json` leaves Foundry. Repointing each entry at its own plugin's repository, then moving the file to whoever owns a catalog going forward, is blocked on those six repositories existing, and none has started | Pi |
