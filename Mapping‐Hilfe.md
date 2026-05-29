# Mapping-Hilfe(n)
Als Einstiegspunkt für die DIZe existiert die [Acribis-README]((https://github.com/medizininformatik-initiative/kerndatensatz-kardiologie/blob/main/Acribis-Studie-README.md)). Ein Mapping von Acribis Kernscore-Items auf FHIR-Profile sowie Hinweise zur Kodierung sind in der Mapping-Hilfe-Tabelle dokumentiert:

https://github.com/medizininformatik-initiative/kerndatensatz-kardiologie/blob/main/ACRIBiS_FHIR-KernscoresV4.1.1.2_Mapping.xlsx

<!-- - [ACRIBiS_FHIR-KernscoresV4.1.1.2_Mapping.xlsx](files/ACRIBiS_FHIR-KernscoresV4.1.1.2_Mapping.xlsx) (Datei wird in Q1/26 weiter ergänzt/präzisiert!) -->

> Bitte beachten: Auf Basis der in der Mapping-Hilfe angegebenen Codes und der FHIR-Profile sollten keine Anpassungen lokal in Primärsystemen o.ä. etablierter Kodierungen vorgenommen werden (bspw. LOINC-Codes aufeinander mappen - außer man weiß genau was man tut). Die Kodierungen wurden (unterstützt mit ärztlicher Expertise) ausgewählt und gesammelt, um als Hilfe bei der Suche vorhandener Daten zu dienen oder beim Anlegen neuer Ressourcen die Einträge standortübergreifend zu harmonisieren.

Eine kurze Anleitung zur Nutzung findet sich weiter unten auf dieser Wiki-Seite.

--> [MII-ZULIP-Chat](https://mii.zulipchat.com/#narrow/channel/505571-MII-KDS-Kardio) für Fragen und Feedback!
***

## Kurze Anleitung zur Nutzung der Mapping-Hilfe: 
Die Spalte B listet die im Acribis-Kernscores-Datensatz vorkommenden Parameter auf. Spalte M, N, O ordnen den Parameter jeweils zu verwendende FHIR-Profile, Datenelemente und Hinweise zu.

Unterschiedliche Herangehensweisen in den DIZen:

### Möglichkeit 1 - DIZ hat ausgefüllte Acribis-Anamnese-Fragebögen vorliegen und will die Daten in die FHIR-Profile bekommen:
  - → Nutzung der Mapping-Hilfe insbesondere Spalten K, L.
  - → Spalte L bildet SNOMED Codes ab, die verwendet werden können um im FHIR Profil zu bezeichnen, um was es sich beim im Profil angegebenen Wert handelt - ohne vom Fragebogen auf einen ICD-Code zu mappen und so den Eindruck zu erwecken die Diagnose wäre im eigenen Primärsystem vorhanden und so kodiert worden.
### Möglichkeit 2 - DIZ sucht zu eingeschlossenen Patenten die Angaben zu den Parametern in Acribis in den Routinedaten und will dann damit die FHIR-Profile befüllen. 
Hierfür insbesondere Spalte I, J für die zu suchenden Codes beachten - die aufgelisteten Codes sind Beispiele und die Auflistung wahrscheinlich nicht vollständig!
  - → Spalte I führt verschiedene Codes auf die verwendet werden können, um im System nach den zum Parameter gehörigen dokumentierten Angaben zum eingeschlossenen Patienten zu suchen.

## Datenausleitung für  die Acribis-Studie
Die für die Acribis-Studie auszuleitenden Datenitems der Acribis Kernscores werden in HL7 FHIR profiliert. Die Profilierung erfolgt, getrieben aus Acribis heraus, im MII KDS Erweiterungsmodul “Kardiologie“. Die Implementierung in den DIZen erfolgt im Rahmen von Acribis bereits vor KDS-Ballotierung, in sogenannter “Alpha-Version”.

Abbildung einer möglichen Datenausleitung:
<img width="1371" height="642" alt="Acribis_Datenausleitung_Übersicht_Nov25 drawio" src="https://github.com/user-attachments/assets/30bff6e9-df23-4874-85bf-4542e9d85d90" />

> Die Alpha-Version des Moduls verfügt noch nicht über einen Implementation Guide! Als Hilfe für das Mappen der vorliegenden Daten existiert eine tabellarische Übersicht mit Mapping der Kernscore-Items auf die entstehenden Profile.

## Was wird benötigt, um die Kernscores in FHIR abzubilden?
- Profile zur Abbildung der Parameter aus AcribisDS/Kernscores `(Stand: alpha.1 Release im Oktober erfolgt; Überarbeitungen als alpha.2 Anfang Dezember)`
  - bilden in der alpha-version die [AcribisDS Kernscore Items](https://acribis.atlassian.net/wiki/spaces/Acribis/pages/92241935) ab
- Profile zu Follow-Up Items / Follow-Up Questionnaire `(Stand: QN existiert; Examples in Arbeit)`
  - Der Fragebogen wurde im WP2 überarbeitet. Questionnaire-Resosurce wird in alpha.2-Version des KDS Moduls enthalten sein.
- Profile zu PRO Fragebögen `(Stand: Ballotierung 2026er Version läuft, im Modul PRO)`
  - EQ5D5L
  - PROMIS-29
- Profile zu EKG Metadaten `Stand (bald durch Acribis-Beteiligte in Arbeit)`
  - EKG-Untergruppe muss sich finden; Sollten ab Q4/25 erarbeitet werden.

## Weitere Links:

- [Releases siehe Simplifier](https://simplifier.net/MII-Erweiterungsmodul-Kardiologie/~releases)
- [Profile im Simplifier](https://simplifier.net/MII-Erweiterungsmodul-Kardiologie/~introduction)
- [KDS Kardiologie Projekt auf Github](https://github.com/medizininformatik-initiative/kerndatensatz-kardiologie/tree/main)