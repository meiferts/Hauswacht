# Deployment Guide – HausWacht by Meiferts

## Option A: Netlify
1. Melde dich bei netlify.com an.
2. Neues Projekt → „Import from Git“ → Repository mit diesem Ordner verbinden.
3. Build: *keiner*, Publish Directory: `/` (Root).
4. Domain: `hauswacht.meiferts.de` oder `hauswacht24.de` → CNAME auf Netlify-Ziel setzen.

## Option B: GitHub Pages
1. Repo anlegen, Dateien pushen.
2. Settings → Pages → Deploy from branch → `main` → `/root`.
3. Optional: eigene Domain über DNS (CNAME).

## Hotline/VoIP (Beispiel-Setup)
- Provider: easybell, Placetel, sipgate (dedizierte DDI)
- IVR: 1=Wasser, 2=Strom/Heizung, 3=Einbruch/Glas, 4=Sonstiges
- Aufnahme optional (DSGVO: Hinweis + Einwilligung)

## Ticketing
- E-Mail-Postfach `tickets@hauswacht.de` oder System (Zendesk/Freshdesk/Jira/Notion).
- Template: `templates/ticket_template.md`
- CSV-Logs: `templates/call_log_template.csv`
- Monatsreport: `templates/monthly_report_template.csv`

## Rechtliches
- Impressum/Datenschutz prüfen (eRecht24 etc.).
- AGB & AVV juristisch finalisieren.
