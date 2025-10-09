# FHIR Profil Übersicht

> Aktuelle [Releases siehe Simplifier](https://simplifier.net/MII-Erweiterungsmodul-Kardiologie/~releases)

> Fragen, Feedback, Überarbeitungsbedarf bzw. Diskussion im [MII-ZULIP-Chat des Kardio Moduls](https://mii.zulipchat.com/#narrow/channel/505571-MII-KDS-Kardio).

## Materialien
Als Einstiegspunkt und erste Übersicht für die DIZe existiert diese Wiki-Seite sowie die Acribis-README:

- [kerndatensatz-kardiologie/Acribis-Studie-README.md at main · medizininformatik-initiative/kerndatensatz-kardiologie](https://github.com/medizininformatik-initiative/kerndatensatz-kardiologie/blob/main/Acribis-Studie-README.md) 

Des Weiteren ist ein Mapping von Acribis Kernscore-Items auf die FHIR-Profile sowie einige Hinweise zur Kodierung in der Mapping-Hilfe-Tabelle zu finden:
- [ACRIBiS_FHIR-KernscoresV4.1.1.2_Mapping.xlsx at main · medizininformatik-initiative/kerndatensatz-kardiologie](https://github.com/medizininformatik-initiative/kerndatensatz-kardiologie/blob/main/ACRIBiS_FHIR-KernscoresV4.1.1.2_Mapping.xlsx)  

> Bitte beachten: Auf Basis der in der Mapping-Hilfe angegebenen Codes und der FHIR-Profile sollten keine Anpassungen lokal in Primärsystemen o.ä. etablierter Kodierungen vorgenommen werden (bspw. LOINC-Codes aufeinander mappen - außer man weiß genau was man tut). Die Kodierungen wurden (unterstützt mit ärztlicher Expertise) ausgewählt und gesammelt, um als Hilfe bei der Suche vorhandener Daten zu dienen oder beim Anlegen neuer Acribis-Ressourcen die Einträge standortübergreifend zu harmonisieren (siehe [Kontext](https://github.com/medizininformatik-initiative/kerndatensatz-kardiologie/wiki/Mapping%E2%80%90Hilfe/_edit#kontext---datenausleitung-f%C3%BCr--die-acribis-studie)).

Weitere Links:

- [Profile im Simplifier](https://simplifier.net/MII-Erweiterungsmodul-Kardiologie/~introduction)

- [KDS Kardiologie Projekt auf Github](https://github.com/medizininformatik-initiative/kerndatensatz-kardiologie/tree/main)

## Kontext - Datenausleitung für  die Acribis-Studie
Die für die Acribis-Studie auszuleitenden Datenitems zu den Acribis Kernscores werden, als Teil des MII Kerndatensatzes, in HL7 FHIR profiliert. Die Profilierung erfolgt, getrieben aus Acribis heraus, im MII KDS Erweiterungsmodul “Kardiologie“. Die Implementierung in den DIZen erfolgt im Rahmen von Acribis bereits vor KDS-Ballotierung, in sogenannter “Alpha-Version”.

Die Alpha-Version des Moduls ist noch nicht in einem Implementation Guide beschrieben! Als Hilfe für das Mappen der vorliegenden Daten auf die für die Auswertung/Analyse angedachten FHIR-Profile ist unten auf dieser Seite eine tabellarische Übersicht (“FHIR-Mapping”) auf die entstehenden Profile verfügbar.

Kurze Anleitung zur Nutzung der Mapping-Hilfe: 
Die Spalte B listet die im Acribis-Kernscores-Datensatz vorkommenden Parameter auf. Spalte M, N, O ordnen den Parameter jeweils zu verwendende FHIR-Profile, Datenelemente und Hinweise zu.

Unterschiedliche Herangehensweisen in den DIZen:

- Möglichkeit 1 - DIZ hat ausgefüllte Acribis-Anamnese-Fragebögen vorliegen und will die Daten in die FHIR-Profile bekommen:
  - → Nutzung der Mapping-Hilfe insbesondere Spalten K, L.
  - → Spalte L bildet SNOMED Codes ab, die verwendet werden können um im FHIR Profil zu bezeichnen, um was es sich beim im Profil angegebenen Wert handelt - ohne vom Fragebogen auf einen ICD-Code zu mappen und so den Eindruck zu erwecken die Diagnose wäre im eigenen Primärsystem vorhanden und so kodiert worden.
- Möglichkeit 2 - DIZ sucht zu eingeschlossenen Patenten die Angaben zu den Parametern in Acribis in den Routinedaten und will dann damit die FHIR-Profile befüllen. Hierfür insbesondere Spalte I, J für die zu suchenden Codes beachten - die aufgelisteten Codes sind Beispiele und die Auflistung wahrscheinlich nicht vollständig!
  - → Spalte I führt verschiedene Codes auf die verwendet werden können, um im System nach den zum Parameter gehörigen dokumentierten Angaben zum eingeschlossenen Patienten zu suchen.

## Übersicht der entstehenden Profile:
- Profile zur Abbildung der Parameter aus AcribisDS/Kernscores `(Stand: in Arbeit, siehe später Releases in Simplifier)`
  - bilden in der alpha-version die [AcribisDS Kernscore Items](https://acribis.atlassian.net/wiki/spaces/Acribis/pages/92241935) ab
- Profile zu Follow-Up Items / Follow-Up Questionnaire `(Stand: fehlt noch)`
  - derzeit Überarbeitung und Prüfung des FU-Fragebogens in WP2
- Profile zu PRO Fragebögen `(Stand: in Arbeit/Ballotierung 2026er Version läuft, im Modul PRO)`
  - Fragebögen: 
    - EQ5D5L
    - PROMIS
- Profile zu EKG Metadaten `Stand (bald durch Acribis-Beteiligte in Arbeit)`
  - werden ab Q4/25 erarbeitet