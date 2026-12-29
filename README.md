# DBA Automation – DBAD26

En simulerad databasdriftmiljö för kursen Automation och skripting.
Alla data, loggar och konfigurationsvärden är fiktiva. Ingen databashanterare behövs.

## Startfiler
- `logs/demo.log`: demonstrationslogg för lärarens exempel.
- `logs/database.log`: loggfil för studentens praktiska arbete.
- `config/database.conf`: simulerad konfiguration.
- `data/`: fiktiva CSV-filer för backupövningar.

## Körinstruktioner
Komplettera denna del med instruktioner för dina egna skript och playbooks under kursen.

### Övning 1 - Min egen logganalys
- Jag följde det vi gjorde på lektionen, satte upp en gh repo och kopplade till denna.
Skriptet följer samma mönster som övningen.
Genom att köra skriptet analyze-log så skapas, om ett sådant inte redan finns, en katalog med namnet reports.
Sedan läses loggen som heter database.log.
Där sökes efter ordet "ERROR" i de situation då det direkt föregås av siffror med mera i början av raden.
M.a.o. får vi endast träffar på loggar vars kommentar börjar på ERROR.
Träfflistan sparas i database-errors-filen som finns under katalogen reports.

### Övning 2 - konfigurationsuppgift
- jag skapade en skript, startade med shebang och skrev in sed-kommando som skulle utföra den föreslagna ändringen.
	Skriptet kan köras direkt från roten med bash

### Övning 3 -




Kör kommandon från projektets rotkatalog om inget annat anges.

Publicera aldrig autentiseringsuppgifter, känslig information eller verkliga personuppgifter.
