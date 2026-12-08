# Your AI Agent Needs Engineering, Too

*How I adapted a general-purpose coding agent for SRE and infrastructure incident investigation.*

Engineering your AI agent is becoming part of your job as an engineer.

Over the past few weeks, I've been adapting [Pi](https://github.com/earendil-works/pi), a general-purpose coding agent, to my daily work as a site reliability engineer (SRE). I approach its development much as I would any other software or infrastructure project.

I analyze its execution history, identify inefficiencies, refactor repetitive operations, build reusable tools, and measure the results.

## The results

I analyzed 119 recorded sessions to see how the agent's behavior changed as I refined it:

| What improved | Before | After | Improvement |
|---|---:|---:|---:|
| Typical tool-response size | 6,717 chars | 2,069 chars | **69.2% smaller** |
| Typical peak prompt size | 60,872 tokens | 36,002 tokens | **40.9% smaller** |
| Largest recorded prompt | 250,748 tokens | 111,783 tokens | **55.4% smaller** |

*Typical values represent medians across sessions, using each session's average tool-response size or peak prompt size. See the technical appendix for sample sizes and methodology.*

At the same time, my operational policy grew by approximately 36%.

Even as I added more operational instructions, prompts and tool responses became substantially smaller.

The way it composed commands also changed:

- References to reusable helper scripts increased from 0.1% to 24.2% of Bash and Code Mode calls.
- Calls containing inline Python decreased from 36.9% to 22.3%.

Rather than asking the model to figure out the same operation over and over, I increasingly give it a tool built for the job.

These are observational results from my working environment, not a controlled benchmark.

Whether you work in infrastructure, security, or software development, the default agent is just a starting point.

The engineering principles haven't changed. I now apply them to the agent itself.

---

## Why I started

My goal was straightforward: give the agent a Jira ticket URL and let it investigate the underlying infrastructure problem with as little human intervention as possible.

A coding agent already knows how to execute commands, analyze logs, read files, interact with APIs, and write scripts. What it doesn't have is my operational context. When investigating an infrastructure alert, it needs to identify the affected environment, understand the alerting rule, consult the appropriate runbook, collect evidence, and determine whether an intervention is necessary.

A technically correct command executed against the wrong Kubernetes cluster is still a mistake.

I didn't need to train another model or fork Pi. I needed to engineer the environment in which the model operates.

## Learning from the agent's own history

One of the most useful things I did was ask Pi to analyze its own execution history. The initial review covered 47 recorded sessions, approximately 20.9 MB of JSONL data. I wanted to find out which operations the agent repeated, which tool responses were unnecessarily large, and where execution errors occurred.

I already had a reasonably complete Linux toolchain, including `kubectl`, `oc`, `velero`, `helm`, `argocd`, `jq`, `yq`, `ripgrep`, and Python. The review showed that I didn't need many more packages. I needed better interfaces for the tools I already had.

For example, the agent repeatedly had to establish the correct Kubernetes context because each non-interactive shell started without the required environment. I introduced `kctx.py` to make context resolution a reusable operation.

Other helpers followed:

- `check-alert.py` for alert verification.
- `inventory-cluster.py` for infrastructure inventory.
- `ticket-cache.py` for persistent investigation state.
- `runbook-cache.py` for validating and maintaining cached operational documentation.

The runbook cache handles schema validation, content hashes, version history, and atomic file updates. These are ordinary software engineering problems. I see little benefit in asking a language model to solve them repeatedly.

Whenever I can express an operational invariant in code, I'd rather do that than add another paragraph to `AGENTS.md`.

## Engineering the agent

I currently run Pi 1.8.0 on [NixOS](https://nixos.org/) under WSL, using the Nixpkgs package with a version override. NixOS provides a declarative foundation for the agent configuration, runtime dependencies, and local toolchain.

The architecture combines operational policies, specialized knowledge, deterministic tools, and persistent investigation state.

```
                  Pi Agent
                      |
              Operational Policy
                      |
             Skills and References
                      |
            Investigation Workflow
              /               \
        Local CLI          MCP / Code Mode
          Tools
              \               /
           Infrastructure and APIs
                      |
             Local Evidence Store
```

The global `AGENTS.md` defines how investigations should proceed, how evidence should be handled, and when human approval is required.

Skills provide domain-specific knowledge. Investigating an OpenSearch issue calls for different procedures than investigating a failed Velero backup or a Kubernetes RBAC issue. Rather than loading every procedure into the initial context, the agent retrieves the relevant material as the investigation progresses.

Ticket information and collected evidence are stored locally, so the agent can retrieve earlier findings in subsequent sessions without repeating the entire investigation. Before making consequential changes, the agent must recheck facts that may have changed and verify that cached runbooks are up to date.

## Reduce noise before it reaches the model

Infrastructure tools are particularly good at producing large amounts of data. If I only need to know which pods are not ready, why return the complete JSON representation of every pod to the model?

A focused query might look like this:

```bash
kubectl get pods -n example -o json |
  jq -r '.items[]
    | select(
        ([.status.conditions[]?
          | select(.type == "Ready" and .status == "True")]
          | length) == 0
      )
    | .metadata.name'
```

This example returns only the names of pods that don't have a `Ready` condition set to `True`, rather than their full JSON representations.

The same principle applies to Jira responses, monitoring queries, application logs, and operational documentation.

My current configuration uses Pi's built-in [Code Mode](https://github.com/earendil-works/pi/blob/v1.8.0/packages/codemode/README.md) to interact with [MCP](https://modelcontextprotocol.io/) tools. It executes model-generated JavaScript in a QuickJS sandbox compiled to WebAssembly. Intermediate tool results can be processed programmatically before selected information is returned to the model.

However, Code Mode does not automatically make tool outputs smaller.

In my session history, approximately 95% of the original token volume associated with truncated tool results came from Code Mode. That is where oversized outputs were concentrated in my environment, not evidence that Code Mode is inherently less efficient.

The output still needs to be engineered.

## CLI or MCP?

I also experimented with replacing Jira MCP operations with local CLI tools.

The CLI showed lower reported total token counts and less variation in those counts, but required more fresh input tokens and was slower. Given those trade-offs and the limitations of the 45-run benchmark, I found no compelling reason to replace the existing integration.

I kept Jira MCP.

My agent uses both approaches. Local scripts are particularly useful when I need a predictable output format, a specific capability, or an operational constraint enforced in code.

The detailed benchmark is included in the methodology section below.

## Autonomous investigation, controlled execution

I don't want to approve every diagnostic command. I also don't want an agent making arbitrary changes to infrastructure.

I defined three operational risk categories:

- **R1:** Investigation and narrowly scoped, predefined operations.
- **R2:** Infrastructure changes requiring explicit approval.
- **R3:** Ticket closure requiring separate approval, with a narrowly defined exception for validated recovery.

The agent can collect evidence, evaluate hypotheses, and identify possible remediation paths autonomously. Before a consequential infrastructure change, it should explain what it plans to change, why, what impact it expects, and how it will verify recovery.

Some constraints are implemented in deterministic tools, but the broader operational policy still relies heavily on instructions.

An instruction telling an agent not to execute a command is not equivalent to preventing that command from being executed.

For infrastructure operations, that distinction is fundamental.

## A real investigation

In one investigation involving [Velero](https://velero.io/), the agent encountered repeated backup failures during multipart uploads to object storage. The initial hypothesis was a transient transport failure.

Further investigation revealed that separate backup attempts had failed at the same multipart upload stage, with an HTTP/2 `PROTOCOL_ERROR`. That evidence weakened the initial explanation, and the agent revised its hypothesis.

After additional investigation and human approval, a recovery procedure was executed. A subsequent backup completed without errors, and the monitoring state was checked again. We confirmed the failure pattern and verified recovery, but the underlying cause of the transport failure remained unknown.

The agent also made mistakes.

At one point, it generated TypeScript syntax inside a JavaScript execution environment:

```javascript
result as any
```

Another tool call used the wrong parameter name and required a retry. The agent recovered from these errors, but they exposed weaknesses in tool discovery, documentation, and execution contracts. Those are problems I can address in the next iteration.

## What's next

I've spent years adapting my tools to the way I work. I see no reason to treat AI agents differently.

My next step is to move more operational safeguards from instructions into code, particularly for changes to infrastructure and sensitive data handling. The agent's execution history will continue to guide those decisions.

---

## Technical appendix: methodology and limitations

Here's how I collected the measurements, designed the experiments, and tested the implementation.

### 1. Session analysis

Following the initial review of 47 sessions, I conducted a broader analysis covering 119 recorded sessions. I extracted recorded API usage and tool-result payload sizes from the JSONL session history.

| Metric | Before | After |
|---|---:|---:|
| Sessions in prompt comparison | 65 | 54 |
| Sessions in tool-result comparison | 45 | 42 |
| Median per-session mean tool-result size | 6,717 chars | 2,069 chars |
| Median peak prompt size | 60,872 tokens | 36,002 tokens |
| Maximum observed prompt size | 250,748 tokens | 111,783 tokens |

I used December 3, 2026, as the cutoff for the main before-and-after comparison. The payload comparison uses narrower observation windows around that boundary. Mean tool-result size was calculated for each session, and the median of those session-level values was used for comparison.

Peak prompt size was calculated using the recorded token usage for each assistant turn:

```python
ctx = input + cacheRead + cacheWrite
```

The maximum value across assistant turns represents the session's peak prompt size. Output and reasoning tokens are excluded. This measures reported request input rather than independently verified context-window occupancy.

Eight sessions with zero recorded usage were retained in the dataset. The effect of excluding them was not evaluated.

The analysis includes four model configurations. Workloads, tools, output filtering, and agent configuration evolved simultaneously. The results are observational and do not isolate the contribution of individual optimizations.

### 2. Toolchain adoption

The comparison covers 1,214 Bash and Code Mode calls before the main introduction of the helpers and 3,263 afterward.

| Tool-call argument patterns | Before | After |
|---|---:|---:|
| Inline Python | 36.9% | 22.3% |
| References to helper scripts | 0.1% | 24.2% |

Categories were identified through pattern matching on tool-call arguments and are not mutually exclusive. These measurements describe changes in command composition rather than verified script execution or command correctness.

### 3. CLI versus MCP benchmark

The experiment used five Jira tasks, three approaches, and three execution orders, for a total of 45 runs against identical frozen fixtures. All runs used the same model configuration with medium reasoning effort.

The three approaches were:

- **Raw MCP:** conventional Jira MCP access.
- **MCP with intended field projection:** an attempt to restrict the fields returned by MCP.
- **CLI:** a local command-line implementation for Jira operations.

| Metric | Raw MCP | MCP (intended field projection) | CLI |
|---|---:|---:|---:|
| Median reported fresh input tokens | 430 | 554 | 624 |
| Median reported total tokens | 4,872 | 6,367 | 2,374 |
| Reported total-token IQR | 6,793 | 6,590 | 645 |
| Runs passing validation | 15/15 | 12/15 | 15/15 |

Fresh input tokens represent newly processed input, excluding cached input. Reported total tokens include cached input. The interquartile range (IQR) describes the spread of the middle 50% of measurements.

Compared with raw MCP, the CLI showed approximately 51% fewer reported total tokens and substantially lower variability. However, it required more fresh input tokens and was approximately 24% slower: a median of 10.24 seconds compared with 8.26 seconds for raw MCP.

The primary metric, input plus cache-write tokens, was defined before execution. Cache writes were zero across all 45 runs. The measurement harness extracted usage from the final `turn_end` event rather than independently accumulating usage across every turn.

Much of the variation in reported total tokens for the MCP approaches was associated with differences in cache reads.

The three validation failures in the intended field-projection approach involved formatting or response structure. One answer was factually correct but rejected by the validator. The harness did not establish a reliable distinction between the two MCP approaches, and the evidence does not demonstrate that field projection caused those failures.

An earlier benchmark iteration was also invalidated after duplicated measurements and a missing test result were discovered.

The experiment therefore does not establish that either CLI or MCP is inherently more efficient, nor does it demonstrate verified cumulative token savings.

### 4. Testing the agent's infrastructure

The current implementation includes 166 offline Python test cases across two suites of 149 and 17 tests, covering operational helpers and policy documentation. The tests run using `unittest` without requiring access to production infrastructure.

During a review, I found that 53 tests in the larger suite simply checked whether particular instructions existed in Markdown files. Those tests help detect accidental changes to policy documents, but they do not prove that the agent follows the instructions.

I would rather have a deterministic helper with a well-tested input/output contract than dozens of tests confirming that my prompt contains the right words.

Behavioral evaluation and mechanical enforcement remain separate engineering problems.

### 5. What remains unmeasured

Smaller prompts and tool outputs are useful engineering indicators, but they don't establish equivalent reductions in cumulative token consumption or cost. Diagnostic accuracy, command correctness, incident resolution time, and policy compliance require separate evaluation.

The architecture and its measurements are still evolving.
