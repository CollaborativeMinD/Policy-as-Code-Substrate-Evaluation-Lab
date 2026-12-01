# Substrate Lab · Policy-as-Code

## Mission traversal

| Step | Repository | Handoff question and record |
| --- | --- | --- |
| 1 | [Mission Requirements](https://github.com/CollaborativeMinD/HMT-Mission-Requirements) | For requirement **x** and inputs **u**, declare expected effect **y**, evidence gate **e**, and falsifier. |
| 2 | [Architecture Platform](https://github.com/CollaborativeMinD/Policy-as-Code-Architecture-Platform) | Select and verify patterns that can produce **y**; carry selection, ZIP and receipt. |
| 3 | [Substrate Lab](https://github.com/CollaborativeMinD/Policy-as-Code-Substrate-Evaluation-Lab) | Admit scenario and record execution status, modeled substrate effect and fidelity. |
| 4 | [Governed Models](https://github.com/CollaborativeMinD/Policy-as-Code-Governed-Model-Families) | Run the admitted model/task; carry revision, inputs, result and receipt. |
| 5 | [Mission Assurance](https://github.com/CollaborativeMinD/HMT-Mission-Assurance) | Compare assembled effects and witnesses with **x**; record disposition and every finding. |
| 6 | [Reverse Root Cause Analysis](https://github.com/CollaborativeMinD/HMT-Reverse-Root-Cause-Analysis) | On a demonstrated contradiction, test causes, repair and regress; return to assurance. |

Admit the exact scenario digest and carry both execution status and modeled disposition forward. Use the [traversal guide](https://github.com/CollaborativeMinD/HMT-Mission-Requirements/blob/main/docs/mission-traversal.md) and [handoff schema](https://github.com/CollaborativeMinD/HMT-Mission-Requirements/blob/main/docs/mission-handoff-v1.schema.json) to index native receipts. The handoff links `x + u -> y -> e` across stages. Holds and gaps stay visible; a modeled or local effect is not a deployed effect. A clean scoped assurance review ends the run; a witnessed contradiction enters RRCA and returns for review.


Choose the substrate. Declare the observations and disturbance in TOML. Admit the exact document, evaluate it, and keep the receipt.

The command line and notebook share one runtime. Both consume the same admitted TOML. The runtime resolves the v2.0.0 kernel, validates units and physical bounds, checks the active policy, and records the model effect in SQLite. Python 3.11 or later supplies everything needed for admission and evaluation.

## First run

From this directory, review `policies/pi-thermal.toml`. In a local demonstration the following PowerShell commands calculate its digest and admit it. For a release, obtain the approved digest from your review or CI record.

```powershell
$policy = 'policies/pi-thermal.toml'
$digest = (Get-FileHash -Algorithm SHA256 $policy).Hash.ToLowerInvariant()
python lab.py admit $policy --sha256 $digest --state state.sqlite
python lab.py run $policy --state state.sqlite
```

The run returns `PASS` for evaluation and `POLICY_DEGRADED` for the modeled Pi. The two fields answer different questions. The first records whether the governed evaluation completed. The second describes what happened in the scenario.

For notebook use, install marimo and run `python -m marimo run notebook.py`. Choose an admitted file from `policies/` and select **Evaluate admitted policy**. The notebook uses the state database beside the launcher. Save an edited scenario as TOML and admit its new digest before evaluating it.

## Release scope

The distribution includes 20 baseline teaching configurations and five worked variations. These cover coupled traction and compute latency, complete traction loss, Pi thermal degradation, a changed Pi budget with supplied observations, and a sourced Panda torque envelope. Four entries ship with their nominal teaching fixture as their qualified scope. Their canonical identities appear in `release.json` under `reference_only`.

The byte-preserved original archive contains the research, notebooks, reference ledgers, JSON examples, and replay tools. The new surface uses a TOML notebook and CLI, with the original compose and evaluate kernels underneath. The calculations run locally and produce model receipts. The lab does not actuate hardware.

[Runbook](Runbook.md) · [Reconciliation](Reconciliation.md) · [Machine-readable results](evidence/reconciliation.json) · [Agent workflow](SKILL.md)

## Stateless MCP on the workstation

The server uses MCP 2026-07-28 over Streamable HTTP at `http://127.0.0.1:8765/mcp`. Every POST requires a bearer credential. The reader can call `scenarios.list`. The evaluator can also call `scenario.evaluate` with a scenario name, for example `{"name":"pi-thermal"}`. Policy admission stays with the trusted local launcher. An evaluation can only use the intersection of the active ledger entries and the exact scenario digests in `mcp-policy.toml`.

Install `requirements-mcp.txt` in an isolated environment and follow the [MCP workstation runbook](Runbook.md#start-the-mcp-server). The [wire witness](verify_mcp.py) checks discovery, rejection, lifecycle changes, and the complete returned receipt against the v2 reconciliation. [Workstation results](evidence/mcp-workstation.json)

## Live operator console

Use the [console guide](Console.md) to observe inventory, publish scoped TOML changes, run admitted tasks and verify their receipts.

## From policy change to release

Start with [policies/pi-thermal.toml](policies/pi-thermal.toml) for this component and [console.toml](console.toml) for terminal access. Write down the requested effect and one case that must be denied. Change the TOML first.

1. Apply the candidate to disposable state. An unknown field or unbound operation must fail admission before an effect. Keep that denial.
2. For supported behavior, continue with the existing runtime. For new behavior, implement the missing typed field and the method that enforces it. Run the same candidate again.
3. Run `python qualify.py` in the project environment. Exercise the normal entry point and the denial. Review the scenario disposition and active policy digest. Reconcile discrepancies and repeat.
4. Qualify the exact commit on local Forgejo. Review the package, image, security scan and receipt for each release target. Ship the reviewed artifacts and record their digests.
