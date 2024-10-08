# MedicationStatement

Zuordnung von ATC-Codes zu Medikationsparametern des Datensatzes: [[ATC-Codes]]

ATC-Liste: https://www.gelbe-liste.de/atc

Übersicht über Datenitems basierend auf [Modul Kardiologie Datenitemliste im TMF-Sharepoint](https://tmfev.sharepoint.com/sites/tmf/mi-i/Taskforce%20Kerndatensatz/Forms/AllItems.aspx?FolderCTID=0x012000D312BC386D1A26438CBF0320272315D1&id=%2Fsites%2Ftmf%2Fmi-i%2FTaskforce%20Kerndatensatz%2F04_Erweiterungsmodule%2FModul_Kardiologie%2F03%20Datensatz&viewid=b90260c7-7e8b-44df-b193-adc6fb00fbe6)

## Diskussion 
- Herkunft der Information relevant?   
  --> evtl. Elemente: informationSource, derivedFrom
- Wie ist das Medikament sinnvoll anzugeben? MedReference oder Code..
  - [KDS MedicationStatement](https://simplifier.net/packages/de.medizininformatikinitiative.kerndatensatz.medikation/2.0.0/files/2114321) schreibt bereits vor, dass entwender PZN, ATCde oder ATCen vorhanden sein soll. Grenzen wir das weiter ein? 
  - Ein Preferred oder Example ValueSet für das Element ATCde ist nicht ohne weiteres hinterlegbar, da bereits ATC als "required" hinterlegt ist.
- Es wäre möglich für die MedicationReference das Medication-Profil weiter zu spezifizieren. 
  - [Medication](https://simplifier.net/packages/hl7.fhir.r4.core/4.0.1/files/82423)-Reference statt Code zulassen?

## Profil
Aktueller Stand unser Kardio-Diagnose:
https://simplifier.net/mii-erweiterungsmodul-kardiologie/mii_pr_kardio_medicationstatement