



## PowerShell Script – DLP Report Extraction and Upload

```powershell
# ============================
# Parameters
# ============================
param (
    [string]$AdminUPN = "<your_admin_account>@domain.com",
    [string]$StorageAccountName = "<your_storage_account>",
    [string]$ContainerName = "<your_container>",
    [string]$OutputFolder = "C:\Temp",
    [int]$DaysBack = 7,
    [string]$LogFile = "C:\Temp\dlp_script_log.txt",
    [bool]$Debug = $true
)

# ============================
# Logging Function
# ============================
function Write-Log {
    param ([string]$Message)

    $timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
    Add-Content -Path $LogFile -Value "$timestamp - $Message"

    if ($Debug) {
        Write-Host "$timestamp - $Message"
    }
}

Write-Log "Script started."

# ============================
# Step 1: Validate and Install Required Modules
# ============================
$requiredModules = @(
    "ExchangeOnlineManagement",
    "Az"
)

foreach ($module in $requiredModules) {
    if (-not (Get-Module -ListAvailable -Name $module)) {
        try {
            Write-Log "Installing missing module: $module"
            Install-Module -Name $module -Force -Scope CurrentUser
        } catch {
            Write-Log "ERROR: Failed to install module $module. $_"
            exit
        }
    }

    try {
        Import-Module $module -ErrorAction Stop
        Write-Log "Module $module imported successfully."
    } catch {
        Write-Log "ERROR: Failed to import module $module. $_"
        exit
    }
}

# ============================
# Step 2: Connect to IPPSSession and Azure
# ============================
try {
    Connect-IPPSSession -UserPrincipalName $AdminUPN
    Write-Log "Connected to IPPSSession."
} catch {
    Write-Log "ERROR: Failed to connect to IPPSSession. Ensure Compliance Center access and MFA completion. $_"
    exit
}

try {
    Connect-AzAccount
    Write-Log "Connected to Azure."
} catch {
    Write-Log "ERROR: Failed to connect to Azure. $_"
    exit
}

# ============================
# Step 3: Extract DLP Data
# ============================
try {
    $startDate = (Get-Date).AddDays(-$DaysBack)
    $endDate = Get-Date

    $dlpData = Get-DlpPolicyDetectionReport `
        -StartDate $startDate `
        -EndDate $endDate

    $resolvedData = @()

    foreach ($item in $dlpData) {
        $resolvedRules = @()

        foreach ($ruleId in $item.DlpComplianceRuleIds) {
            try {
                $rule = Get-DlpComplianceRule -Identity $ruleId
                $resolvedRules += $rule.Name
            } catch {
                $resolvedRules += $ruleId
            }
        }

        $resolvedData += [PSCustomObject]@{
            Organization                = $item.Organization
            Date                        = $item.Date
            SensitiveType               = $item.SensitiveType
            DocumentCount               = $item.DocumentCount
            ProtectionStatus            = $item.ProtectionStatus
            DlpComplianceRuleIds         = $item.DlpComplianceRuleIds
            DlpComplianceRuleNames       = $resolvedRules
        }
    }

    $outputFile = Join-Path `
        $OutputFolder `
        "dlpReport_$(Get-Date -Format 'yyyyMMdd').json"

    $resolvedData |
        ConvertTo-Json -Depth 5 |
        Out-File -FilePath $outputFile

    Write-Log "DLP data extracted and saved to $outputFile."
} catch {
    Write-Log "ERROR: Failed to retrieve or save DLP data. $_"
    exit
}

# ============================
# Step 4: Upload to Azure Data Lake
# ============================
try {
    $context = New-AzStorageContext `
        -StorageAccountName $StorageAccountName `
        -UseConnectedAccount

    $blobName = Split-Path $outputFile -Leaf

    Set-AzStorageBlobContent `
        -File $outputFile `
        -Container $ContainerName `
        -Blob $blobName `
        -Context $context

    Write-Log "DLP report uploaded to Azure Data Lake as $blobName."
} catch {
    Write-Log "ERROR: Failed to upload to Azure Data Lake. $_"
    exit
}

Write-Log "Script completed successfully."
```
