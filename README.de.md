<div align="center">

# Artalex

**KI-Agenten durchlaufen denselben Change-Prozess wie Ihre Admins.**

Ein Gate vor der Ausführung für KI-Agenten im regulierten Betrieb.

[So funktioniert es](docs/how-it-works.md) · [Nachweise](docs/evidence.md) · [English](README.md)

</div>

---

## Warum

In Deutschland gilt: Was nicht nachgewiesen ist, ist nicht passiert.

Wer in einer regulierten Umgebung einen Produktionsserver neu startet, braucht einen Change-Eintrag und eine unabhängige Freigabe. Ein Tool-Aufruf eines KI-Agenten hat standardmäßig weder das eine noch das andere. Ein Prompt wie „keine Änderungen ohne Erlaubnis“ ist ein Wunsch, keine Kontrolle. Genau deshalb zögern Betriebsteams in Banken, Versicherungen, Krankenhäusern und kritischen Infrastrukturen, Agenten an die Produktion zu lassen.

## Ein Beispiel

Es ist 5 Uhr morgens bei Stadtwerken, die eine Großstadt mit Strom und Trinkwasser versorgen und unter die Regeln für kritische Infrastrukturen (KRITIS) fallen. Die Zählerdatenplattform verarbeitet keine Messwerte mehr, der Admin in Rufbereitschaft schläft noch. Ein KI-Agent hat die Ursache gefunden und will den produktiven Applikationsserver neu starten.

Ohne Gate hat der Agent entweder die Schlüssel und tut es einfach, ohne dass bei der nächsten Prüfung etwas belegbar ist, oder er hat keinen Zugriff, und das Problem wartet bis zum Morgen. Mit Artalex wird der Neustart ein normaler Change: Ein Change-Eintrag wird angelegt, eine unabhängige Person gibt ihn vom Handy aus frei, die Aktion läuft mit einem Einmal-Credential, der Zustand des Servers wird geprüft, und der ganze Ablauf steht im Nachweisbericht. Die Stadtwerke und das Szenario sind zur Veranschaulichung erfunden.

## Was Artalex tut

Artalex sitzt zwischen dem KI-Agenten und den Systemen, die er bedient. Jeder Tool-Aufruf des Agenten läuft durch Artalex, bevor irgendetwas ausgeführt wird.

- **Vor der Ausführung entscheiden.** Jeder Aufruf wird gegen deterministische Change-Regeln geprüft. Was die Regeln nicht kennen, wird abgelehnt.
- **Vier-Augen-Prinzip beibehalten.** Produktive Changes warten auf eine unabhängige menschliche Freigabe. Weder der Agent noch die Person, für die er handelt, kann den eigenen Change freigeben.
- **Zugangsdaten pro Aktion.** Ein freigegebener Change erhält ein Einmal-Credential nur auf dem Ausführungsweg. Der Agent sieht es nie.
- **Ergebnis prüfen.** Nach der Aktion prüft Artalex, ob das Zielsystem den erwarteten Zustand hat.
- **Nachweise statt Versprechen.** Jede Entscheidung landet in einem manipulationserkennbaren, hash-verketteten Audit-Log. Ein Nachweisbericht fasst ihn für Change-Reviews und Prüfungen zusammen.

```mermaid
flowchart LR
    A["KI-Agent"] -->|Tool-Aufruf| G{"Artalex<br/>Change-Gate"}
    G -->|nur lesen| R["Erlauben und protokollieren"]
    G -->|geringes Risiko| S["Standard-Change<br/>vorab freigegeben"]
    G -->|Produktion| N["Normaler Change<br/>Vier-Augen-Freigabe"]
    G -->|gefährlich oder unbekannt| D["Ablehnen mit Begründung"]
    S --> C["Einmal-Credential"]
    N -->|freigegeben| C
    R --> T["Zielsystem"]
    C --> T
    T --> V["Ergebnis prüfen"]
    V --> E[("Audit-Log und<br/>Nachweisbericht")]
```

| Entscheidung | Beispiel | Was passiert |
|---|---|---|
| **Erlauben** | Status oder Logs lesen | Läuft sofort und wird protokolliert |
| **Standard-Change** | Testinstanz im Wartungsfenster neu starten | Change-Eintrag, Einmal-Credential, Prüfung, keine Wartezeit |
| **Normaler Change** | Produktivinstanz neu starten | Wartet auf eine unabhängige Freigabe, dann Ausführung |
| **Ablehnen** | Freie Shell auf Produktion | Blockiert mit Begründung der Regel; ein Mensch übernimmt |

Mehr dazu: [So funktioniert es](docs/how-it-works.md) und [Was die Nachweise zeigen](docs/evidence.md) (beide auf Englisch).

## Für wen

Betriebs- und Plattformteams in regulierten Organisationen in Deutschland, Österreich und der Schweiz, die KI-Agenten für Change-Arbeit einsetzen wollen, ohne ihren Change-Prozess aufzugeben: KRITIS-Betreiber, Finanzinstitute unter DORA und Organisationen, die sich auf NIS2 vorbereiten.

Artalex ist für Agenten gebaut, die das Model Context Protocol (MCP) sprechen, etwa Claude Code, und für Cloud-Agentenplattformen, die einen entfernten MCP-Server aufrufen. Freigaben erfolgen in der eigenen Konsole. Eine Anbindung an ServiceNow ist gegen Vertragsfixtures und einen eigenständigen Labor-Emulator getestet, noch nicht gegen eine echte ServiceNow-Instanz.

## Gestaltungsprinzipien

- **Standardmäßig ablehnen.** Keine Regel, keine Ausführung.
- **Deterministische Regeln, keine KI in der Entscheidung.** Das Gate fragt kein Modell, ob ein Change sicher ist.
- **Funktionstrennung nach Identität, nicht nach Rollenbezeichnung.** Antragsteller, Verantwortlicher und Freigebender werden als verschiedene Personen geprüft.
- **Keine dauerhaften Schlüssel für Agenten.** Direkte Zugangsdaten gehören nicht in die Agentenumgebung; Artalex steuert die Aufrufe, die durch das Gate laufen.
- **Nachweise mit klar benannten Grenzen.** Das Log ist manipulationserkennbar; mit externen Checkpoints und einem Witness werden Änderungen, Kürzungen und Austausch bis zum letzten Anker erkennbar.
- **Keine Bewertung von Personen.** Artalex hält fest, was passiert ist, nicht wie gut jemand arbeitet.
- **Für Linux im eigenen Rechenzentrum.** Ausgerichtet auf RHEL, SLES und Ubuntu LTS, einschließlich Offline-Installation.

## Was Artalex nicht behauptet

- Artalex macht niemanden „NIS2-konform“, „DORA-konform“ oder „AI-Act-konform“. Es liefert technische Nachweise, die Ihre Prüfer bewerten. Das Control-Mapping ist ein Entwurf und nicht geprüft.
- Artalex steuert nur Aufrufe, die durch das Gate laufen. Ein Agent mit eigenen SSH- oder Admin-Zugangsdaten kann jedes Gate umgehen.
- Eine unabhängige Change-Freigabe verlangt DORA (RTS 2024/1774, Art. 17 Abs. 1 lit. b), und die FINMA nennt sie als Beispielkontrolle. NIS2 und der AI Act schreiben das Vier-Augen-Prinzip als solches nicht vor.

## Stand

Frühe Phase. Gate, Freigabeablauf, Audit-Log und Nachweisbericht funktionieren durchgängig in Tests und in Laborläufen auf Rocky Linux 9. Artalex ist noch nicht in einer Kundenumgebung qualifiziert, und es gibt noch keine Produktivinstallationen.

## Über dieses Repository

Dieses Repository erklärt das Ziel und die Grundidee von Artalex. Quellcode, Policy-Pakete, Tests und Installer sind proprietär und liegen in einem privaten Repository. Nichts hier ist dafür gedacht, in ein anderes Projekt übernommen zu werden.

Entstanden als Ein-Tages-Prototyp beim Cursor x Sandbox Hackathon in Stuttgart am 7. November 2026.

Interesse an einem Pilotprojekt oder einem Gespräch? Kontakt über das GitHub-Profil von [@ahuray](https://github.com/ahuray).

## Lizenz

Alle Rechte vorbehalten. Sie dürfen dieses Repository lesen. Jede andere Nutzung bedarf einer schriftlichen Genehmigung. Siehe [LICENSE](LICENSE).
