#Requires -RunAsAdministrator
[CmdletBinding()]
param()

$ErrorActionPreference = 'Continue'
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8

function Pause-Menu {
    Write-Host ""
    Read-Host "Nhan Enter de quay lai menu..." | Out-Null
}

function Mask-PartialKey([string]$Key) {
    if ([string]::IsNullOrWhiteSpace($Key)) { return "Khong co" }
    $clean = $Key.Trim()
    if ($clean.Length -le 5) { return $clean }
    return ("*" * ($clean.Length - 5)) + $clean.Substring($clean.Length - 5)
}

function Get-LicenseClassification($Product) {
    $status = $Product.LicenseStatus # 0=Unlicensed, 1=Licensed, 2=OOBGrace, 3=OOTGrace, 4=NonGenuineGrace, 5=Notification, 6=ExtendedGrace
    $desc   = [string]$Product.Description
    $name   = [string]$Product.Name

    $channel = "Khac"
    if ($desc -match "KMS" -or $name -match "KMS") { $channel = "KMS" }
    elseif ($desc -match "OEM" -or $name -match "OEM") { $channel = "OEM" }
    elseif ($desc -match "MAK") { $channel = "MAK" }
    elseif ($desc -match "Retail") { $channel = "Retail" }

    switch ($status) {
        1 {
            if ($channel -eq "KMS") {
                $state = "Da kich hoat (KMS / Doanh nghiep)"
            } elseif ($channel -eq "OEM" -or $channel -eq "Retail" -or $channel -eq "MAK") {
                $state = "Da kich hoat ban quyen ($channel)"
            } else {
                $state = "Da kich hoat ($channel)"
            }
        }
        0 { $state = "Chua kich hoat (Khong co / Chua nap key)" }
        4 { $state = "Key khong hop le / Canh bao ban quyen (Non-Genuine)" }
        default { $state = "Trang thai khac (Code: $status, $channel)" }
    }

    [PSCustomObject]@{
        State   = $state
        Channel = $channel
    }
}

# DANH MUC 51 UNG DUNG (WINGET & WEB)
$script:AppCatalog = @(
    # --- Trinh duyet Web ---
    @{ Id=1;  Group="Trinh duyet Web";     Name="Google Chrome";                           Source="WinGet"; Winget="Google.Chrome";                    ExtraWinget=$null; Url="https://www.google.com/chrome/" }
    @{ Id=2;  Group="Trinh duyet Web";     Name="Chromium";                                Source="WinGet"; Winget="Hibbiki.Chromium";                 ExtraWinget=$null; Url="https://www.chromium.org/" }
    @{ Id=3;  Group="Trinh duyet Web";     Name="Zen Browser";                             Source="WinGet"; Winget="Zen-Team.Zen-Browser";             ExtraWinget=$null; Url="https://zen-browser.app/" }
    @{ Id=4;  Group="Trinh duyet Web";     Name="Coc Coc";                                 Source="WinGet"; Winget="CocCoc.CocCoc";                    ExtraWinget=$null; Url="https://coccoc.com/" }
    @{ Id=5;  Group="Trinh duyet Web";     Name="Brave";                                   Source="WinGet"; Winget="Brave.Brave";                      ExtraWinget=$null; Url="https://brave.com/" }
    @{ Id=6;  Group="Trinh duyet Web";     Name="Mozilla Firefox";                         Source="WinGet"; Winget="Mozilla.Firefox";                  ExtraWinget=$null; Url="https://www.mozilla.org/firefox/" }
    @{ Id=7;  Group="Trinh duyet Web";     Name="Vivaldi";                                 Source="WinGet"; Winget="Vivaldi.Vivaldi";                  ExtraWinget=$null; Url="https://vivaldi.com/" }
    @{ Id=8;  Group="Trinh duyet Web";     Name="Supermium";                               Source="WinGet"; Winget="win32ss.Supermium";                ExtraWinget=$null; Url="https://github.com/win32ss/supermium/releases" }

    # --- Bo go Tieng Viet ---
    @{ Id=9;  Group="Bo go Tieng Viet";    Name="EVKey";                                   Source="Web";    Winget=$null;                              ExtraWinget=$null; Url="https://evkeyvn.com/" }
    @{ Id=10; Group="Bo go Tieng Viet";    Name="UniKey";                                  Source="Web";    Winget=$null;                              ExtraWinget=$null; Url="https://www.unikey.org/" }
    @{ Id=11; Group="Bo go Tieng Viet";    Name="OpenKey";                                 Source="WinGet"; Winget="TuyenVu.OpenKey";                  ExtraWinget=$null; Url="https://github.com/tuyenvm/OpenKey/releases" }
    @{ Id=12; Group="Bo go Tieng Viet";    Name="GoTiengViet";                             Source="Web";    Winget=$null;                              ExtraWinget=$null; Url="https://www.trankynam.com/gotv/" }
    @{ Id=13; Group="Bo go Tieng Viet";    Name="VietKey";                                 Source="Web";    Winget=$null;                              ExtraWinget=$null; Url="https://www.vietkey.org/" }

    # --- Nhan tin & Mang XH ---
    @{ Id=14; Group="Nhan tin & Mang XH";  Name="Zalo PC";                                 Source="WinGet"; Winget="VNG.Zalo";                         ExtraWinget=$null; Url="https://chat.zalo.me/" }
    @{ Id=15; Group="Nhan tin & Mang XH";  Name="Messenger (FMess)";                       Source="Web";    Winget=$null;                              ExtraWinget=$null; Url="https://www.messenger.com/" }
    @{ Id=16; Group="Nhan tin & Mang XH";  Name="Telegram Desktop";                        Source="WinGet"; Winget="Telegram.TelegramDesktop";         ExtraWinget=$null; Url="https://desktop.telegram.org/" }
    @{ Id=17; Group="Nhan tin & Mang XH";  Name="Discord";                                 Source="WinGet"; Winget="Discord.Discord";                  ExtraWinget=$null; Url="https://discord.com/" }
    @{ Id=18; Group="Nhan tin & Mang XH";  Name="WhatsApp";                                Source="WinGet"; Winget="9NKSQGP7F2NH";                     ExtraWinget=$null; Url="https://www.whatsapp.com/download" }
    @{ Id=19; Group="Nhan tin & Mang XH";  Name="Zoom";                                    Source="WinGet"; Winget="Zoom.Zoom";                        ExtraWinget=$null; Url="https://zoom.us/download" }

    # --- Gia lap Android ---
    @{ Id=20; Group="Gia lap Android";     Name="BlueStacks 5";                            Source="WinGet"; Winget="BlueStacks.BlueStacks5";           ExtraWinget=$null; Url="https://www.bluestacks.com/" }
    @{ Id=21; Group="Gia lap Android";     Name="LDPlayer 9";                              Source="WinGet"; Winget="Xuanzhi.LDPlayer9";                ExtraWinget=$null; Url="https://www.ldplayer.net/" }
    @{ Id=22; Group="Gia lap Android";     Name="NoxPlayer";                               Source="WinGet"; Winget="BigNox.NoxPlayer";                 ExtraWinget=$null; Url="https://www.bignox.com/" }
    @{ Id=23; Group="Gia lap Android";     Name="MEmu Play";                               Source="WinGet"; Winget="Microvirt.MEmu";                   ExtraWinget=$null; Url="https://www.memuplay.com/" }

    # --- Trinh quan ly goi ---
    @{ Id=24; Group="Trinh quan ly goi";   Name="Chocolatey";                              Source="WinGet"; Winget="Chocolatey.Chocolatey";            ExtraWinget=$null; Url="https://chocolatey.org/install" }
    @{ Id=25; Group="Trinh quan ly goi";   Name="WinGet (App Installer)";                  Source="WinGet"; Winget="Microsoft.AppInstaller";           ExtraWinget=$null; Url="https://aka.ms/getwinget" }
    @{ Id=26; Group="Trinh quan ly goi";   Name="UniGetUI (WingetUI)";                     Source="WinGet"; Winget="MartiCliment.UniGetUI";            ExtraWinget=$null; Url="https://github.com/MartiCliment/UniGetUI/releases" }

    # --- Nen & Giai nen ---
    @{ Id=27; Group="Nen & Giai nen";      Name="NanaZip";                                 Source="WinGet"; Winget="M2Team.NanaZip";                   ExtraWinget=$null; Url="https://github.com/M2Team/NanaZip/releases" }
    @{ Id=28; Group="Nen & Giai nen";      Name="7-Zip";                                   Source="WinGet"; Winget="7zip.7zip";                        ExtraWinget=$null; Url="https://7-zip.org/" }
    @{ Id=29; Group="Nen & Giai nen";      Name="WinRAR";                                  Source="WinGet"; Winget="RARLab.WinRAR";                    ExtraWinget=$null; Url="https://www.win-rar.com/" }

    # --- Tien ich & Don dep ---
    @{ Id=30; Group="Tien ich & Don dep";  Name="Revo Uninstaller Free";                   Source="WinGet"; Winget="RevoUninstaller.RevoUninstaller";  ExtraWinget=$null; Url="https://www.revouninstaller.com/" }
    @{ Id=31; Group="Tien ich & Don dep";  Name="WizTree";                                 Source="WinGet"; Winget="AntibodySoftware.WizTree";         ExtraWinget=$null; Url="https://diskanalyzer.com/" }
    @{ Id=32; Group="Tien ich & Don dep";  Name="Everything Search";                       Source="WinGet"; Winget="voidtools.Everything";             ExtraWinget=$null; Url="https://www.voidtools.com/" }
    @{ Id=33; Group="Tien ich & Don dep";  Name="LocalSend";                               Source="WinGet"; Winget="LocalSend.LocalSend";              ExtraWinget=$null; Url="https://localsend.org/" }
    @{ Id=34; Group="Tien ich & Don dep";  Name="Free Download Manager (FDM)";             Source="WinGet"; Winget="SoftDeluxe.FreeDownloadManager";   ExtraWinget=$null; Url="https://www.freedownloadmanager.org/" }
    @{ Id=35; Group="Tien ich & Don dep";  Name="Windhawk";                                Source="WinGet"; Winget="RamenSoftware.Windhawk";           ExtraWinget=$null; Url="https://windhawk.net/" }
    @{ Id=36; Group="Tien ich & Don dep";  Name="Flow Launcher";                           Source="WinGet"; Winget="Flow-Launcher.Flow-Launcher";      ExtraWinget=$null; Url="https://www.flowlauncher.com/" }
    @{ Id=37; Group="Tien ich & Don dep";  Name="CPU-Z";                                   Source="WinGet"; Winget="CPUID.CPU-Z";                      ExtraWinget=$null; Url="https://www.cpuid.com/softwares/cpu-z.html" }
    @{ Id=38; Group="Tien ich & Don dep";  Name="CrystalDiskInfo";                         Source="WinGet"; Winget="CrystalDewWorld.CrystalDiskInfo";  ExtraWinget=$null; Url="https://crystalmark.info/en/software/crystaldiskinfo/" }

    # --- Van phong & Media ---
    @{ Id=39; Group="Van phong & Media";   Name="ONLYOFFICE Desktop";                      Source="WinGet"; Winget="ONLYOFFICE.DesktopEditors";        ExtraWinget=$null; Url="https://www.onlyoffice.com/" }
    @{ Id=40; Group="Van phong & Media";   Name="LibreOffice";                             Source="WinGet"; Winget="TheDocumentFoundation.LibreOffice"; ExtraWinget=$null; Url="https://www.libreoffice.org/" }
    @{ Id=41; Group="Van phong & Media";   Name="VLC Media Player";                        Source="WinGet"; Winget="VideoLAN.VLC";                     ExtraWinget=$null; Url="https://www.videolan.org/" }
    @{ Id=42; Group="Van phong & Media";   Name="OBS Studio";                              Source="WinGet"; Winget="OBSProject.OBSStudio";             ExtraWinget=$null; Url="https://obsproject.com/" }
    @{ Id=43; Group="Van phong & Media";   Name="ShareX";                                  Source="WinGet"; Winget="ShareX.ShareX";                    ExtraWinget=$null; Url="https://getsharex.com/" }
    @{ Id=44; Group="Van phong & Media";   Name="SumatraPDF";                              Source="WinGet"; Winget="SumatraPDF.SumatraPDF";            ExtraWinget=$null; Url="https://www.sumatrapdfreader.org/" }

    # --- Lap trinh & Gaming ---
    @{ Id=45; Group="Lap trinh & Gaming";  Name="Visual Studio Code";                      Source="WinGet"; Winget="Microsoft.VisualStudioCode";       ExtraWinget=$null; Url="https://code.visualstudio.com/" }
    @{ Id=46; Group="Lap trinh & Gaming";  Name="Git";                                     Source="WinGet"; Winget="Git.Git";                          ExtraWinget=$null; Url="https://git-scm.com/" }
    @{ Id=47; Group="Lap trinh & Gaming";  Name="Notepad++";                               Source="WinGet"; Winget="Notepad++.Notepad++";              ExtraWinget=$null; Url="https://notepad-plus-plus.org/" }
    @{ Id=48; Group="Lap trinh & Gaming";  Name="Windows Terminal";                        Source="WinGet"; Winget="Microsoft.WindowsTerminal";        ExtraWinget=$null; Url="https://aka.ms/terminal" }
    @{ Id=49; Group="Lap trinh & Gaming";  Name="Playnite";                                Source="WinGet"; Winget="Playnite.Playnite";                ExtraWinget=$null; Url="https://playnite.link/" }
    @{ Id=50; Group="Lap trinh & Gaming";  Name="Modrinth App";                            Source="WinGet"; Winget="Modrinth.ModrinthApp";             ExtraWinget=$null; Url="https://modrinth.com/app" }

    # --- Thu vien he thong ---
    @{ Id=51; Group="Thu vien he thong";   Name="Visual C++ Redistributable AIO (2015-2022) & .NET Desktop Runtime 8"; Source="WinGet"; Winget="Microsoft.VCRedist.2015+.x64"; ExtraWinget="Microsoft.DotNet.DesktopRuntime.8"; Url="https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist" }
)

# [C1] DON DEP CHI TIET 13 BUOC (CO HOI PREFETCH, WINDOWS.OLD, THUNG RAC, HIBERNATE/FAST STARTUP)
function Invoke-DeepCleanup13Steps {
    Write-Host "=== DON DEP HE THONG (13 BUOC) ===" -ForegroundColor Cyan

    # 1. Xoa file tam nguoi dung
    Write-Host "1. Xoa file tam nguoi dung..."
    Get-ChildItem -Path "$env:TEMP\*" -Force -ErrorAction SilentlyContinue | Remove-Item -Recurse -Force -ErrorAction SilentlyContinue

    # 2. Xoa file tam he thong
    Write-Host "2. Xoa file tam he thong..."
    Get-ChildItem -Path "$env:windir\Temp\*" -Force -ErrorAction SilentlyContinue | Remove-Item -Recurse -Force -ErrorAction SilentlyContinue

    # 3. Prefetch (co hoi y/n)
    Write-Host "3. Prefetch..."
    $ansPrefetch = (Read-Host "   Xoa cache Prefetch? Lan mo app tiep theo co the cham hon (y/n)").Trim().ToLower()
    if ($ansPrefetch -eq 'y') {
        Get-ChildItem -Path "$env:windir\Prefetch\*" -Force -ErrorAction SilentlyContinue | Remove-Item -Recurse -Force -ErrorAction SilentlyContinue
        Write-Host "   Da xoa Prefetch." -ForegroundColor Green
    } else {
        Write-Host "   Bo qua Prefetch." -ForegroundColor DarkGray
    }

    # 4. Windows.old (co hoi y/n)
    Write-Host "4. Windows.old..."
    $winOld = Join-Path $env:SystemDrive "Windows.old"
    if (Test-Path -LiteralPath $winOld) {
        $ansOld = (Read-Host "   Phat hien Windows.old. Xoa vinh vien? (y/n)").Trim().ToLower()
        if ($ansOld -eq 'y') {
            takeown /F $winOld /R /A /D Y 2>$null | Out-Null
            icacls $winOld /grant Administrators:F /T /C /Q 2>$null | Out-Null
            Remove-Item -LiteralPath $winOld -Recurse -Force -ErrorAction SilentlyContinue
            Write-Host "   Da xoa Windows.old." -ForegroundColor Green
        } else {
            Write-Host "   Bo qua Windows.old." -ForegroundColor DarkGray
        }
    } else {
        Write-Host "   Khong co."
    }

    # 5. Thung rac (co hoi y/n)
    Write-Host "5. Thung rac..."
    $ansRecycle = (Read-Host "   Don sach Thung rac? Khong khoi phuc duoc (y/n)").Trim().ToLower()
    if ($ansRecycle -eq 'y') {
        Clear-RecycleBin -Force -ErrorAction SilentlyContinue
        Write-Host "   Da don." -ForegroundColor Green
    } else {
        Write-Host "   Bo qua Thung rac." -ForegroundColor DarkGray
    }

    # 6. Xoa cache trinh duyet
    Write-Host "6. Xoa cache trinh duyet..."
    $browserCaches = @(
        "$env:LOCALAPPDATA\Google\Chrome\User Data\Default\Cache\*",
        "$env:LOCALAPPDATA\Google\Chrome\User Data\Default\Code Cache\*",
        "$env:LOCALAPPDATA\Microsoft\Edge\User Data\Default\Cache\*",
        "$env:LOCALAPPDATA\Microsoft\Edge\User Data\Default\Code Cache\*",
        "$env:LOCALAPPDATA\BraveSoftware\Brave-Browser\User Data\Default\Cache\*",
        "$env:LOCALAPPDATA\BraveSoftware\Brave-Browser\User Data\Default\Code Cache\*"
    )
    foreach ($bc in $browserCaches) {
        Get-ChildItem -Path $bc -Force -ErrorAction SilentlyContinue | Remove-Item -Recurse -Force -ErrorAction SilentlyContinue
    }

    # 7. Hibernate & Fast Startup (co hoi y/n)
    Write-Host "7. Hibernate & Fast Startup..."
    $ansHiber = (Read-Host "   Tat Hibernate (xoa hiberfil.sys) va tat Fast Startup? (y/n)").Trim().ToLower()
    if ($ansHiber -eq 'y') {
        powercfg -h off | Out-Null
        $pwrKey = "HKLM:\SYSTEM\CurrentControlSet\Control\Session Manager\Power"
        if (Test-Path $pwrKey) {
            Set-ItemProperty -Path $pwrKey -Name "HiberbootEnabled" -Value 0 -Type DWord -ErrorAction SilentlyContinue
        }
        Write-Host "   Da tat Hibernate va Fast Startup." -ForegroundColor Green
    } else {
        Write-Host "   Giu nguyen Hibernate / Fast Startup." -ForegroundColor DarkGray
    }

    # 8. Xoa file tai ve cua Windows Update
    Write-Host "8. Xoa file tai ve cua Windows Update..."
    Stop-Service -Name wuauserv -Force -ErrorAction SilentlyContinue
    Get-ChildItem -Path "$env:windir\SoftwareDistribution\Download\*" -Force -ErrorAction SilentlyContinue | Remove-Item -Recurse -Force -ErrorAction SilentlyContinue
    Start-Service -Name wuauserv -ErrorAction SilentlyContinue

    # 9. Xoa bao cao loi & Crash Dumps
    Write-Host "9. Xoa bao cao loi & Crash Dumps..."
    Get-ChildItem -Path "$env:LOCALAPPDATA\CrashDumps\*", "$env:ProgramData\Microsoft\Windows\WER\*" -Force -ErrorAction SilentlyContinue |
        Remove-Item -Recurse -Force -ErrorAction SilentlyContinue
    if (Test-Path "$env:windir\MEMORY.DMP") { Remove-Item "$env:windir\MEMORY.DMP" -Force -ErrorAction SilentlyContinue }

    # 10. Xoa cache Delivery Optimization
    Write-Host "10. Xoa cache Delivery Optimization..."
    Stop-Service -Name DoSvc -Force -ErrorAction SilentlyContinue
    Get-ChildItem -Path "$env:windir\SoftwareDistribution\DeliveryOptimization\*", "$env:windir\ServiceProfiles\NetworkService\AppData\Local\Microsoft\Windows\DeliveryOptimization\Cache\*" -Force -ErrorAction SilentlyContinue |
        Remove-Item -Recurse -Force -ErrorAction SilentlyContinue
    Start-Service -Name DoSvc -ErrorAction SilentlyContinue

    # 11. Xoa cache anh thu nho & Microsoft Store
    Write-Host "11. Xoa cache anh thu nho & Microsoft Store..."
    Get-ChildItem -Path "$env:LOCALAPPDATA\Microsoft\Windows\Explorer\thumbcache_*.db", "$env:LOCALAPPDATA\Microsoft\Windows\Explorer\iconcache_*.db" -Force -ErrorAction SilentlyContinue |
        Remove-Item -Force -ErrorAction SilentlyContinue
    if (Get-Command wsreset.exe -ErrorAction SilentlyContinue) {
        Start-Process -FilePath "wsreset.exe" -WindowStyle Hidden -ErrorAction SilentlyContinue
    }

    # 12. Xoa log & lam moi DNS
    Write-Host "12. Xoa log & lam moi DNS..."
    Get-ChildItem -Path "$env:windir\Logs\CBS\*.log", "$env:windir\Panther\*.log" -Force -ErrorAction SilentlyContinue |
        Remove-Item -Recurse -Force -ErrorAction SilentlyContinue
    Clear-DnsClientCache -ErrorAction SilentlyContinue
    ipconfig /flushdns | Out-Null

    # 13. Don dia Windows (Disk Cleanup)
    Write-Host "13. Don dia Windows (Disk Cleanup)..."
    Start-Process -FilePath "cleanmgr.exe" -ArgumentList "/d $env:SystemDrive" -Wait -ErrorAction SilentlyContinue

    Write-Host "Hoan tat 13 buoc don dep." -ForegroundColor Green
}

# [C2] CAI APP KIEU NINITE (51 UNG DUNG - WINGET & WEB)
function Invoke-WingetBundle {
    Clear-Host
    Write-Host "=== CAI APP NHANH (51 UNG DUNG - WINGET & WEB) ===" -ForegroundColor Cyan

    $lastGroup = ""
    foreach ($app in $script:AppCatalog) {
        if ($app.Group -ne $lastGroup) {
            Write-Host ""
            Write-Host "--- [$($app.Group)] ---" -ForegroundColor Yellow
            $lastGroup = $app.Group
        }
        Write-Host ("  [{0,2}] {1,-54} ({2})" -f $app.Id, $app.Name, $app.Source)
    }

    Write-Host ""
    $pick = (Read-Host "Nhap so cach nhau boi dau phay (vd: 1,5,11,28,45), 'A' de cai tat ca, hoac Enter de quay lai").Trim()
    if ([string]::IsNullOrWhiteSpace($pick)) { return }

    $selectedIds = @()
    if ($pick -match '^(?i)a$') {
        $selectedIds = $script:AppCatalog | ForEach-Object { $_.Id }
    } else {
        foreach ($token in ($pick -split ',')) {
            $num = 0
            if ([int]::TryParse($token.Trim(), [ref]$num) -and $num -ge 1 -and $num -le $script:AppCatalog.Count) {
                if ($selectedIds -notcontains $num) { $selectedIds += $num }
            }
        }
    }

    if ($selectedIds.Count -eq 0) {
        Write-Host "Khong co muc hop le nao duoc chon." -ForegroundColor Red
        return
    }

    $hasWinget = [bool](Get-Command winget -ErrorAction SilentlyContinue)
    if (-not $hasWinget) {
        Write-Host "Khong tim thay winget. Cac muc (WinGet) se mo trang Web du phong." -ForegroundColor Yellow
    }

    foreach ($id in $selectedIds) {
        $app = $script:AppCatalog | Where-Object { $_.Id -eq $id }
        if (-not $app) { continue }

        if ($app.Source -eq "WinGet" -and $hasWinget -and $app.Winget) {
            Write-Host "[$($app.Id)] Dang cai $($app.Name) ($($app.Winget))..." -ForegroundColor Cyan
            winget install --id $app.Winget --exact --silent --accept-package-agreements --accept-source-agreements
            if ($app.ExtraWinget) {
                Write-Host "[$($app.Id)] Dang cai kem $($app.ExtraWinget)..." -ForegroundColor Cyan
                winget install --id $app.ExtraWinget --exact --silent --accept-package-agreements --accept-source-agreements
            }
        } else {
            Write-Host "[$($app.Id)] Mo trang tai $($app.Name): $($app.Url)" -ForegroundColor Green
            Start-Process $app.Url
        }
    }
}

# [C3] SUA LOI WIFI & SFC / DISM
function Invoke-RepairNetworkAndSystem {
    Write-Host "=== SUA LOI WI-FI & SFC / DISM ===" -ForegroundColor Cyan
    netsh winsock reset | Out-Null
    netsh int ip reset | Out-Null
    ipconfig /flushdns | Out-Null
    Get-NetAdapter -Physical | Where-Object { $_.MediaType -eq '802.11' -or $_.Name -like '*Wi-Fi*' } | ForEach-Object {
        Restart-NetAdapter -Name $_.Name -Confirm:$false -ErrorAction SilentlyContinue
    }
    Write-Host "Dang chay DISM RestoreHealth..." -ForegroundColor Yellow
    DISM /Online /Cleanup-Image /RestoreHealth
    Write-Host "Dang chay SFC /scannow..." -ForegroundColor Yellow
    sfc /scannow
}

# [C4] KIEM TRA BAN QUYEN WINDOWS & OFFICE + MAINBOARD
function Show-ActivationReport {
    Write-Host "=== KIEM TRA BAN QUYEN & PHAN CUNG ===" -ForegroundColor Cyan
    $os = Get-CimInstance Win32_OperatingSystem
    $bios = Get-CimInstance Win32_BIOS
    $board = Get-CimInstance Win32_BaseBoard

    Write-Host "OS        : $($os.Caption) (Build $($os.BuildNumber))"
    Write-Host "Mainboard : $($board.Manufacturer) $($board.Product)"
    Write-Host "BIOS      : $($bios.SMBIOSBIOSVersion)"

    $winAppId = "55c92734-d682-4d71-983e-d6ec3f16059f"
    $officeAppIds = @(
        "0ff1ce15-a989-479d-af46-f275c6370663",
        "59a52881-a989-479d-af46-f275c6370663"
    )

    $licenses = Get-CimInstance SoftwareLicensingProduct -Filter "ApplicationId='$winAppId' OR ApplicationId='$($officeAppIds[0])' OR ApplicationId='$($officeAppIds[1])'" |
        Where-Object { $_.PartialProductKey -ne $null -or $_.LicenseStatus -eq 1 }

    foreach ($lic in $licenses) {
        $cls = Get-LicenseClassification $lic
        $masked = Mask-PartialKey $lic.PartialProductKey
        Write-Host ("- {0} | Key: {1} | {2}" -f $lic.Name, $masked, $cls.State)
    }
}

# [C5] CHECK PHAN CUNG
function Show-HardwareReport {
    Write-Host "=== THONG TIN PHAN CUNG ===" -ForegroundColor Cyan
    $cpu = Get-CimInstance Win32_Processor | Select-Object -First 1
    $ram = Get-CimInstance Win32_PhysicalMemory
    $gpu = Get-CimInstance Win32_VideoController
    $disk = Get-PhysicalDisk
    $bios = Get-CimInstance Win32_BIOS
    $board = Get-CimInstance Win32_BaseBoard
    $bat = Get-CimInstance Win32_Battery -ErrorAction SilentlyContinue

    Write-Host "CPU       : $($cpu.Name) ($($cpu.NumberOfCores) cores / $($cpu.NumberOfLogicalProcessors) threads)"
    $totalRamGB = [math]::Round(($ram | Measure-Object Capacity -Sum).Sum / 1GB, 2)
    Write-Host "RAM       : $totalRamGB GB"
    foreach ($g in $gpu) { Write-Host "GPU       : $($g.Name)" }
    foreach ($d in $disk) {
        $sizeGB = [math]::Round($d.Size / 1GB, 1)
        Write-Host ("Disk      : {0} ({1}, {2} GB, Health: {3})" -f $d.FriendlyName, $d.MediaType, $sizeGB, $d.HealthStatus)
    }
    Write-Host "Mainboard : $($board.Manufacturer) $($board.Product)"
    Write-Host "BIOS      : $($bios.SMBIOSBIOSVersion) ($($bios.ReleaseDate))"
    if ($bat) {
        Write-Host "Battery   : Charge $($bat.EstimatedChargeRemaining)% | Status: $($bat.BatteryStatus)"
    } else {
        Write-Host "Battery   : Khong phat hien pin (Desktop / VM)"
    }
}

# [C6] AN TEN ICON DESKTOP
function Hide-DesktopIconLabels {
    Write-Host "=== AN TEN ICON DESKTOP ===" -ForegroundColor Cyan
    $desktop = [Environment]::GetFolderPath("Desktop")
    Get-ChildItem -Path $desktop -Filter "*.lnk" -ErrorAction SilentlyContinue | ForEach-Object {
        $shell = New-Object -ComObject WScript.Shell
        $sc = $shell.CreateShortcut($_.FullName)
        $targetDir = Split-Path $_.FullName
        $blankName = Join-Path $targetDir ([char]0x200B + ".lnk")
        if (-not (Test-Path -LiteralPath $blankName)) {
            $sc2 = $shell.CreateShortcut($blankName)
            $sc2.TargetPath = $sc.TargetPath
            $sc2.Arguments = $sc.Arguments
            $sc2.IconLocation = $sc.IconLocation
            $sc2.Save()
        }
    }
    Write-Host "Da tao ban sao shortcut ten rong (neu can, hay an file goc)." -ForegroundColor Yellow
}

# [B] BO QUA KIEM TRA WINDOWS 11 (TPM, RAM, CPU, SECURE BOOT, UEFI)
function Set-Win11BypassChecks {
    Write-Host "=== CAU HINH BO QUA KIEM TRA WINDOWS 11 ===" -ForegroundColor Cyan
    $setupKeys = @(
        "HKLM:\SYSTEM\Setup\MoSetup",
        "HKLM:\SYSTEM\Setup\LabConfig"
    )
    foreach ($k in $setupKeys) {
        if (-not (Test-Path $k)) { New-Item -Path $k -Force | Out-Null }
    }

    Set-ItemProperty -Path "HKLM:\SYSTEM\Setup\MoSetup" -Name "AllowUpgradesWithUnsupportedTPMOrCPU" -Value 1 -Type DWord
    Set-ItemProperty -Path "HKLM:\SYSTEM\Setup\LabConfig" -Name "BypassTPMCheck" -Value 1 -Type DWord
    Set-ItemProperty -Path "HKLM:\SYSTEM\Setup\LabConfig" -Name "BypassRAMCheck" -Value 1 -Type DWord
    Set-ItemProperty -Path "HKLM:\SYSTEM\Setup\LabConfig" -Name "BypassCPUCheck" -Value 1 -Type DWord
    Set-ItemProperty -Path "HKLM:\SYSTEM\Setup\LabConfig" -Name "BypassSecureBootCheck" -Value 1 -Type DWord

    Write-Host "Da ghi LabConfig (TPM, RAM, CPU, SecureBoot) & AllowUpgradesWithUnsupportedTPMOrCPU = 1." -ForegroundColor Green
    Write-Host "Luu y: UEFI/GPT van can dung chuan boot khi cai moi." -ForegroundColor Yellow
}

# BO MENU [1]..[17], [P], [A], [R]
function Invoke-PersonalizeAction([string]$Code) {
    $themePath = "HKCU:\Software\Microsoft\Windows\CurrentVersion\Themes\Personalize"
    $advPath   = "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced"
    $dwmPath   = "HKCU:\Software\Microsoft\Windows\DWM"

    switch ($Code.ToUpper()) {
        "1" {
            $cur = (Get-ItemProperty -Path $themePath -Name AppsUseLightTheme -ErrorAction SilentlyContinue).AppsUseLightTheme
            $val = if ($cur -eq 0) { 1 } else { 0 }
            Set-ItemProperty -Path $themePath -Name AppsUseLightTheme -Value $val
            Set-ItemProperty -Path $themePath -Name SystemUsesLightTheme -Value $val
        }
        "2" {
            $cur = (Get-ItemProperty -Path $themePath -Name EnableTransparency -ErrorAction SilentlyContinue).EnableTransparency
            Set-ItemProperty -Path $themePath -Name EnableTransparency -Value ($(if ($cur -eq 0) { 1 } else { 0 }))
        }
        "3" {
            $hex = (Read-Host "Nhap ma HEX (vd: 0078D4)").TrimStart('#')
            if ($hex -match '^[0-9A-Fa-f]{6}$') {
                $bgr = [Convert]::ToUInt32("FF" + $hex.Substring(4,2) + $hex.Substring(2,2) + $hex.Substring(0,2), 16)
                Set-ItemProperty -Path $dwmPath -Name AccentColor -Value $bgr -Type DWord
                Set-ItemProperty -Path $dwmPath -Name ColorPrevalence -Value 1 -Type DWord
            }
        }
        "4" {
            $cur = (Get-ItemProperty -Path $dwmPath -Name ColorPrevalence -ErrorAction SilentlyContinue).ColorPrevalence
            Set-ItemProperty -Path $dwmPath -Name ColorPrevalence -Value ($(if ($cur -eq 1) { 0 } else { 1 })) -Type DWord
        }
        "5" {
            $cur = (Get-ItemProperty -Path $themePath -Name ColorPrevalence -ErrorAction SilentlyContinue).ColorPrevalence
            Set-ItemProperty -Path $themePath -Name ColorPrevalence -Value ($(if ($cur -eq 1) { 0 } else { 1 })) -Type DWord
        }
        "6" {
            $img = Read-Host "Nhap duong dan anh nen"
            if (Test-Path -LiteralPath $img) {
                Add-Type -TypeDefinition @"
using System.Runtime.InteropServices;
public class Wallpaper {
    [DllImport("user32.dll", SetLastError = true)]
    public static extern bool SystemParametersInfo(int uAction, int uParam, string lpvParam, int fuWinIni);
}
"@
                [Wallpaper]::SystemParametersInfo(20, 0, $img, 3) | Out-Null
            }
        }
        "7" {
            $cur = (Get-ItemProperty -Path $advPath -Name TaskbarAl -ErrorAction SilentlyContinue).TaskbarAl
            Set-ItemProperty -Path $advPath -Name TaskbarAl -Value ($(if ($cur -eq 0) { 1 } else { 0 })) -Type DWord
        }
        "8" {
            $cur = (Get-ItemProperty -Path $advPath -Name ShowTaskViewButton -ErrorAction SilentlyContinue).ShowTaskViewButton
            Set-ItemProperty -Path $advPath -Name ShowTaskViewButton -Value ($(if ($cur -eq 0) { 1 } else { 0 })) -Type DWord
        }
        "9" {
            $cur = (Get-ItemProperty -Path $advPath -Name ShowSecondsInSystemClock -ErrorAction SilentlyContinue).ShowSecondsInSystemClock
            Set-ItemProperty -Path $advPath -Name ShowSecondsInSystemClock -Value ($(if ($cur -eq 1) { 0 } else { 1 })) -Type DWord
        }
        "10" {
            $clsidPath = "HKCU:\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32"
            New-Item -Path $clsidPath -Force | Out-Null
            Set-ItemProperty -Path $clsidPath -Name "(Default)" -Value ""
        }
        "11" {
            Set-ItemProperty -Path $advPath -Name HideFileExt -Value 0 -Type DWord
            Set-ItemProperty -Path $advPath -Name Hidden -Value 1 -Type DWord
        }
        "12" {
            $pcPath = "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\HideDesktopIcons\NewStartPanel"
            Set-ItemProperty -Path $pcPath -Name "{20D04FE0-3AEA-1069-A2D8-08002B30309D}" -Value 0 -Type DWord
        }
        "13" {
            $cur = (Get-ItemProperty -Path $advPath -Name EnableSnapLayouts -ErrorAction SilentlyContinue).EnableSnapLayouts
            Set-ItemProperty -Path $advPath -Name EnableSnapLayouts -Value ($(if ($cur -eq 0) { 1 } else { 0 })) -Type DWord
        }
        "14" {
            Stop-Service -Name DiagTrack -Force -ErrorAction SilentlyContinue
            Set-Service -Name DiagTrack -StartupType Disabled -ErrorAction SilentlyContinue
        }
        "15" {
            powercfg -duplicatescheme e9a42b02-d5df-448d-aa00-03f14749eb61 | Out-Null
        }
        "16" {
            Set-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\VisualEffects" -Name VisualFXSetting -Value 2 -Type DWord
        }
        "17" {
            Set-ItemProperty -Path "HKCU:\Software\Policies\Microsoft\Windows\Explorer" -Name DisableSearchBoxSuggestions -Value 1 -Type DWord -ErrorAction SilentlyContinue
        }
        "P" {
            Checkpoint-Computer -Description "WinToolkit Restore Point" -RestorePointType "MODIFY_SETTINGS"
        }
        "A" {
            foreach ($item in @("2","4","9","10","11","12","14","17")) {
                Invoke-PersonalizeAction $item
            }
        }
        "R" {
            Stop-Process -Name explorer -Force
        }
    }
}

# VONG LAP MENU CHINH
while ($true) {
    Clear-Host
    Write-Host @"
================ WIN TOOLKIT (ALL-IN-ONE) ================
[C1] Don rac 13 buoc (hoi Prefetch / Windows.old / Thung rac / Hibernate)
[C2] Cai app (51 app)    [C3] Fix Wi-Fi & SFC/DISM
[C4] Check license       [C5] Check phan cung
[C6] An ten icon         [B]  Bo qua kiem tra Win 11 (TPM/RAM/CPU/SecureBoot)

[GIAO DIEN & MAU SAC]
  [1] Doi che do Sang / Toi
  [2] Bat / Tat hieu ung Trong suot
  [3] Doi mau nhan Accent Color (HEX)
  [4] Bat / Tat mau nhan Title Bar & Vien
  [5] Bat / Tat mau nhan Start & Taskbar
  [6] Doi hinh nen Desktop

[TASKBAR & EXPLORER]
  [7] Doi vi tri Taskbar (Trai / Giua)
  [8] An / Hien Task View
  [9] Bat / Tat Giay tren dong ho
 [10] Chuot phai co dien (Win 11)
 [11] Hien duoi file & File an
 [12] Hien icon 'This PC'

[HE THONG & TOI UU]
 [13] Bat / Tat Snap Layouts
 [14] Tat Telemetry / DiagTrack
 [15] Bat Ultimate Performance
 [16] Best Performance (VisualFX)
 [17] Tat goi y Bing / Search Highlights

[TAC VU NHANH]
 [P] Tao System Restore Point
 [A] Chay bo khuyen dung (2,4,9,10,11,12,14,17)
 [R] Khoi dong lai Explorer
 [0] Thoat
==========================================================
"@
    $choice = (Read-Host "Chon").Trim().ToUpper()
    switch ($choice) {
        "0"  { return }
        "C1" { Invoke-DeepCleanup13Steps; Pause-Menu }
        "C2" { Invoke-WingetBundle; Pause-Menu }
        "C3" { Invoke-RepairNetworkAndSystem; Pause-Menu }
        "C4" { Show-ActivationReport; Pause-Menu }
        "C5" { Show-HardwareReport; Pause-Menu }
        "C6" { Hide-DesktopIconLabels; Pause-Menu }
        "B"  { Set-Win11BypassChecks; Pause-Menu }
        default { Invoke-PersonalizeAction $choice }
    }
}
