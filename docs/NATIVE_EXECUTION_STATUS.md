# Native execution verification

Recorded 2026-12-16 for the AMD64 preparation work. This is infrastructure and code-verification
evidence, not a model benchmark score or a claim that the 25-task suite has completed independent
qualification.

## Host

The supplied execution host is Ubuntu 26.04.1 in LXC, with two available x86-64 CPUs, 16 GiB RAM
and approximately 57 GiB free disk before setup. Docker 29.1.3 runs with overlayfs storage and
cgroup v2. The host harness uses its pinned Python 3.12.8 in a separate virtual environment.

Mount and user namespaces worked. A Docker container on an internal network had no default route
and could not reach a public IP directly. The temporary preflight network and container were
removed. The complete production topology gate subsequently passed all 17 checks, including local DevNet
preparation, direct RPC, exact toolchain versions, the offline SDK import and blocked direct agent
egress. Its disposable containers and networks were removed through the ownership ledger.

## Local checks

The complete wired test runner passed 4,097 Python tests with eight skips and two dependency
deprecation warnings. Its Rust layer accepted four legacy references, rejected 13 legacy mutants
and compiled all ten current Rust-backed verifiers. Five further focused checks reject mutable,
zero, mismatched or unsupported native-image inputs. Eleven server-job tests cover manager-owned
execution, private records, bounded logs, unsafe names and duplicate-job refusal.

Platform and release tests confirm that the existing 6.0.0 freeze remains unchanged; explicit
platform changes alter a new freeze; role-platform mismatches fail; and missing or tampered
qualification evidence is rejected. Native release preparation checks actual daemon architecture,
qualifies candidates three times, and leaves no output release after failure.

## Images and qualification

The native agent image built successfully and passed a non-root, network-disabled check that
imports the pinned CKB SDK from a fresh workspace. The toolchain records Rust 1.95.0, Node 22.14.0,
CCC 1.12.5 and the expected RISC-V contract target. The verifier image built successfully after all
ten hidden suites compiled offline. Both images passed their real non-root toolchain checks.

The container gate retained these exact native image identities:

- Agent: `sha256:28767b57e8289294354631ea12706dcc9e9db18cf792fc1e43440c8dc9c69062`
- Verifier: `sha256:7a459c80a7aa8aeedbe5013133eb70a12db7624e798ec861b764a4848f64dfe7`

The local `suite-7.0.0` image tags identify retained build outputs; no 7.0.0 task registry has been
published or frozen. Private image records explicitly mark task qualification as pending. The two images are retained
in a 1,625,555,649-byte compressed archive with SHA-256
`98b679f859985940f6f80dc60f98310b3a76814c413f84c83db3df76b51fc148`. The archive and build logs
remain on the execution host; they contain no model results or private qualification candidates.

The current suite's private reference/alternate/mutant qualification bundle is unavailable. No
replacement suite freeze or model score has been published. Use `./bench release prepare` only
with a real private bundle; a successful image build cannot replace that qualification gate.

No paid model generation or TestNet transfer was performed during this work.

## Unattended execution

A real `server-job` inventory invocation completed under the server's system manager. A separate
SSH connection observed `Result=success`, `ExecMainStatus=0`, `RemainAfterExit=yes` and `Restart=no`,
and read the retained task-inventory log. The image archive operation also runs under a separate
manager-owned service. Neither depends on keeping the operator laptop connected.

Future benchmark jobs must use the same persistent runner or an equivalent supervised service.
Transient jobs survive SSH disconnects, not server shutdowns. Retained campaign records provide
the basis for an explicit resume after interruption.
