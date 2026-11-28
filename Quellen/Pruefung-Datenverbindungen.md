# HoopRate: Prüfung der Datenverbindungen (29.10.2026)

## Ergebnis
**Keine Freigabe bestätigt.** Die aktuelle technische Erreichbarkeit von NBA- und ESPN-Endpunkten belegt keine Erlaubnis zur systematischen automatisierten Verarbeitung oder Veröffentlichung. Auch bei privatem, nicht kommerziellem Einsatz ist die konkrete Nutzung der APIs nicht ausdrücklich freigegeben.

### Geprüfte Verbindungen im HoopRate-Code
- `https://site.api.espn.com/apis/site/v2/sports/basketball/nba/`: Scoreboard, Spielzusammenfassungen, Team-Leader, Kader, Verletzungen.
- `https://site.web.api.espn.com/apis/common/v3/sports/basketball/nba/statistics/byathlete`: historische Spielerdaten/Leaderboards.
- `https://cdn.nba.com/static/json/staticData/`: Spielplan und IDs.
- `https://cdn.nba.com/static/json/liveData/`: Play-by-Play.
- GitHub Pages: statisches Hosting, keine eigene Datenlizenz.

## Offizielle Quellen
- NBA Nutzungsbedingungen, Stand 13. Juli 2026: https://www.nba.com/termsofuse – insbesondere Abschnitte 1 und 9 (private/nichtkommerzielle Nutzung, Statistiken, Datensammlung, Play-by-Play).
- NBA Stats FAQ: https://www.nba.com/stats/help/faq – Statistiken sind nicht zum Download bereitgestellt, auch nicht für private oder akademische Zwecke.
- Disney Terms (allgemein): https://disneytermsofuse.com/english/ – Beschränkungen zur gewerblichen und automatisierten Nutzung.
- Disney TDM-Rechtevorbehalt: https://tv.disney.de/ki-text-und-data-mining-gesetzlich-beschrankt
- GitHub Pages: https://docs.github.com/de/site-policy/github-terms/github-terms-for-additional-products-and-features

## Bewertung
- **NBA-CDN:** Derivative Score-Verarbeitung und automatisierter Play-by-Play-Bezug sind durch die allgemeinen Bedingungen nicht eindeutig autorisiert. Keine pauschale Zusicherung für private Hobbyprojekte.
- **ESPN:** Keine ausdrückliche API-Nutzungslizenz für HoopRate verifiziert. Disneys allgemeine Bedingungen legen Zurückhaltung nahe. Die konkrete Anwendbarkeit auf die zugänglichen ESPN-Endpunkte ist nicht abschließend geklärt.
- **GitHub Pages:** Nichtkommerzielle Hobby-Website grundsätzlich vorgesehen; von Datenrechten unabhängig.
- Einzelne Tatsachen (Spieldatum, Ergebnis, Spielername) können anders zu beurteilen sein als eine systematische Datenbankübernahme bzw. API-Nutzung.

## Empfohlene Maßnahmen
1. **Keine Monetarisierung, Werbung oder Verbreitung als öffentliches Produkt** vor Klärung.
2. ESPN und NBA um **schriftliche Erlaubnis** für das beschriebene kleine, kostenfreie Hobbyprojekt bitten: automatischer Abruf abgeschlossener Spiele, Boxscores und Play-by-Play, Berechnung eigener Scores, GitHub-Pages-Veröffentlichung, kleiner Freundeskreis, ohne Werbung.
3. Bis zur Antwort keine rechtliche Sicherheit behaupten. Wer das Risiko vollständig vermeiden möchte, deaktiviert automatisierte Abrufe bis zur Freigabe.
4. Falls nötig, auf explizit lizenzierte Datenquellen umstellen; Quelle, Vollständigkeit und Scoring-Parität prüfen.
5. Rechtliche Prüfung durch fachkundige Beratung bei verbindlicher Freigabeentscheidung.

**Status:** Recherche abgeschlossen; **keine schriftliche Genehmigung eingeholt**. Kein Ersatz für Rechtsberatung.


---

# Kommunikationsstand und Nachfassen (28.11.2026)

## Status der Anfragen
- **NBA:** Die Anfrage zur schriftlichen Erlaubnis für automatisierte Abrufe von NBA-Statistiken und Play-by-Play-Daten für HoopRate ist nach dem zuletzt bekannten Stand noch offen. Eine schriftliche Genehmigung liegt nicht vor.
- **ESPN:** ESPN hat auf die Anfrage mit „Thank you“ geantwortet. Diese kurze Antwort ist **keine ausdrückliche Nutzungsfreigabe**. Die ESPN-Datenabrufe waren nach dem bisherigen Projektstand deaktiviert.
- **Projektbeschreibung gegenüber den Rechteinhabern:** HoopRate ist eine kostenlose, nicht kommerzielle und werbefreie GitHub-Pages-Seite ohne Nutzerkonten oder Abonnements: https://doitkrby.github.io/HoopRate/

## NBA-Nachfassentwurf
**Empfänger:** NBASTATS@NBA.com  
**Betreff:** Follow-up: Permission to access NBA statistics and play-by-play data for HoopRate

Hello NBA Stats Team,

I’m following up on my previous inquiry regarding permission to automatically retrieve NBA statistics and play-by-play data for my project, HoopRate.

HoopRate is a free, non-commercial website hosted on GitHub Pages. It is currently ad-free and does not require user accounts or subscriptions:

https://doitkrby.github.io/HoopRate/

Could you please let me know whether written permission can be granted for automated access to the relevant NBA statistics and play-by-play data for this project?

If there is a specific application process, data-use policy, API, or contact person I should follow, I would appreciate your guidance.

I would be happy to provide further details about the project and its intended use.

Thank you for your time and assistance.

Best regards,  
[Your name]

**Versandstatus:** Dieser Text wurde als Entwurf vorbereitet. Er wurde nicht versendet. Vor dem Versand ist zu prüfen, ob inzwischen eine Antwort der NBA eingegangen ist.

## Erinnerung / Push
- Für das Nachfassen war ursprünglich eine einmalige Erinnerung am 5.11.2026 eingerichtet.
- Die Erinnerung wurde laut Aufgabenprotokoll ausgeführt. Der Nutzer erhielt damals jedoch offenbar keine Push-Mitteilung; zeitlich fiel dies vor die Behebung des Push-Notification-Problems.
- Am 28.11.2026 wurde eine neue einmalige Push-Erinnerung für 18:10 Uhr (Europe/Berlin) mit dem obigen Nachfassentwurf eingerichtet. Die Einrichtung wurde vom Automationsdienst bestätigt; eine tatsächliche Zustellung der Push-Mitteilung ist damit nicht garantiert.
- **Nächster manueller Schritt:** NBA-Antworten prüfen und bei weiterhin ausstehender Antwort den obigen Entwurf versenden.

## Verbindlicher Projektstatus
Bis zu einer ausdrücklichen schriftlichen Freigabe darf HoopRate nicht als zur automatisierten Nutzung der NBA-/ESPN-Daten autorisiert betrachtet werden. Eine bloße Eingangsbestätigung („Thank you“) ist keine Freigabe.
