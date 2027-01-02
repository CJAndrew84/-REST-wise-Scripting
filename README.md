# {REST:wise} Scripting

**Scripting ProjectWise and other systems RESTfully** · Chris Andrew

[2027 editions](2027/README.md) · [2026 archive](2026/README.md) · [2025 archive](2025/README.md)

[Subscribe on LinkedIn](https://www.linkedin.com/newsletters/rest-wise-scripting-7357335831553974273/) · [ChrisAndrewDigital archive](https://chrisandrewdigital.netlify.app/restwise/)

Ask me how big a ProjectWise folder is and I’ll ask you two questions. Are we including the subfolders? What about the previous versions?

They’re the sort of questions behind these articles. You’ll find the PowerShell, SQL and Web Services Gateway (WSG) examples alongside the notes on what to check before you use them.

## What are you trying to do?

| I want to… | Start here |
| --- | --- |
| Get a list of ProjectWise documents | [WSG requests and CSV export](2025/20250810-GetDocsUsingWSG/README.md) |
| Build a document register with version history | [SQL, PowerShell and a Windows interface](2025/20250817_GetDocRegisterUsingSQL/README.md) |
| Compare two folder storage totals | [SQL and WSG folder statistics](2026/20260324-SQLvsWSG_FolderSize/README.MD) |
| Find out which CAD settings apply | [ProjectWise managed workspaces](2026/20260131-Workspaces/README.md) |
| Keep track of project template changes | [ProjectWise data governance](2026/20260505-ProjectWiseDataGovernance/README.md) |
| Decide whether an EDMS is enough | [CDE vs EDMS](2025/20250901_CDEvsEDMS/README.md) · [Comparison matrix](2025/20250901_CDEvsEDMS/cde_matrix.csv) |

## Before you run a script

Read the notes in its folder first. Some older examples start a login, select a datasource or write an export as soon as they run. Use an authorised test environment and check a small set of known documents before working across a project. Keep credentials and real project data out of Git.

## Why I started writing this

I’ve spent plenty of time staring at an empty JSON response and wondering what I’ve missed. [The first article](https://www.linkedin.com/pulse/welcome-restwise-scripting-chris-andrew-bzd1e) explains why I started sharing the things I wish I’d known sooner.

With thanks to Brian M. Flaherty, Dave Brumbaugh, P.E., and the ProjectWise PowerShell Blog for the inspiration.
