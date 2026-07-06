## Mapping-Hilfe(n)

Ein Mapping von Acribis Kernscore-Items auf FHIR-Profile sowie Hinweise zur Kodierung sind in der Mapping-Hilfe-Tabelle dokumentiert:

Link zur [MAPPING-TABELLE](https://github.com/medizininformatik-initiative/kerndatensatz-kardiologie/blob/8fd68f0f85b2bf185f858066ef4114d80d64e274/Mapping_ACRIBiSKernscoresV4.1.1.2_to_FHIR_alpha3.xlsx) im [Repo](https://github.com/medizininformatik-initiative/kerndatensatz-kardiologie).

### Wozu dient die vorliegende Kodierung?
Die bereitgestellten Codes haben ausschließlich zwei Aufgaben:

1. Suchhilfe: Sie dienen als Unterstützung, um bereits vorhandene Daten in den eigenen Systemen schneller und gezielter zu finden.

2. Harmonisierung: Sie helfen dabei, beim Anlegen neuer Ressourcen die Einträge über alle Standorte hinweg einheitlich (harmonisiert) zu gestalten.

Als Einstiegspunkt für die DIZe existiert die [Acribis-README](https://github.com/medizininformatik-initiative/kerndatensatz-kardiologie/blob/main/Acribis-Studie-README.md). Fragen und Feedback via [MII-ZULIP-Chat](https://mii.zulipchat.com/#narrow/channel/505571-MII-KDS-Kardio).

---
## Kurze Anleitung zur Nutzung der Mapping-Hilfe
> Die Alpha-Version des Moduls verfügt noch nicht über einen Implementation Guide! Als Hilfe für das Mappen der vorliegenden Daten existiert eine tabellarische Übersicht mit Mapping der Kernscore-Items auf die entstehenden Profile.
Die Tabelle listet die Parameter des Acribis-Kernscores-Datensatz auf. Zu jedem Parameter werden zu verwendende FHIR-Profile, Datenelemente, Mapping-"Regeln" und Hinweise aufgeführt (insbesondere Spalten M, N, O).

### Datenbefüllung der FHIR-Profile (Acribis)
Hier werden die zwei primären Wege beschrieben, wie Daten aus dem Datenintegrationszentrum (DIZ) in die FHIR-Profile überführt werden können.

Möglichkeit 1: Datenquelle liegt als ausgefüllter Fragebogen vor
**Szenario**: Das DIZ hat bereits ausgefüllte Acribis-Anamnese-Fragebögen vorliegen und möchte diese Daten in die FHIR-Profile übertragen.

**Vorgehen**: Nutzung der Mapping-Hilfe, insbesondere der Spalten K und L.

**Funktion**: Diese Spalten bilden SNOMED-CT-Codes ab.

**Vorteil/Hintergrund**: Die SNOMED-Codes dienen dazu, im FHIR-Profil exakt zu beschreiben, um welchen Wert aus dem Fragebogen es sich handelt. Dadurch wird das direkte Mapping vom Fragebogen auf einen ICD-Code vermieden.

⚠️ **Wichtiger Hinweis**: Durch diesen Weg wird nicht fälschlicherweise der Eindruck erweckt, die entsprechende Diagnose sei so im eigenen Primärsystem vorhanden und dort originär kodiert worden.

Möglichkeit 2: Datenquelle sind die klinischen Routinedaten
**Szenario**: Das DIZ sucht zu bereits eingeschlossenen Patienten die entsprechenden Parameterwerte direkt in den klinischen Routinedaten, um damit die FHIR-Profile zu befüllen.

- **Vorgehen**: Nutzung der Mapping-Hilfe, insbesondere der Spalten I und J.

- **Funktion**: Diese Spalten enthalten die relevanten Codes für die Datensuche im Primärsystem.

💡 **Achtung bei der Suche**: Die in den Spalten I und J aufgelisteten Codes sind lediglich Beispiele. Die Auflistung ist höchstwahrscheinlich nicht vollständig und muss ggf. für das eigene System ergänzt werden!

## Datenausleitung für  die Acribis-Studie
Die für die Acribis-Studie auszuleitenden Datenitems der Acribis Kernscores werden in HL7 FHIR profiliert. Die Profilierung erfolgt, getrieben aus Acribis heraus, im MII KDS Erweiterungsmodul “Kardiologie“. Die Implementierung in den DIZen erfolgt im Rahmen von Acribis bereits vor KDS-Ballotierung, in sogenannter “Alpha-Version”.

Abbildung einer möglichen Datenausleitung:
<img width="1371" height="642" alt="Acribis_Datenausleitung_Übersicht_Nov25 drawio" src="https://github.com/user-attachments/assets/30bff6e9-df23-4874-85bf-4542e9d85d90" />

## Weitere Links:
- [Releases im Simplifier](https://simplifier.net/MII-Erweiterungsmodul-Kardiologie/~releases)