# How much storage does a ProjectWise folder use?

[2026 archive](../README.md) · [All topics](../../README.md) · [Read the original article on LinkedIn](https://www.linkedin.com/pulse/using-sql-restwsg-analyse-projectwise-folder-storage-chris-andrew-k1j5e)

If the SQL total and the Web Services Gateway (WSG) total disagree, put a file directly in the selected folder. Does it appear in both figures?

## Choose an example

| File | Scope and limitations |
| --- | --- |
| [SQL query](SQL_GetDocFolderSize.ps1) | Sums non-zero document sizes and finds the latest update for the IDs returned by `dsqlGetSubFolders`. Check whether that result includes the selected folder. Use only where SQL access is authorised. |
| [WSG folder walk](WSG_GetFolderDocSize.ps1) | Starts at the selected folder, visits child folders and collects document details. Use this version to follow the folder-by-folder calculation. |
| [WSG ancestor query](WSG_GetFolderDocSize_ApiAncestors.ps1) | Experimental. It references `$current` and `$fid` without assigning them in the relevant functions. Correct and validate the scope before relying on its results. |

## Read the WSG totals

- `TotalBytes_ThisFolder` covers documents directly in the selected folder.
- `TotalBytes_AllSubfolders` **includes the selected folder**. Adding the first figure again counts those files twice.
- `ChildFolders` includes the selected folder in the standard walk. A folder with no children can return a count of one.

## Check a small example first

All three files contain executable examples at the end. Loading them can start a ProjectWise login and a folder selection dialog. Read the full file before running it in an authorised test session.

Choose a folder with a known file in the root and another in a child folder. Compare the two lists of document versions, then add their sizes in bytes. Check gateway paging, permissions and older versions before interpreting any difference as a storage problem.

**Related** · [How the WSG document extract works](../../2025/20250810-GetDocsUsingWSG/README.md)
