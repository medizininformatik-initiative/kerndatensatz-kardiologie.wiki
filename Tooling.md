# Sammlung von Tipps und Tricks für die technische Umsetzung

## Hilfreiche Online-Editoren oder Links
- FSH <--> FHIR: https://fshschool.org/FSHOnline/#/
- FSH <--> Simplifier Display: https://simplifier.net/fsh
- QuickReference-Sheet: https://hl7.org/fhir/uv/shorthand/FSHQuickReference.pdf
- [FSH School Docs](https://fshschool.org/docs/sushi/)
- [FSH Language Specification](https://hl7.org/fhir/uv/shorthand/)
- [FHIR Sample-IG Project](https://fshschool.org/docs/sushi/)
- [MII KDS Packages on Simplifier](https://simplifier.net/organization/koordinationsstellemii/~packages)

## Aktualisieren von Dependencies im Simplifier
Falls über die im Sushi-Projekt enthaltene Konfigurationsdatei "sushi-config.yaml" neue Dependencies hinzugefügt werden, werden diese **NICHT** automatisch auch im Simplifier hinzugefügt. Im Folgenden Screenshots ist zu sehen, dass man die Dependencies im Simplifier über einen Klick auf den Button "Restore" aktualisieren kann. (siehe [FHIR-Forum](http://community.fhir.org/t/simplifier-net-some-canonical-urls-could-not-be-resolved/4287))
![image](https://github.com/user-attachments/assets/b4213394-de58-4e80-ace9-db5dc92e745e)

## Bei der Angabe eines Parent in einem .fsh-File muss der Profilname ("Profile") des Parent-Profils angegeben werden!
Profile: MII_PR_Kardio_Patient  <-- Profilname  
Id: mii-pr-kardio-patient  
Parent: MII_PR_Person_Patient  

Den Profilnamen kann man u.a. in der 1. Zeile der Baumansicht in der [Profilübersicht](https://simplifier.net/MII-Basismodul-Person-2024/MII_PR_Person_Patient/~overview) eines Profils finden.

## Einrichtung des Firely Terminals
- Installieren von [.NET](https://learn.microsoft.com/en-us/dotnet/core/install/linux-scripted-manual#scripted-install):
    - `wget https://dot.net/v1/dotnet-install.sh -O dotnet-install.sh`
    - `chmod +x ./dotnet-install.sh`
    - `./dotnet-install.sh --version latest`
    - Set Path:
        - Open `sudo nano /etc/profile` (system-wide) or local `nano ~/.bash_profile` or `nano ~/.bashrc` or `nano ~/.profile`
        - At the end add line `export DOTNET_ROOT=$HOME/.dotnet`
        - At the end add line `export PATH=$PATH:$DOTNET_ROOT:$DOTNET_ROOT/tools`
        - Apply changes: `source <file>`
- Installieren des [Firely Terminals](https://docs.fire.ly/projects/Firely-Terminal/getting_started/InstallingFirelyTerminal.html):
    - `dotnet tool install -g firely.terminal`
- Installation eines Packages (mit Inflation): 
    - `fhir install de.medizininformatikinitiative.kerndatensatz.person@2024.0.0`
- Terminal Befehl für bereits installierte Packages: 
    - `fhir inflate --package de.medizininformatikinitiative.kerndatensatz.person@2024.0.0 --snapshot --expand --force`

## Fehlermeldung "XY is missing a snapshot"
Variante 0:  
`fhir inflate-cache`  
Variante 1:  
`rm -r ~/.fhir/packages/de.gematik.isik#5.1.3`  
`fhir install de.gematik.isik@5.1.3`  
Variante 2:  
- Go to ~/.fhir/packages and inflate the necessary package
- e.g. `fhir inflate --package de.medizininformatikinitiative.kerndatensatz.person@2024.0.0 --snapshot --expand --force`
Variante 3:
- Oftmals sind die veröffentlichten Pakete einfach unvollständig oder kaputt oder referenzieren Versionen die es nie gab, wie r4-core@4.0.0. Einfachste Lösung ist dann auf Simplifier das Package (mit Snapshots) manuell herunterzuladen und in ~/.fhir/packages/ in den zugehörigen Ordner zu entpacken.

> If you have problems downloading or inflating, consider updating Firely.FHIR (see https://simplifier.net/downloads/firely-terminal)