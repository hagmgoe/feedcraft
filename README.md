# FeedCraft

RSS-/Atom-Feeds in WordPress abonnieren, per Regeln filtern, Kategorien zuweisen und automatisch als Beiträge veröffentlichen – jeder Beitrag wird klar als **externe Quelle** gekennzeichnet.

> **Status:** Version 0.6.0 (frühe Entwicklungsversion). Lizenz: GPL-2.0-or-later, ohne Premium-Sperren.

## Funktionen

- **Abo-Assistent:** Website- oder Feed-URL eingeben → Feed wird automatisch gefunden (Autodiscovery), Vorschau der Einträge, Filter und Kategorien direkt beim Abonnieren festlegen.
- **Formate:** RSS 2.0, RSS 1.0/RDF, Atom 1.0 (XXE-sicher, Größen- und Mengenlimits).
- **Regeln pro Feed:** mehrere Regeln mit eigenem Regex-Filter (Muss treffen / Darf nicht treffen), eigener Kategorie, Bereich (Titel/Text/beides). Modus „alle passenden“ oder „erste passende“ Regel.
- **Stichwort-Filter global:** „Muss enthalten“ / „Darf nicht enthalten“ (kommagetrennt), maximales Alter.
- **Veröffentlichung:** Entwurf / Ausstehend / Veröffentlicht, Auszug oder Volltext als Gutenberg-Blöcke, Bild aus dem Feed.
- **Kennzeichnung:** Rahmen um den externen Inhalt, Hinweis „Externer Inhalt · Quelle: domain.tld“ und Quellenangabe mit Domäne und vollständiger URL unter dem Inhalt.
- **Zuverlässiger Betrieb:** Job-Queue mit Lease/Fencing, Wiederholungen mit Backoff (15 min → 24 h), `ETag`/`Last-Modified`, `Retry-After`, Duplikaterkennung, Protokoll.
- **Sicherheit:** SSRF-Schutz (nur http/https, Port-Whitelist, keine privaten/reservierten IPs, jede Weiterleitung wird geprüft), Capabilities pro Funktion, Eingabevalidierung, maskierte Logs.
- **OPML** Import/Export, Ordner mit vererbten Einstellungen, Feeds löschen (Beiträge bleiben erhalten).

## Was du brauchst

### Zum Betrieb (WordPress-Seite)

| Anforderung | Details |
|---|---|
| WordPress | 6.7 oder neuer |
| PHP | 8.2 oder neuer mit den Erweiterungen `simplexml`, `libxml`, `mbstring`, `json` |
| Datenbank | MySQL oder MariaDB mit `utf8mb4` (von WordPress verwendet) |
| Ausgehende Verbindungen | Der Server muss `http(s)` zu den Feed-Adressen öffnen dürfen |
| Cron | WP-Cron oder – besser – ein echter Cronjob, der `wp-cron.php` jede Minute aufruft |
| Rechte | Administrator-Konto (erhält alle `feedcraft_*`-Rechte bei der Aktivierung) |

Optional: das Plugin *Action Scheduler* (wird automatisch genutzt, falls vorhanden). Ohne läuft die Queue über WP-Cron.

### Zur Entwicklung

| Werkzeug | Wofür |
|---|---|
| Git und ein GitHub-Konto | Versionsverwaltung, Releases, CI |
| PHP 8.2+ und [Composer](https://getcomposer.org/) | Tests (`composer install && composer test`) |
| Docker (z. B. Docker Desktop) und Node.js | Lokale WordPress-Testumgebung mit `wp-env` |

## Installation

### Variante A – fertige ZIP-Datei (empfohlen)

1. Unter **Releases** auf GitHub die Datei `feedcraft-<version>.zip` herunterladen (oder lokal mit `bash bin/build-zip.sh` bauen).
2. In WordPress: **Plugins → Installieren → Plugin hochladen**, ZIP auswählen, **Aktivieren**.
3. Im Menü erscheint **FeedCraft**.

### Variante B – aus dem Repository

```bash
cd wp-content/plugins
git clone https://github.com/<DEIN-USER>/feedcraft.git
```

Danach in WordPress aktivieren. Das Plugin braucht zur Laufzeit keine Composer-Pakete.

## Schnellstart

1. **FeedCraft** öffnen → unter **Feed abonnieren** eine Adresse eintragen, z. B. `https://wordpress.org/news/`.
2. **Feed suchen & Vorschau** klicken.
3. Regeln anlegen (optional) und mit **Regeln an der Vorschau testen** prüfen.
4. **Auto-Publish** und **Beitragsstatus** wählen (Standard: nur speichern, nichts veröffentlichen).
5. **Feed abonnieren**. Der erste Abruf läuft sofort, danach im gewählten Intervall.

Details zu Filtern und Regex: [docs/FILTER-UND-REGELN.md](docs/FILTER-UND-REGELN.md).

## Abruf-Intervall und Cron

- Jeder Feed hat ein eigenes Intervall (Standard 1 Stunde, Minimum 5 Minuten).
- Jede Minute prüft FeedCraft, welche Feeds fällig sind. Bei wenig Seitenaufrufen startet WP-Cron unzuverlässig. Für einen festen Takt:

```php
// wp-config.php
define('DISABLE_WP_CRON', true);
```

```cron
* * * * * curl -s https://deine-domain.de/wp-cron.php?doing_wp_cron >/dev/null 2>&1
```

- Solange jemand im WordPress-Admin eingeloggt ist, wird zusätzlich höchstens einmal pro Minute ein Abruf-Zyklus ausgelöst.

## Projektstruktur

```
feedcraft.php          Plugin-Header, Autoloader, Bootstrap
src/Bootstrap          Aktivierung, Deaktivierung, Start
src/Domain             Item, Normalizer, SourceLabel
src/Application        Pipeline, Regeln, Filter, Publishing, OPML, Backoff
src/Infrastructure     Schema/Migrationen, Repositories, Fetcher, Parser, Scheduler, UrlGuard
src/Rest               REST-Routen (feedcraft/v1)
src/Admin, assets/     Admin-Seite (ohne Build-Schritt)
src/Frontend           CSS für den Quellen-Rahmen
tests/Unit             PHPUnit-Tests
docs/                  Dokumentation und Pflichtenheft
```

Schichten: UI → REST → Application → Domain → Infrastructure. Mehr in [docs/ARCHITEKTUR.md](docs/ARCHITEKTUR.md).

## Entwicklung

```bash
composer install
composer test        # PHPUnit
composer lint        # php -l über src/ und tests/
```

Lokale WordPress-Testumgebung (Docker muss laufen):

```bash
npm -g install @wordpress/env
wp-env start         # http://localhost:8888/wp-admin  (admin / password)
wp-env run cli wp plugin list
wp-env destroy       # alles zurücksetzen
```

`.wp-env.json` bindet den Plugin-Ordner ein und startet WordPress 6.7 mit PHP 8.3.

## REST-API

Namespace `feedcraft/v1`, Authentifizierung über WordPress (Cookie + Nonce oder Application Passwords). Übersicht: [docs/REST-API.md](docs/REST-API.md).

## Bekannte Grenzen (0.6.0)

- Bilder werden per URL eingebunden, nicht in die Mediathek kopiert.
- Keine Volltext-Extraktion für Feeds, die nur Anreißer liefern.
- Keine Feeds mit Anmeldung (Basic-Auth, Cookies).
- Die globalen Stichwort-Filter gelten nicht für Feeds, die Regeln haben.
- Bestehende Beiträge werden bei späteren Feed-Änderungen nicht aktualisiert.
- Die Oberfläche ist schlicht (kein React-Build); eine SPA ist geplant.
- Automatisierte Tests decken bisher nur Hilfsfunktionen ab; Integrationstests gegen WordPress fehlen.

## Mitmachen, Sicherheit, Lizenz

- Beiträge: [CONTRIBUTING.md](CONTRIBUTING.md)
- Sicherheitslücken bitte vertraulich melden: [SECURITY.md](SECURITY.md)
- Änderungen: [CHANGELOG.md](CHANGELOG.md)
- Lizenz: GPL-2.0-or-later, siehe [LICENSE](LICENSE)

---

## Anleitung: Projekt auf GitHub veröffentlichen

1. Auf github.com ein neues, **leeres** Repository `feedcraft` anlegen (ohne README, `.gitignore` oder Lizenz).
2. Im entpackten Projektordner im Terminal:

```bash
git init -b main
git add .
git commit -m "FeedCraft 0.6.0"
git remote add origin https://github.com/<DEIN-USER>/feedcraft.git
git push -u origin main
```

3. **Lizenztext ergänzen:** In GitHub *Add file → Create new file*, Dateiname `LICENSE` eingeben und die Vorlage **GNU General Public License v2.0** wählen (ersetzt die Platzhalterdatei mit dem vollständigen Text).
4. **Release erzeugen:**

```bash
git tag v0.6.0
git push origin v0.6.0
```

Der Workflow `.github/workflows/release.yml` baut daraufhin die installierbare ZIP-Datei und hängt sie an das GitHub-Release.

Erstellt durch perplexity und promotet by hagmgoe
