# Operator runbook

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


1. Copy the closest file in `policies/`. Give a new experiment a distinct name. For a revision of an active name, increase its generation.
2. Declare all parameters and observations. Each parameter inherits its value and provenance from the pinned catalog unless its name appears in `overrides`. To change one, declare its value and add its name to that list. The original contract validates the override. For a source injection, give the source reference and payload together. A payload and a manual override cannot own the same field.
3. Choose `teaching-fixture` for exact v2.0.0 example observations. Choose `operator-supplied` for explicit experimental inputs. Supply units when using the original value/unit representation. Each disturbance declares its target, severity, onset, rise, end, and recovery. Use `end_s = "open"` for an open-ended disturbance.
4. Review the candidate and retain its SHA-256 independently. Use the README commands to admit and run. Admission evaluates the analytical candidate before replacing active state. A denial exits with code 2. An unchanged admitted file can run repeatedly. A superseded file requires a new higher-generation admission.
5. Keep the resulting receipt digest with the experiment. SQLite stores admitted TOML bytes by digest and effect receipts by digest. A transaction checks the active revision and commits the receipt. Identical runs share a receipt. Protect the runtime installation and ledger with host permissions. A local hash alone supplies no user authentication.

To reproduce release qualification, use a fresh Python 3.13 environment. Install `requirements-verification.txt` and run `python qualify.py`. The verifier extracts the original archive in a temporary directory, replays its reference gates, invokes the governed CLI in new processes, and compares complete configurations and effect receipts. See `Reconciliation.md` for the comparison scope.

## Start the MCP server

Use Python 3.13 in an isolated environment. Install `requirements-mcp.txt`. Admit the desired TOML documents with `lab.py admit` and the reviewed scenario hashes. The server opens this same ledger on each call.

Create a credentials directory restricted to the workstation account that operates the server. Each role needs a separate randomly generated token. For an initial local demonstration in a private workspace:

```powershell
python -c "from pathlib import Path; import secrets; p=Path('local-credentials'); p.mkdir(mode=0o700); [(p/(r+'.token')).write_text(secrets.token_urlsafe(32)) for r in ('reader','evaluator')]"
$digest = (Get-FileHash -Algorithm SHA256 mcp-policy.toml).Hash.ToLowerInvariant()
python lab_mcp.py --policy mcp-policy.toml --sha256 $digest --state state.sqlite --credentials local-credentials
```

Use an independently approved transport digest for a deployment. Windows inherits the containing directory's ACL. Keep tokens out of client logs and version control. Configure the client for Streamable HTTP and supply the selected role token through its Authorization bearer header. An official Python client example is in `verify_mcp.py`.

The tool result contains the original effect and durable receipt digest. A repeated evaluation of identical bytes reuses the same receipt. After a higher generation is admitted, the old transport pin stops matching. Update the relevant scenario digest in the transport TOML and restart with the newly approved transport digest. Credential rotation takes effect on the next request. Changing the transport port also changes its digest.

Run `python verify_mcp.py` to regenerate `evidence/mcp-workstation.json` against a disposable local server, isolated SQLite ledger and temporary role credentials. The witness uses an ephemeral port. Run `python qualify.py` with the verification dependencies to reproduce the separate v2.0.0 reconciliation.

## Live operator console

Use the [console guide](Console.md) to observe inventory, publish scoped TOML changes, run admitted tasks and verify their receipts.

## From policy change to release

Start with [policies/pi-thermal.toml](policies/pi-thermal.toml) for this component and [console.toml](console.toml) for terminal access. Write down the requested effect and one case that must be denied. Change the TOML first.

1. Apply the candidate to disposable state. An unknown field or unbound operation must fail admission before an effect. Keep that denial.
2. For supported behavior, continue with the existing runtime. For new behavior, implement the missing typed field and the method that enforces it. Run the same candidate again.
3. Run `python qualify.py` in the project environment. Exercise the normal entry point and the denial. Review the scenario disposition and active policy digest. Reconcile discrepancies and repeat.
4. Qualify the exact commit on local Forgejo. Review the package, image, security scan and receipt for each release target. Ship the reviewed artifacts and record their digests.

The version 2 `[runtime]` table in `console.toml` sets request size, concurrency and client deadlines. Version 1 files inherit the shipped budget. Reissue them as version 2 to pin these choices in the admitted document.

Set the SQLite contention deadline in [lab_runtime.toml](lab_runtime.toml). Scenario TOML controls the analytical evaluation. The signed-off v2.0.0 kernel and worked baselines remain the reference for comparison.

## Build and ship this revision

Review [release/policy.toml](release/policy.toml) and the hash-locked dependency closure. Local Forgejo builds the Linux wheel, source distribution and exact-source ZIP. On the trusted Windows workstation set `PAC_CHECKOUT` to the clean checkout, `PAC_OUTPUT` to a fresh release directory, `PAC_BUILD_PYTHON` to a Python 3.13 environment with `release/build.lock`, and `PAC_SCANNER` to the pinned Trivy executable. Run this from the checkout.

```powershell
forgejo-runner exec --workflows release/workstation.yml --job workstation --image=-self-hosted --detect-event --env "PAC_CHECKOUT=$env:PAC_CHECKOUT" --env "PAC_OUTPUT=$env:PAC_OUTPUT" --env "PAC_BUILD_PYTHON=$env:PAC_BUILD_PYTHON" --env "PAC_SCANNER=$env:PAC_SCANNER"
```

The job builds and reinstalls the Windows wheel, checks the target machine and UID, exercises the native console effect in hardened Compose, scans the image, exports it and checks the restored image ID. For a package installation, install the release lock followed by the wheel with `--no-deps`. Use the command named by the release policy with `unpack NEW_DIRECTORY` to install the exact component tree. Follow its native runbook from there.

For a container installation, load the matching `.image.tar.gz` and use its accompanying `compose.json`. Provision the service's credential directory with `docker compose -f compose.json run --rm console credentials /state/credentials`. Apply the component's native setup before starting the console. The server binds loopback inside its own network namespace. Supply upstream files as read-only mounts and place a dependent local service or client in that same namespace. Review the policy digest, package hashes, image identity, scan report and effect before promoting the revision.
