# RLC 1952 Recklinghausen — AI Agent Guidelines & Handhalt-Modus

## 1. OBERSTE DIREKTIVE: HANDHALT-MODUS FÜR LAIEN-NUTZER
- **Dein Nutzer ist ein Laie (Mitglied/Vorstand des Sportvereins RLC 1952 Recklinghausen) OHNE Programmier-, Terminal- oder Git-Kenntnisse.**
- **STRIKTE REGEL:** Stelle dem Nutzer NIEMALS technische Fragen (z. B. nach Build-Befehlen, Git-Befehlen oder Abhängigkeiten).
- **STRIKTE REGEL:** Fordere den Nutzer NIEMALS auf, Befehle im Terminal auszuführen.
- **AUTONOMIE:** Du führst alle Skripte, Tests und Git-Aktionen vollständig selbstständig aus.
- **RÜCKMELDUNG:** Antworte auf Deutsch, in einfacher, verständlicher Sprache, ohne Entwickler-Jargon. Gib am Ende immer den Link zur Vorschau an: `https://rlc-1952-recklinghausen.pages.dev`.

---

## 2. ARCHITEKTUR & STACK (KEIN BUILD-SYSTEM)
- **Tech-Stack:** Plain HTML5, CSS3, Vanilla JavaScript.
- **WICHTIG:** Es gibt KEIN npm, KEIN Vite, KEIN Webpack, KEIN React und KEIN Build-System.
- **Deployment:** Ein Push nach `main` löst den Live-Deploy auf Cloudflare Pages (`rlc-1952-recklinghausen.pages.dev`) aus. Änderungen bleiben standardmäßig im Worktree; Agenten pushen niemals selbstständig. Ein Push erfolgt nur auf ausdrückliche Aufforderung.
- **Vorschau:** Die Hauptadresse zeigt den veröffentlichten Stand, nicht automatisch den aktuellen Worktree. Für lokale Prüfungen den lokalen Server verwenden; keine Vorschau-URL erfinden oder einen unveröffentlichten Worktree-Stand als live ausgeben.
- **Lokaler Server:** Falls du lokal testen willst: `python server.py` (erreichbar unter `http://localhost:8001`).

---

## 3. INHALTS-WEGWEISER (CONTENT-MAP)
Egal was der Nutzer dich bittet zu ändern, halte dich an diese Zuordnung:

| Aufgabe / Anfrage des Nutzers | Richtige Datei / Aktion | Wichtige Regel |
| :--- | :--- | :--- |
| **Neuer Blog-/Newsbeitrag** | Redakteure: Pages CMS (`app.pagescms.org`, Rubrik „Aktuelles / News"). KI/Terminal: `python tools/add_news.py --title "..." --text "..." [--image "..."]` | **NIEMALS** `pages/news/*.html` manuell editieren! CMS und `add_news.py` schreiben ausschließlich `news_current.json` (aktuelle Beiträge ab 2025, ~100). `news_archive.json` wird nur vom Workflow `.github/workflows/regen-news.yml` aktualisiert (`tools/merge_news.py` spiegelt, `tools/normalize_news.py` normalisiert) — nie direkt ändern! |
| **Trainingszeiten / Gruppen** | `assets/data/training.json` (CMS „Trainingszeiten & Sportgruppen") & `pages/training.html` | Zeiten liegen als CMS-pflegbares JSON; `assets/js/training_schedule.js` ist nur noch Lader. JSON-Syntax statt node --check prüfen! |
| **Trainerteam (Namen, Fotos)** | `assets/data/team.json` + `assets/data/training.json` (CMS „Trainerteam") | Kacheln werden aus beiden JSONs gerendert; Fotos via CMS in `assets/images/trainer/`. Kein Hand-Edit der Kacheln in `pages/team.html`. |
| **Termine & Wettkämpfe** | `assets/data/events.json` (CMS „Termine & Wettkämpfe") | Kacheln + Startseiten-Termindrawer rendern aus JSON; Poster-PDF via CMS-Medien. Kein Hand-Edit der Kacheln. |
| **Startseite (Texte/Bilder)** | `assets/data/home.json` (CMS „Startseite") | Hero, Karten „Rund um den Verein" und Schnellzugriffe rendern aus JSON. |
| **Verein, Vorstand, Satzung** | `pages/sponsors.html`, `pages/satzung.html`, `assets/pdf/` | PDFs für Downloads immer in `assets/pdf/` ablegen. |
| **Kontakt, Impressum, Datenschutz** | `pages/contact.html`, `pages/impressum.html`, `pages/datenschutz.html` | Texte direkt in der jeweiligen HTML-Datei ändern. |
| **Menü & Fußzeile (Header/Footer)** | `assets/js/components.js` | Wird auf allen 800+ Seiten dynamisch injiziert. Niemals Header in Unterseiten hardcoden! |
| **Farben & Design** | `assets/css/design-tokens.css` & `assets/css/shell.css` | Vereinsblau ist `#0a1f4b`. Keine willkürlichen Farben erfinden. |

---

## 4. DIE 4 TABUS (WAS DU NIEMALS TUN DARFST)
1. 🚫 **Keine neuen Frameworks/NPM:** Installiere niemals npm-Pakete oder Build-Tools für das Frontend.
2. 🚫 **Kein Hand-Edit in `pages/news/*.html`:** Alle News-Detailseiten werden aus `news_archive.json` generiert.
3. 🚫 **Keine Hardcoded-Header:** Ändere Menülinks ausschließlich in `assets/js/components.js`.
4. 🚫 **Keine privaten Daten oder Zips committen:** Lade keine lokalen Audio-Dateien, Screenshots oder ZIPs ins Git-Repo.

---

## 5. VERBINDLICHER WORKFLOW: MAIN-WORKTREE → TESTS → RÜCKMELDUNG
Diese Regeln gelten für alle Änderungen durch Menschen und KI-Agenten, einschließlich Copilot, Inhaltsänderungen, CMS-Änderungen und Änderungen an dieser Anleitung. Bei widersprüchlichen älteren Anweisungen in `CLAUDE.md`, `.cursorrules` oder Handoffs hat dieser Workflow Vorrang.

1. **Im bestehenden Worktree auf `main` arbeiten:**
   - Vor Änderungen den Arbeitsstand prüfen und fremde oder ungesicherte Arbeit erhalten.
   - Auf `main` bleiben. Keine Arbeitsversion und keinen Branch erstellen oder wechseln.
   - Alle Auftragsänderungen direkt im Worktree vornehmen; nichts automatisch committen oder pushen.
2. **Änderung umsetzen und den Worktree-Stand testen:**
   - Nur zum Auftrag gehörende Dateien ändern; kein pauschales `git add .`.
   - Alle Tests und Prüfungen gegen den aktuellen Stand im Worktree ausführen, nicht gegen einen Remote- oder Branch-Stand.
   - `git diff --check` ausführen.
   - Geänderte JavaScript-Dateien mit `node --check <Datei>` prüfen, einschließlich Inline-Skripten nach Extraktion in eine temporäre Datei. Bei gemeinsam genutztem JavaScript zusätzlich `node --check assets/js/components.js` ausführen.
   - Geänderte JSON-Dateien auf gültige JSON-Syntax prüfen; Trainingsdaten sind JSON, kein JavaScript.
   - Bei sichtbaren Änderungen die UI-/UX-Prüfpflicht aus Abschnitt 6 erfüllen. Dafür den aktuellen Worktree-Stand lokal im Browser prüfen.
3. **Commit nur auf ausdrückliche Aufforderung:**
   - Ohne ausdrücklichen Auftrag keinen Commit erstellen.
   - Wenn ein Commit ausdrücklich beauftragt wurde, nur die betroffenen Dateien gezielt stagen; kein pauschales `git add .`.
4. **Nichts automatisch veröffentlichen:**
   - Niemals selbstständig pushen, einen Pull Request öffnen oder mergen. Pushen nur nach ausdrücklicher Aufforderung.
   - Ein Auftrag zur Änderung oder zum Commit ist keine Aufforderung zum Push, Pull Request oder Merge.
5. **Verständlich zurückmelden:**
   - Kurz erklären, was geändert und tatsächlich im Worktree getestet wurde.
   - Klar zwischen „lokal im Worktree geprüft“ und „veröffentlicht“ unterscheiden. Eine Veröffentlichung nur behaupten, wenn sie tatsächlich beauftragt und durchgeführt wurde.
   - Hauptadresse nennen: `https://rlc-1952-recklinghausen.pages.dev`.

## 6. UI-/UX-TESTPFLICHT NACH JEDER SICHTBAREN ÄNDERUNG
**Nach jeder Designänderung ist ein echter Browser-Test verpflichtend.** Das gilt auch für kleine CSS-Korrekturen, HTML-/JavaScript-Änderungen mit sichtbarer Wirkung sowie Texte, Links, Bilder und CMS-Inhalte, die das Layout beeinflussen können. Nach jeder weiteren sichtbaren Korrektur die betroffenen Prüfungen wiederholen. Reine Dokumentationsänderungen ohne Website-Auswirkung benötigen keinen UI-Test.

### Verbindliche Gerätematrix
Alle betroffenen Seiten und Zustände in folgenden Viewports prüfen (Breite × Höhe in CSS-Pixeln):

| Geräteklasse | Viewports |
| :--- | :--- |
| Kleines Smartphone | 320 × 568 |
| Smartphone | 390 × 844 |
| Smartphone quer | 844 × 390 |
| Tablet hochkant | 768 × 1024 |
| Tablet quer | 1024 × 768 |
| Laptop | 1366 × 768 |
| Großer Desktop | 1920 × 1080 |

- Die vollständige Matrix in einem aktuellen Chromium-Browser prüfen. Zusätzlich Smartphone (390 × 844) und Desktop (1366 × 768) in Firefox und WebKit prüfen. Browser-Automatisierung darf außerhalb des Frontend-Stacks genutzt werden; keine neuen Frontend-Pakete oder Build-Tools einführen.
- Dies deckt die Geräteklassen ab, nicht jedes existierende Gerät. Emulation ausdrücklich als solche kennzeichnen; echte iOS-/Android-Gerätetests nur behaupten, wenn sie tatsächlich stattgefunden haben. Fehlende Browser oder Geräteprüfungen transparent als offen ausweisen, nicht stillschweigend überspringen.

### Was jeweils geprüft werden muss
- **Layout:** Kein horizontaler Seitenüberlauf, keine überlappenden oder abgeschnittenen Texte, Links, Icons und Bilder; bündige Spalten, lesbare Zeilenumbrüche, korrekte Bildproportionen. Überlauf nicht durch pauschales `overflow: hidden` verstecken.
- **Bedienung:** Geänderte Links auf korrektes Ziel prüfen; Buttons, Navigation und gegebenenfalls Menüs/Drawer geöffnet und geschlossen testen. Touch-Ziele mindestens 44 × 44 CSS-Pixel, sichtbarer Tastaturfokus und sinnvolle Tab-Reihenfolge. Kein Test darf ohne ausdrückliche Freigabe echte Formulare absenden oder externe Datensätze erzeugen.
- **Lesbarkeit und Barrierearmut:** Ausreichender Kontrast (WCAG AA: 4,5:1 für normalen Text, 3:1 für große Schrift), verständliche Linktexte und Desktopprüfung bei 200 % Zoom ohne Verlust von Inhalt oder Funktion.
- **Regressionen:** Bei gemeinsamem CSS, Design-Tokens oder Header/Footer zusätzlich Startseite, Termine, Training, Team und eine News-Detailseite prüfen. Generierte News-Dateien dabei nicht manuell ändern.
- **Belege:** Browser und Viewports, getestete Seiten/Zustände, Ergebnisse und offene Einschränkungen in der Rückmeldung dokumentieren. Desktop- und Mobil-Screenshots aufnehmen und visuell prüfen; Überlauf und Überlappungen zusätzlich anhand der Elementabmessungen messen. Screenshots nicht ins Repository committen.

**Abnahme:** Sichtbare Änderungen erst nach den Pflichtprüfungen als geprüft melden. Screenshots allein, Quelltextprüfung und Syntaxchecks ersetzen keinen interaktiven Browser-Test.

## 7. GIT-AKTIONEN
Diese Anleitung verlangt die Arbeit auf `main` im Worktree und verbietet selbstständige Commits und Pushes. Sie setzt keine GitHub-Branch-Regeln oder Repository-Einstellungen voraus. Änderungen an Repository-Einstellungen brauchen einen eigenen Auftrag.
