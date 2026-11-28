# Welcome to the hami-media wiki

**hami-media is a self-hosted WebRTC SFU: publishers send video to the
server, the server forwards it to viewers, and every capacity claim it
makes is measured, pre-registered, and reproducible from the repo.**

One binary. No cloud service. No account. No Redis.

---

## What this wiki is for

The [README](https://github.com/kn33r0s3/hami-media/blob/main/README.md)
tells you *what* hami-media is. This wiki tells you *how to run,
operate, and verify it* — plus the honest state of what does and does
not work today.

Every page here is expected to stay in sync with the source. If you
find drift — a flag that no longer exists, a number that no longer
matches, a step that no longer works — please open an issue. The
project has a strong measurement discipline; the wiki should match it.

---

## Current status (be honest about it)

| Capability | State |
|---|---|
| Local pair mode (`-mode pair`) | **Working** |
| Local SFU (`-mode sfu-single`) | **Working** |
| TURN server (static auth) | **Working** |
| TURN server (REST auth, short-lived credentials) | **Working in code, local tests pass** |
| Browser tokens carrying TURN REST credentials | **Working in code, local tests pass** |
| `serve` mode with public ICE candidates | **Working in code, local tests pass** |
| **Remote viewer receiving media end-to-end** | **Not verified yet** — this is the open gap |
| Capacity measurement on the reference host | **Blocked by swap preflight gate** |
| Client SDKs | **None yet** — the browser SDK is experimental |

The single most important line above: **remote viewers over the public
internet are not yet verified.** Until they are, treat `serve` as a
local development tool, not a production deployment.

---

## Where to start

**If you just want to see it work:**
→ [Quickstart: pair mode](Quickstart-Pair-Mode)
  Build the binary, run one publisher and one viewer on your own
  machine, watch a frame arrive. ~5 minutes.

**If you want to run a small stream for yourself:**
→ [Running sfu-single locally](Running-SFU-Single)
  One room, multiple viewers, loopback-only. Good for a demo, not for
  remote viewers.

**If you want to deploy on a server:**
→ [Deploying with TURN](Deploying-With-TURN)
  **Warning: see "Current status" above. Remote serving is not yet
  verified. Do not point real users at this until the G2 gap closes.**

**If you want to understand the architecture:**
→ [Architecture overview](Architecture)
  How the modes fit together, what the capacity detector does, why
  there is no Redis.

**If you want to verify the numbers yourself:**
→ [Measurement and capacity](Measurement-and-Capacity)
  How to reproduce the published numbers on your own hardware, and
  what each number means.

---

## Wiki contents (planned)

### Getting started
- [Quickstart: pair mode](Quickstart-Pair-Mode)
- [Building from source](Building-From-Source)
- [Configuration reference](Configuration-Reference)

### Operating
- [Modes and what they do](Modes)
- [The capacity detector](Capacity-Detector)
- [Host safety gates](Host-Safety-Gates)
- [TURN: static vs REST auth](TURN-Authentication)
- [Deploying with TURN](Deploying-With-TURN) — *read the warning*
- [systemd deployment](systemd-Deployment) — *checked-in units are localhost-only*

### Understanding
- [Architecture overview](Architecture)
- [Why one room per process](One-Room-Per-Process)
- [Why no Redis](Why-No-Redis)
- [What the browser SDK does today](Browser-SDK)

### Measuring
- [Measurement and capacity](Measurement-and-Capacity)
- [Reproducing the published numbers](Reproducing-Numbers)
- [Reading test evidence](Reading-Test-Evidence)
- [Comparison with LiveKit OSS](Comparison-LiveKit-OSS)

### Contributing
- [Building and testing](Building-and-Testing)
- [Test harness overview](Test-Harness)
- [Change log discipline](Change-Log-Discipline)
- [Approval register](Approval-Register)

---

## What hami-media is not

To save you time if you're evaluating alternatives:

- **Not a LiveKit replacement.** No SDK matrix, no Agents, no Egress,
  no SIP, no Ingress. If you need those, use LiveKit.
- **Not a cloud service.** No account, no control plane, no billing.
  You run it, you own it.
- **Not multi-room at scale.** One room per process. Adding nodes
  adds rooms, not room size.
- **Not production-verified for remote viewers yet.** See the status
  table above.

What it *is* trying to be: **the best single-binary answer for
"one broadcast room, many viewers, on one host, with capacity you can
prove."** That is the whole thesis. See
[Comparison with LiveKit OSS](Comparison-LiveKit-OSS) for the honest
side-by-side.

---

## Documentation map

The wiki does not duplicate the repo docs. The repo docs are the
source of truth; the wiki explains and connects them.

| Topic | Repo doc | Wiki page |
|---|---|---|
| Setup | `docs/setup.md` | [Building from source](Building-From-Source) |
| Configuration | `docs/configuration.md` | [Configuration reference](Configuration-Reference) |
| Capacity | `docs/capacity.md` | [Measurement and capacity](Measurement-and-Capacity) |
| TURN | `docs/turn.md`, `docs/auth-turn.md` | [TURN authentication](TURN-Authentication) |
| Operator guide | `docs/operator.md` | [Operating](Operating) |
| Known limits | `docs/known-limitations.md` | *(see "What hami-media is not")* |
| Troubleshooting | `docs/troubleshooting.md` | [Troubleshooting](Troubleshooting) |
| Architecture | `docs/architecture.md` | [Architecture overview](Architecture) |

If a wiki page and a repo doc disagree, **the repo doc wins** and the
wiki page is wrong. Open an issue.

---

## How the project works

hami-media is built on a small number of hard rules. They exist
because they keep the code honest:

- **Never break what already works.** Fix and stabilize the existing
  surface before adding anything.
- **Maintain before expand.** New features follow demonstrated need,
  not enthusiasm.
- **Small, controlled maintenance.** One change at a time, each
  justified by a specific failure or a specific test.
- **Every number is reproducible.** If a capacity claim cannot be
  re-run from the repo, it is not a claim.

See [Change log discipline](Change-Log-Discipline) and
[Approval register](Approval-Register) for how this is enforced.

---

## Where to get help

- **Bugs, feature requests, questions:**
  [open an issue](https://github.com/kn33r0s3/hami-media/issues)
- **Security issues:** see [`SECURITY.md`](https://github.com/kn33r0s3/hami-media/blob/main/SECURITY.md)
- **Commercial or sensitive matters:** use the contact in `SECURITY.md`

There is no chat, no Discord, no Slack. Issues are the channel.

---

## License

Apache 2.0. Use it, fork it, ship it, including commercially. Keep the
license file with it. See [`LICENSE`](https://github.com/kn33r0s3/hami-media/blob/main/LICENSE).

---

*This wiki is maintained alongside the code. If a page is out of date,
that is a bug — please report it as one.*