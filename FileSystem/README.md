# C# File System — Folder Creation

## 1. Basics
`System.IO.Directory.CreateDirectory` creates a directory and missing parent directories. It returns a DirectoryInfo object and succeeds if the directory already exists.

```csharp
using System.IO;
Directory.CreateDirectory(@"D:\TradingReports");
```
Use a writable path on your machine; D: is a Windows example.

## 2. Check existence
```csharp
if (!Directory.Exists(folderPath))
    Directory.CreateDirectory(folderPath);
```
The check is optional for creation; it is useful for conditional behavior.

## 3. Daily stock market reports
```csharp
string root = @"D:\TradingReports";
string path = Path.Combine(root, DateTime.Now.ToString("yyyy-MM-dd"));
Directory.CreateDirectory(path);
```

## 4. Multiple subfolders
```csharp
string root = Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.MyDocuments), "StockMarket");
string[] folders = { "NSE", "BSE", "Reports", "Logs", "Backup" };
foreach (string folder in folders)
    Directory.CreateDirectory(Path.Combine(root, folder));
```

## 5. Important methods
| Method | Purpose |
|---|---|
| Directory.Exists | Check existence |
| Directory.CreateDirectory | Create folders |
| Directory.GetDirectories | List subfolders |
| Directory.GetFiles | List files |
| Directory.Move | Move or rename |
| Directory.Delete | Delete (recursive deletion can remove all contents) |
| Path.Combine | Combine path segments |

## 6. Production considerations
Handle IOException and UnauthorizedAccessException where appropriate. Use configured writable storage in ASP.NET Core. Never trust user-supplied path segments: validate them and enforce containment within the intended root. Path.Combine alone does not prevent path traversal.

## 7. Interview questions
1. What happens if the folder already exists? It succeeds and returns DirectoryInfo.
2. Does CreateDirectory create missing parents? Yes.
3. Why use Path.Combine? It handles platform-specific separators.
4. Is Directory.Exists required before creating a folder? No.
5. Directory vs DirectoryInfo? Static convenience methods vs an instance representing a directory.

## 8. Practice exercises
- Create NSE and BSE folders using a loop.
- Generate year/month/day folders for trading reports.
- List all report files and count them.
- Handle an inaccessible directory without crashing.

Future lessons: file creation, reading/writing, streams, CSV and Excel uploads.
