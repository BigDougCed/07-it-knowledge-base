# KB-EN-02 – Clearing a stuck print queue

| ID | Audience | Last reviewed | Owner |
|---|---|---|---|
| KB-EN-02 | Service desk (1st/2nd level) | 2026-11-20 | IT Service Desk |

**Applies to:** Windows print server NW-DC01 / local printers on Windows 11 · **Rights:** local admin on the print server · **Time:** 5–15 min

## Symptoms
Jobs stay in the queue with *Error – Printing* or *Deleting*, nothing prints, other jobs pile up behind the first one.

## 1. Rule out the printer itself (2 minutes)
- Printer display: errors, paper, toner? Ask the user to print a **test page from the printer menu**.
- `Test-NetConnection <printer-ip> -Port 9100` (RAW printing port) → `TcpTestSucceeded : True`?
- If the test page fails → hardware issue → vendor/service partner ticket.

## 2. Check the queue
```powershell
Get-PrintJob -ComputerName NW-DC01 -PrinterName 'LAGER-MFP01' |
  Select-Object Id, DocumentName, UserName, JobStatus, TotalPages, @{ n = 'MB'; e = { [math]::Round($_.Size / 1MB, 1) } }
```
A single very large job (100+ MB) at the top is the usual culprit.

## 3. Remove the blocking job
```powershell
Remove-PrintJob -ComputerName NW-DC01 -PrinterName 'LAGER-MFP01' -ID <id>
```

## 4. If the job won't delete: restart the spooler and clear spool files
Affects **all printers on that server** for ~30 seconds, so warn users if it's busy.
```powershell
Stop-Service Spooler -Force
Get-ChildItem "$env:SystemRoot\System32\spool\PRINTERS\*" | Remove-Item -Force
Start-Service Spooler
Get-Service Spooler
```

## 5. Verify
Print a test page from a client. Tell users that jobs deleted in step 4 must be **printed again**.

## Escalate to 2nd-Level Systems if
- The spooler crashes again (Event Viewer › System, source *Service Control Manager*, or *PrintService* operational log) → driver problem
- Only one driver/model is affected → update/replace the driver (Type 4 / vendor's current PCL6)

Related ticket: INC-1003
