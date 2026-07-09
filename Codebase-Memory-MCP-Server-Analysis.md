# Evaluating Codebase Memory MCP Server in VS Code

To determine if the `codebase-memory-mcp` server provides a tangible benefit for daily full-stack development, I benchmarked its performance using Claude Haiku 4.5 Agent within VS Code's Copilot. This evaluation focused on the tool's capacity to handle large-scale, repository-wide structural queries and complex context changes that typically stretch standard AI context limits.

The goal of this test was to evaluate whether a persistent repository knowledge graph improves an agent's architectural awareness, increases data accuracy, and changes the efficiency profile of our context windows.

## The Test Environment

Monitored three separate chat sessions across two distinct analytical tasks:

1. **Prompt 1 (API Layer Modification):** Reviewing a large API change that exceeded standard automated PR tool context limits.
2. **Prompt 2 (Repository-Wide Audit):** Identifying which repositories utilize soft-delete logic by inspecting their constructor signatures.

* **Chat 1:** Claude Haiku 4.5 with `codebase-memory-mcp` enabled.
* **Chat 2:** Claude Haiku 4.5 using standard chat configuration without MCP.
* **Chat 3:** Claude Haiku 4.5 with `codebase-memory-mcp` enabled (replication run).

## Key Performance Metrics

Across both tasks, credit consumption, context window exhaustion, and the validity of the technical feedback were noted.

| Metric | Chat 1 (With MCP) | Chat 2 (No MCP) | Chat 3 (With MCP Replicated) |
| :--- | :--- | :--- | :--- |
| **Prompt 1 Assessment** | Correct (Approved) | Incorrect (Flagged false issues) | Correct (Approved) |
| **Prompt 1 Credit Cost** | ~21 credits | ~14 credits | ~21 credits |
| **Prompt 2 Audit Accuracy** | 100% Accurate (24/24 repos) | Arithmetic Error (Claimed 23 repos) | 100% Accurate (24/24 repos) |
| **Prompt 2 Credit Cost** | ~13 credits | ~21 credits | ~20 credits |
| **Context Window Usage** | 35 percent | 51 percent | 40 percent |

## Key Findings & Findings Analysis

### 1. Context Optimization and Dynamic Token Efficiency

The quantitative data exposes a highly unique trade-off. During the initial setup (Prompt 1), the sessions utilizing the codebase-memory-mcp server consumed roughly 50 percent more credits than the baseline run due to the agent executing in-chat tool calls to discover, verify, and connect to the local graph framework.

However, once the repository layout is mapped, the tool's optimization capabilities become apparent. During the second prompt (Repository Audit), Chat 1 successfully offloaded the file-combing task directly to the knowledge graph, dropping its execution cost to 13 credits. Meanwhile, the standard non-MCP session (Chat 2) had to pull massive blocks of raw constructor code into its active window, driving its prompt cost up to 21 credits and exhausting 51 percent of its total context footprint.

### 2. Elimination of Structural Hallucinations
The difference in context window management had a direct impact on output quality.

When analyzing the large API layer modification, the baseline session lacked the structural visibility to see beyond immediate files. It generated false architectural objections based entirely on missing context. The MCP sessions used the knowledge graph to verify the relationship boundaries, recognized the changes were completely sound, and provided clean approvals.

### 3. Data Integrity and Arithmetic Precision

When tasked with auditing the entire repository to classify which database models had soft-delete logic enabled, the impact of context pressure became even more evident:

* **The MCP Runs (Chats 1 & 3):** Maintained absolute precision. They accurately mapped all 24 repositories, cleanly breaking them down into 12 enabled and 12 disabled entities by evaluating specific constructor signatures.
* **The Non-MCP Run (Chat 2):** Successfully extracted the raw file data but suffered a classic context-bloat calculation error. It split the disabled configurations into an arbitrary third tier and then stated in its summary block that the repository contained 23 total entries, directly contradicting the 24 files it had just printed in the body text.

## Final Verdict: Is it Beneficial?

The codebase-memory-mcp server is a highly beneficial addition to the development workflow, but its value corresponds directly to the scope of your objective:

* **For isolated or local tasks:** The credit overhead is unnecessary. Standard context windows can handle narrow file changes without generating hallucinations.
* **For systemic repository audits and large-context refactoring:** The MCP server is indispensable. It protects the integrity of the model's reasoning engine, drops context window usage by up to 11 to 16 percent, and completely eliminates the false positives that waste valuable developer time.

### Key Consideration on Cost Overhead

Additional testing confirmed that pre-indexing the repository prior to the chat session did not alter the initial credit cost. This upfront cost should be factored in as a fixed investment required to enable graph-based reasoning during complex multi-file sessions.

## References

* DeusData (2026), `codebase-memory-mcp`, GitHub Repository, Available at: <https://github.com/DeusData/codebase-memory-mcp>
