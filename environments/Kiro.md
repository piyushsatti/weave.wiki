# Kiro reads the portable package, from a repository root, and documents no pin

Foundry already emits what Kiro installs. What Kiro will not accept is a subdirectory, and what no official page gives anybody is a pin.

> **Status:** stable · **Claims checked 2026-08-09**, two days after Kiro adopted Agent Plugins

## Verdict

- **Kiro adopted Agent Plugins two days before the survey**, so the folder Foundry already emits is what it installs. The previous format is soft-deprecated with no removal date.
- **It reads the root of a public GitHub repository.** No subdirectory route is documented.
- **No pin is documented anywhere.** Update is a manual, per-user check against the remote, and no official page exposes a pin. Nothing establishes that a pin is impossible, only that none exists, so a publisher should not count on reproducibility here.
- Its registry requires an SPDX licence string, a privacy policy link, and a support contact.
- Nothing builds at install.

## What Foundry emits for it

The `agent-plugins` folder. There is no separate Kiro emitter and there does not need to be one.

**But the folder has to be at the repository root**, which collides with a build that writes one folder per harness into subdirectories. A plugin targeting Kiro has to decide that Kiro's folder is the one that gets the root, or ship a separate artifact.

## What that folder carries

Skills and MCP servers. Kiro's own format carried three kinds; the portable one it now reads carries two.

MCP configuration is `mcp.json` at the plugin root, which matches what Foundry writes.

## What it cannot carry

Agents, commands, hooks and `allowed-tools`, on the portable path.

**What Foundry does about it:** the folder that reaches here is the `agent-plugins` target, so a plugin naming it and holding any of those four is refused, unless the manifest pre-authorised the loss under `degrade.agent-plugins.drop`, in which case the drop is printed on every build and written into that folder's lock file. See [loss policy](Loss-policy).

## How somebody installs it

The Powers panel takes a GitHub URL, a local folder, or an entry from the registry.

## The catalog

Hosted, at Kiro's own registry. **No catalog file format is documented**, so there is nothing for a repository to publish and nothing for Foundry to generate.

## What must be published, and where

The root of a public GitHub repository, or a local folder. **No subdirectory route is documented.**

For the registry specifically: an SPDX licence string, a privacy policy link, and a support contact are required.

## How a version pins

**No documented pin exists.** Update is a manual, per-user check against the remote, and no official page exposes a pin, accepts a ref, or offers a version choice at install.

**That is an absence in the documentation, not a proven impossibility**, and the survey went no further than the absence. The consequence is the same either way: a publisher shipping to Kiro cannot promise a user a given version, so nothing downstream should be built on reproducibility here.

Kiro is the only environment the survey shows with no pin anywhere in its documentation. The survey's own row claims two such environments and then describes only Kiro, so no second is named here. The nearest candidate is [Cursor](Cursor), whose pinning the survey files as an open unknown rather than a negative.

## What happens when it cannot load something

Undocumented for Kiro specifically. Agent Plugins conformance requires ignoring unsupported component types, which is what the folder Foundry emits will meet.

## Unknowns

- Whether an install can be pinned. Nothing suggests it can, and nothing rules it out either.
- What "Check for updates" actually compares.
- How a power is uninstalled. It appears in no official page.
- Whether Kiro's previous three-kind format still works, and for how long.
