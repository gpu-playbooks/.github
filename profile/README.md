# gpu-playbooks

Field-tested playbooks and agents for running LLM workloads on AMD Instinct GPUs.

These are working runbooks, not marketing docs — every playbook here records a setup that was
actually brought up on real hardware, including the version pins and the things that broke.

## Playbooks

| Playbook | What it covers | Status |
| --- | --- | --- |
| [`playbooks`](https://github.com/gpu-playbooks/playbooks) | The monorepo — all runbooks and shared setup | Active |

## Roadmap

- **vLLM on MI300X** — single-node serving bring-up, ROCm version pinning, throughput notes
- **SkyPilot vcluster failover** — multi-vcluster failover on 8×MI300X
- **OpenClaw + local vLLM** — wiring a local OpenAI-compatible endpoint into OpenClaw

## Conventions

Each playbook states the exact hardware, ROCm version, and driver it was validated on.
If a step is inferred rather than run, it says so. Shared setup lives in `playbooks/common/`
so version pins are fixed in one place.

---

## Disclaimer

**This project is not affiliated with, endorsed by, or sponsored by Advanced Micro Devices, Inc. (AMD).**

It is an independent, community-maintained collection of documentation. "AMD", "Instinct",
"ROCm", and "MI300X" are trademarks of Advanced Micro Devices, Inc., referenced here solely to
identify the hardware and software these playbooks target.

Nothing here is official AMD documentation. For authoritative guidance, see
[AMD's ROCm documentation](https://rocm.docs.amd.com/).

Everything in this organization is provided as-is, without warranty of any kind. These playbooks
touch driver installs, kernel modules, and cluster orchestration — review any command before you
run it against hardware you care about.
