# STIG ID: WN10-AC-000030 - The minimum password age must be configured to at least 1 day.

## Synopsis
This PowerShell script ensures that the The minimum password age must be configured to at least 1 day.

## Notes
- **Author**: Dion Alexander
- **LinkedIn**: https://www.linkedin.com/in/infosecdion
- **GitHub**: https://github.com/InfoSecDion
- **Date Created**: 2025-11-19
- **Last Modified**: 2025-11-19
- **Version**: 1.0
- **CVEs**: N/A
- **Plugin IDs**: N/A
- **STIG-ID**: WN10-AC-000030

## Tested On
- **Date(s) Tested**: 
- **Tested By**: 
- **Systems Tested**: 
- **PowerShell Ver.**: 

## Usage
Put any usage instructions here.

Example syntax:

```powershell
try {
    # Get current minimum password age from "net accounts"
    $currentLine = net accounts | Select-String "Minimum password age"

    if (-not $currentLine) {
        Write-Host "Unable to read current minimum password age. Applying STIG value of 1 day..." -ForegroundColor Yellow
        & net accounts /minpwage:1 | Out-Null
    }
    else {
        # Extract the numeric value (days) from the line
        $match = [regex]::Match($currentLine.ToString(), '\d+')
        if (-not $match.Success) {
            Write-Host "Could not parse current minimum password age. Applying STIG value of 1 day..." -ForegroundColor Yellow
            & net accounts /minpwage:1 | Out-Null
        }
        else {
            [int]$currentDays = $match.Value
            Write-Host "Current minimum password age: $currentDays day(s)."

            if ($currentDays -lt 1) {
                Write-Host "Current value is below STIG requirement. Setting minimum password age to 1 day..." -ForegroundColor Cyan
                & net accounts /minpwage:1 | Out-Null
            }
            else {
                Write-Host "Minimum password age already meets or exceeds STIG requirement. No change needed." -ForegroundColor Green
            }
        }
    }

    Write-Host "STIG WN10-AC-000030 enforcement completed." -ForegroundColor Green
}
catch {
    Write-Error "Failed to evaluate or apply minimum password age policy: $_"
}
```
