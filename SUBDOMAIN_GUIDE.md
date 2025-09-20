# Subdomain Setup – hauswacht.meiferts.de

## Option A: GitHub Pages (empfohlen, schnell)
1) Lade ALLE Dateien in ein GitHub-Repository hoch (Branch `main`).
2) In den Repo-Einstellungen → **Pages** → Deploy from branch (`main` / root).
3) In der Repo-Wurzel liegt bereits die Datei **CNAME** mit `hauswacht.meiferts.de` – GitHub richtet die Custom Domain automatisch ein.
4) **DNS** bei deinem Domainanbieter:
   - **CNAME**  `hauswacht.meiferts.de` → `DEINUSERNAME.github.io.`
   - Wartezeit: meist 5–30 Minuten.

## Option B: Netlify
1) Netlify → New Site from Git → Repo verbinden.
2) In Netlify unter **Domain settings** → Add domain alias → `hauswacht.meiferts.de`.
3) **DNS**:
   - **CNAME** `hauswacht.meiferts.de` → `DEIN-NAME.netlify.app.`
4) Optional: HTTPS/SSL automatisch aktivieren (Let's Encrypt).

## Optional: E-Mail für Tickets
- Wenn du `tickets@hauswacht.meiferts.de` willst, benötigst du MX-Records für **hauswacht.meiferts.de** bei deinem Mailprovider.
- Alternativ einfacher: `tickets@hauswacht.de` auf bestehende Domain belassen.

## Prüfung
- `nslookup hauswacht.meiferts.de`
- Browser aufrufen → sollte deine Seite anzeigen.

Stand: 2025-09-20
