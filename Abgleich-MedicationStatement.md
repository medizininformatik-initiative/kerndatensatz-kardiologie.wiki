# MedicationStatement

Zuordnung von ATC-Codes zu Medikationsparametern des Datensatzes: [[ATC-Codes]]

ATC-Liste: https://www.gelbe-liste.de/atc

Übersicht über Datenitems basierend auf [Modul Kardiologie Datenitemliste im TMF-Sharepoint](https://tmfev.sharepoint.com/sites/tmf/mi-i/Taskforce%20Kerndatensatz/Forms/AllItems.aspx?FolderCTID=0x012000D312BC386D1A26438CBF0320272315D1&id=%2Fsites%2Ftmf%2Fmi-i%2FTaskforce%20Kerndatensatz%2F04_Erweiterungsmodule%2FModul_Kardiologie%2F03%20Datensatz&viewid=b90260c7-7e8b-44df-b193-adc6fb00fbe6)

## Diskussion 
### TOP1:
- Detailgrad der ATC-Codes
    - Lassen sich Oberkategorien anlegen? 
        - Grundsätzlich ja, evtl. in einzelnen Fällen nicht passend
            - Statine -> 
        - Dasselbe Medikament kann teils mehrere ATC Codes haben -> Prüfung der Liste durch Ärzte*
    > Versuchen in Fsh mit Include/Filter importieren (hierarchisches Codesystem)

### TOP2:
Unsere Frage ist, nimmt der Patient x Medikament:
MedicationStatement geeignet?
- Diskussion inwiefern und wie man es sinnvoll einschränken müsste, ohne Implementierbarkeitsprobleme zu erzeugen. 

Alternativvorschlag (FE):
- Anamnese-Observation zu Medikation anlegen -> Standort überlassen, wie das Feld befüllt wird (Arzt fragt oder erzeugen aus anderen Med-Daten)
    - ValueSet zur Verfügung stellen, die helfen, das Feld zu befüllen
    - Mapping von PZN,Hausliste,ATC o.ä. auf Observation-Eintrag

### TOP3 Generelle Erkenntnis: 
Ähnlich wie bei Diagnose ist die Frage, ob wir wirklich eine Diagnose haben oder eine Observation!
Hier ist die Frage, ob wir eine verordnetes Medikament haben oder die Angabe/Observation, dass ein Patient das Medikament erhält

---> Observation lässt frei, wo die Angabe herkommt! Standort hat Freiheit bei Implementierung, wir kriegen unsere Information.
Standorte haben bspw. KDS MedicationStatement und KDS Diagnose bereits implementiert und leiten daraus für das Modul Kardiologie ab, um z.B. Score-Berechnung oder anderweitige Nutzung im Rahmen der Kardiologie zu ermöglichen.

TODO: Zum nächsten Mal Observation anschauen!

## Diskussion vom 25.10.2024
Ziel: Angabe aus Anamnesefragebogen wie ACE-Hemmer ja/nein in einer FHIR-Ressource abzubilden.

- MedicationStatement eignet sich für unser Ziel:
  - Code --> ATC-ValueSet
  - informationSource
  - Date -> aktuelles Datum des Ausfüllens des Anamnesefragebogens

## Profil
Aktueller Stand unser Kardio-Diagnose:
https://simplifier.net/mii-erweiterungsmodul-kardiologie/mii_pr_kardio_medicationstatement