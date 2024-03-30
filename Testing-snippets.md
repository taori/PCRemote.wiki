& .\publishapk.ps1 -PublishFilePath C:\"Program Files (x86)"\Amusoft\"PC Remote"\web\wwwroot\app.apk

& .\createMSIFast.ps1 -Configuration Fresh -Version 3.0.4 -OpenExplorer $true -OpenMsi $false