# Extract a ProjectWise document list through WSG

[2025 archive](../2025/README.md) · [All topics](../README.md)

[Read the article here](Article.md) · [Read on LinkedIn](https://www.linkedin.com/pulse/how-pull-information-you-need-out-projectwise-stop-clicking-andrew-ceire) · [View the PowerShell example](ProjectWise-Data-Extract.ps1)

The example requests documents in batches from Bentley Web Services Gateway (WSG). It can display the rows, write a CSV or send them to Power BI.

> **Check the destination first.** The original script builds the gateway address from the current datasource and takes the first repository returned. That overrides the supplied address and repository ID.

## What to check in this version

| Check | Why it matters |
| --- | --- |
| Filename | The file is `ProjectWise-Data-Extract.ps1`. The help examples use underscores. |
| Scope | The script builds the PDF and date filters but the main call omits the filter expression. A filtered export can include unexpected records. |
| Batch size | `-Top` controls the size of a request. The loop can retrieve more rows than that. |
| Output | `-OutCsv` writes a file. `-PowerBIUrl` sends data to an external endpoint. Leave both unset for a display-only check. |

Review and adapt the connection and filtering logic before using a test datasource. Run the example in a separate PowerShell process because it calls `exit`. Compare the returned names and count with a known set in ProjectWise Explorer.

**Related** · [Build a document register with version history](../20250817_GetDocRegisterUsingSQL/README.md)
