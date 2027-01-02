# Build a ProjectWise document register with SQL and WPF

[2025 archive](../2025/README.md) · [All topics](../README.md)

[Read the article here](Article.md) · [Read on LinkedIn](https://www.linkedin.com/pulse/from-rest-raw-speed-building-projectwise-doc-register-chris-andrew-nyxle)

The article shows how a SQL query can feed a Windows Presentation Foundation (WPF) grid. The example groups versions under each document and includes an Excel export.

| File | What to look for |
| --- | --- |
| [PowerShell and SQL](ProjectWise_Data_Extraction_WPF_SQL.ps1) | Datasource selection, ProjectWise login, the SQL query and the version grid. |
| [Window layout](WPF_base_UI.xaml) | The XAML used for the Windows interface. |

## Before trying the example

This is an illustration that needs repair before it can run. Some PowerShell statements share a line without a separator. The script also contains placeholder paths and references images that aren’t in this folder.

1. Review the script in a Windows editor and fix the statement boundaries. Point the XAML loader at the supplied layout and supply or remove the image references.
2. Check the availability of the ProjectWise commands and `Export-Excel`. Use a test datasource where you have explicit permission for the SQL query.
3. Pick a document with known versions. Compare the grid with ProjectWise Explorer, then check that the exported rows show the same versions.

**Related** · [Extract a list through WSG](../20250810-GetDocsUsingWSG/README.md)
