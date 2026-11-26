# Operating the unaware software factory

Give Codex or Claude Code an engineering objective and examples of what “correct” means. The host plans the work, the local runtime coordinates workers, and verification produces evidence tied to a candidate. You can inspect the candidate before deciding what goes into your branch.

![Engineering work moves from an objective through execution and independent verification to a reviewable Git candidate.](https://raw.githubusercontent.com/mikegorelikoff/unaware/1bfc6179158cc011af232edb7c3e85561c770a02/assets/factory-architecture.png)

**First visit?** Start with [Your first run](https://github.com/mikegorelikoff/unaware/wiki/getting-started). It takes you from the installer to inspecting a real Python file.

| What are you trying to do? | Open this page |
| --- | --- |
| Give the factory work in a browser and watch its agents | [Operator workspace](https://github.com/mikegorelikoff/unaware/wiki/operator-workspace) |
| Investigate task execution, filters, charts and cost coverage | [Read factory analytics](https://github.com/mikegorelikoff/unaware/wiki/factory-analytics) |
| Understand who does the planning, execution and verification | [How the factory works](https://github.com/mikegorelikoff/unaware/wiki/how-it-works) |
| Install for yourself or your team and confirm the host sees it | [Installation and agents](https://github.com/mikegorelikoff/unaware/wiki/install-and-agents) |
| Give it an objective, set boundaries or hand work to someone | [What to say to the factory](https://github.com/mikegorelikoff/unaware/wiki/operator-prompts) |
| See what a successful run actually produced | [Worked example and evidence](https://github.com/mikegorelikoff/unaware/wiki/worked-example) |
| Return after an interruption, pause work or diagnose a wait | [Runs and recovery](https://github.com/mikegorelikoff/unaware/wiki/runs-and-recovery) |
| Review a change and decide whether to integrate it | [Verification and delivery](https://github.com/mikegorelikoff/unaware/wiki/verification) |
| Run a verified web app and API together | [Package a product for one host](https://github.com/mikegorelikoff/unaware/wiki/package-a-product) |
| Inspect the same state directly from a shell | [Operator CLI](https://github.com/mikegorelikoff/unaware/wiki/operator-cli) |
| Diagnose installation, provider or verification failures | [Troubleshooting](https://github.com/mikegorelikoff/unaware/wiki/faq) |

The public release supports Apple silicon and ARM64 Linux. Each developer uses their own signed-in provider account. Project-native Python test and stateful application sandbox profiles have additional macOS requirements. [Current release](https://github.com/mikegorelikoff/unaware/releases/latest)
