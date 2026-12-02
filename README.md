# RSS Akquise-App

Mobile-first **PWA** als Feld-Akquise-Tool für RSS (Recycling Solution Service, Müllbroker LK Harburg).

> **Kernlogik:** Ein Gewerbebetrieb, der am Abfuhrtag eine teure (kommunale) Pflichttonne
> rausstellt, ist Zielkunde. Die App macht aus der Beobachtung im Vorbeifahren in Sekunden
> einen qualifizierten Lead: **Foto → GPS → Adresse → Firmenname → Score → CRM.**

Gegenstück zum bestehenden Street-View-Scanner [`../rss-leads.html`](../rss-leads.html):
dort _remote_ erkannt, hier _real vor Ort_ erfasst.

## 🔗 Live

**https://hajo86.github.io/rss-akquise/** — am Handy öffnen → „Zum Home-Bildschirm" → als App installiert.

**Passcode (Zugangsschutz):** `rss-harburg` — beim ersten Öffnen eingeben.
Ändern: neuen Hash erzeugen mit `printf '%s' 'DEIN-CODE' | shasum -a 256`, dann
`GATE_HASH` oben in `app.js` ersetzen, committen, pushen.

> ⚠️ Der Passcode ist ein **clientseitiger** Schutz (hält Zufallsbesucher der öffentlichen
> URL ab). Es ist keine kryptografische Server-Sperre — im Repo liegen aber **keine
> Geheimnisse** (API-Keys gibst du lokal ein, Lead-Daten bleiben auf dem Gerät / in Supabase).
> Für *echte* Absicherung: **Cloudflare Access** (kostenlos) vor die Seite hängen.

## Stack

- **Vanilla JS PWA** (kein Build-Schritt) — `index.html` + `app.js`
- **Offline-first**: Leads + komprimierte Fotos in **IndexedDB**; Anreicherung/Sync laufen
  automatisch nach, sobald wieder Netz da ist
- **Google Maps Platform**: Reverse Geocoding (Adresse) + Places Nearby (Firma/Tel/Website)
- **Leaflet + OpenStreetMap** für die Kartenansicht (kein extra Key nötig)
- **Supabase optional** als Cloud-Sync (Postgres + Storage). Ohne Supabase läuft alles lokal.
- Branding: **OMR-Style schwarz/weiß**

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | App-Shell + OMR-CSS, lädt Leaflet (CDN) + `app.js` |
| `app.js` | Gesamte Logik: State, IndexedDB, Capture, Scoring, Anreicherung, Karte, Supabase, Export |
| `manifest.json` | PWA-Manifest (installierbar, standalone) |
| `sw.js` | Service Worker — App-Shell-Cache für Offline-Start |
| `icons/` | PWA-Icons (192/512/maskable) |

> `sw.js` + `manifest.json` sind bewusst **separate** Dateien (Service-Worker-Scope verlangt
> es) — Abweichung von der Single-File-Konvention der übrigen Projekte. App-Logik bleibt in
> `index.html` + `app.js`.

## Setup

1. **Hosten über https** (Pflicht — Kamera, GPS und Service Worker brauchen Secure Context).
   `file://` reicht **nicht**. Lokal testen via `localhost` (gilt als Secure Context):
   ```bash
   cd akquise && python3 -m http.server 8000
   # → http://localhost:8000   (Desktop Chrome: Kamera/GPS testbar)
   ```
2. **API-Keys** in der App unter **Setup** eintragen (werden nur lokal im Browser gespeichert):
   - **Google Maps Platform** Key mit aktivierten APIs: *Geocoding API* + *Places API (New)*.
     $200 Gratis-Guthaben/Monat reichen für den Feldstart locker.
   - **Supabase** (optional): Project URL + Anon Key. Leer lassen = nur lokal.
3. **Aufs Handy:** gehostete URL öffnen → „Zum Home-Bildschirm" → als App installiert.

## Deployment: GitHub Pages

```bash
cd akquise
git init && git add . && git commit -m "RSS Akquise PWA"
gh repo create rss-akquise --public --source=. --push
# GitHub → Repo → Settings → Pages → Branch: main / root → Save
# URL: https://<user>.github.io/rss-akquise/
```

## Datenmodell (ein Lead)

| Feld | Typ | Quelle |
|---|---|---|
| `id` | text | lokal generiert |
| `created_at` | timestamp | auto |
| `abfuhrtag` | date | heute (auto) |
| `lat`,`lng`,`accuracy` | float/int | Browser Geolocation |
| `photoBlob` / `foto_url` | blob / text | Kamera (lokal) / Supabase Storage |
| `fraktion` | text | restmuell·papier·bio·gelb |
| `volumen` | int | 120·240·660·1100 (L) |
| `anzahl` | int | Stepper |
| `entsorger_logo` | bool | Logo erkennbar? |
| `firmenname`,`telefon`,`website`,`place_id` | text | Google Places |
| `adresse` | text | Reverse Geocoding |
| `notiz` | text | Freitext / Sprachnotiz |
| `status` | text | neu·kontaktiert·angebot·gewonnen·verloren |
| `score` | float | Volumen × Anzahl × Fraktion-Faktor |
| `hot_lead` | bool | 1100 L Restmüll → auto |
| `kosten_monat`,`ersparnis_monat`,`ersparnis_jahr` | int | Kostenschätzung |
| `sync_state` | text | local·pending·synced |

### Scoring & Kosten (in `app.js` → `CONFIG`, editierbar)

```
score    = volFaktor[volumen] × anzahl × fraktFaktor[fraktion]
volFaktor   = {120:1, 240:2, 660:5, 1100:9}
fraktFaktor = {restmuell:1.0, bio:0.5, papier:0.3, gelb:0.2}
hot_lead    = (1100 L && Restmüll)
```

Kostenschätzung aus `CONFIG.markt` (€/Monat je Behälter, geerdet in echten
Remondis-/LK-Harburg-Werten: 1100 L Restmüll Markt ~150–300 €/Mt.). Angebot = 10 % unter Markt.
Realistische Ersparnis-Spanne laut RSS-Playbook: **200–1.500 €/Jahr**.

## Team-Sync: zentrale Supabase-Datenbank (Multi-User)

Damit alle Außendienstler **denselben Lead-Pool** sehen (laden + schreiben). Ohne Supabase
bleibt die App rein lokal pro Gerät.

**1. Projekt anlegen:** [supabase.com](https://supabase.com) → neues Projekt (Free Tier).

**2. Tabelle + Rechte (SQL Editor):**
```sql
create table leads (
  id text primary key,
  created_at timestamptz,
  updated_at timestamptz,                 -- Konfliktauflösung (last-write-wins)
  abfuhrtag date,
  lat double precision, lng double precision, accuracy int,
  foto_url text,
  fraktion text, volumen int, anzahl int,
  entsorger_logo bool, entsorger text,
  behaelter jsonb,                        -- mehrere Tonnen je Lead
  firmenname text, telefon text, website text, place_id text, adresse text,
  notiz text, status text,
  score real, hot_lead bool,
  kosten_monat int, ersparnis_monat int, ersparnis_jahr int
);
alter table leads enable row level security;
-- Team-intern: Anon-Key darf alles. (Schärfer später: Supabase Auth + user_id.)
create policy "team read"   on leads for select using (true);
create policy "team insert" on leads for insert with check (true);
create policy "team update" on leads for update using (true) with check (true);
create policy "team delete" on leads for delete using (true);
```

**3. Foto-Speicher:** Storage → neuer Bucket **`lead-photos`**, als **Public** markieren. Dann
Storage-Policies für den Anon-Upload (SQL Editor):
```sql
create policy "photos anon insert" on storage.objects for insert to anon
  with check (bucket_id = 'lead-photos');
create policy "photos anon read"   on storage.objects for select to anon
  using (bucket_id = 'lead-photos');
```

**4. Keys verteilen:** Supabase → Project Settings → API → **Project URL** + **anon public key**.
Auf **jedem** Gerät in der App unter **Setup → Team-Sync** eintragen. Fertig – alle teilen sich
die Leads.

**5. CRM-/Kontakt-Felder team-weit syncen (ab v44 automatisch):** Wiedervorlage, Kontakt-Historie,
E-Mail und **Ansprechpartner** (ap_*) werden ab v44 **automatisch mitsynchronisiert, sobald die
Spalten existieren**. Fehlen sie serverseitig, erkennt die App das an der Server-Antwort und schaltet
für die Sitzung auf lokal-first zurück (kein Sync-Bruch, kein Datenverlust). **Damit Löschungen und
Ansprechpartner geräteübergreifend ankommen, einmalig die Spalten anlegen** (SQL Editor):
```sql
alter table leads add column if not exists email text;
alter table leads add column if not exists wiedervorlage date;
alter table leads add column if not exists naechste_aktion text;
alter table leads add column if not exists historie jsonb;
alter table leads add column if not exists ap_name text;
alter table leads add column if not exists ap_rolle text;
alter table leads add column if not exists ap_telefon text;
alter table leads add column if not exists ap_email text;
```
Ein zweiter Code-Schritt ist **nicht** mehr nötig – `toRow()` nimmt die Felder automatisch auf.
Konfliktauflösung: last-write-wins über `updated_at`; eine echte Löschung (Spalte = null) setzt sich
beim Pull durch (`'feld' in rl`-Prüfung unterscheidet „gelöscht" von „Spalte fehlt").

**Sync-Verhalten:** Beim Speichern/Ändern wird hochgeladen; alle 90 s (und bei „Jetzt
synchronisieren", App-Start, Online-Wechsel) werden fremde Leads heruntergeladen und gemergt
(`updated_at` entscheidet bei Konflikten). Löschen entfernt auch zentral. Offline gespeicherte
Leads syncen automatisch nach, sobald wieder Netz da ist.

> **Sicherheit:** Der Anon-Key + offene Policies bedeuten: Wer URL+Key hat, kann alle Leads lesen/schreiben.
> Für ein internes Team okay (App ist zusätzlich passcode-geschützt). Vor breiterem Einsatz:
> Supabase Auth pro Nutzer + RLS nach `user_id`.

## Offline-Verhalten

1. Kamera + GPS funktionieren offline.
2. Lead wird **sofort** lokal gespeichert + angezeigt (Score schon berechnet, „Adresse wird ermittelt…").
3. Adress-/Firmen-Anreicherung + Supabase-Sync laufen automatisch nach, sobald online
   (`online`-Event / App-Start / „Jetzt synchronisieren").

## DSGVO (kurz, keine Rechtsberatung)

- Tonnen/Firmenfassaden auf öffentlicher Straße fotografieren ist i.d.R. unkritisch —
  **keine Personen, keine Kennzeichen** mit aufnehmen.
- Sobald Ansprechpartner-Namen gespeichert werden = personenbezogene Daten →
  Verarbeitungsverzeichnis + berechtigtes Interesse (Art. 6 (1) f DSGVO) dokumentieren.
- Vor dem Skalieren einmal anwaltlich gegenchecken.

## Abfuhrkalender-Daten (ganzer Landkreis Harburg)

Der **Heute**-Tab plant datumsgenau über den echten Abfuhrkalender aller **12 Kommunen**
(Buchholz, Elbmarsch, Hanstedt, Hollenstedt, Jesteburg, Neu Wulmstorf, Rosengarten,
Salzhausen, Seevetal, Stelle, Tostedt, Winsen).

- **Datenquelle:** NOLIS-Abfallportal des Landkreis Harburg (iCal), kein API-Key.
- **Dateien:** je Gemeinde `data/abfuhr-<slug>.json` (exakte Termine inkl. Rhythmus
  14-täglich/4-wöchentlich, Feiertage bereits verschoben) + Index `data/gemeinden.json`.
- **Erzeugen/aktualisieren** (z. B. neues Jahr) mit dem vorhandenen Scraper:

  ```bash
  cd scripts
  # alle 12 Kommunen (Gemeinde-IDs im Kommunen-Dropdown des NOLIS-Portals):
  ./run_all.sh                       # erzeugt data/abfuhr-*.json für 2026
  # danach Manifest neu bauen:
  python3 -c "import json,glob,os; rows=[]; [rows.append({'id':(d:=json.load(open(f)))['gemeinde_id'],'name':d['gemeinde'],'file':os.path.basename(f),'jahr':d['jahr'],'lat':round(sum(o['lat'] for o in d['ortsteile'] if o['lat'])/max(1,sum(1 for o in d['ortsteile'] if o['lat'])),5),'lng':round(sum(o['lng'] for o in d['ortsteile'] if o['lng'])/max(1,sum(1 for o in d['ortsteile'] if o['lng'])),5),'ortsteile':len(d['ortsteile'])}) for f in sorted(glob.glob('../data/abfuhr-*.json'))]; rows.sort(key=lambda r:r['name']); json.dump(rows,open('../data/gemeinden.json','w'),ensure_ascii=False,indent=2)"
  ```

  Danach zusätzlich den landkreisweiten Termin-Index für die Start-Erinnerung bauen:

  ```bash
  python3 -c "import json,glob; idx={}; [ ([ ( [ idx.setdefault(t['datum'],{}).setdefault(d['gemeinde_id'],{'id':d['gemeinde_id'],'name':d['gemeinde'],'r':[],'p':[]})['r'].append(o['name'].split(' (')[0]) for t in o.get('restmuell_termine',[]) if t.get('datum') ] ) for o in (d:=json.load(open(f)))['ortsteile'] ] for f in glob.glob('../data/abfuhr-*.json')]; out={dt:[ {**e,'r':sorted(set(e['r'])),'p':sorted(set(e['p']))} for e in sorted(idx[dt].values(),key=lambda x:x['name']) ] for dt in sorted(idx)}; json.dump(out,open('../data/termine-index.json','w'),ensure_ascii=False,separators=(',',':'))"
  ```

- **Beim Jahreswechsel** Scraper mit neuem Jahr laufen lassen (`scrape_lkharburg.py <id> <out> 2027 "<Name>"`),
  dann Manifest **und** Termin-Index neu bauen.
- **Granularität:** Bezirks-Ebene (in Großstädten variieren Termine teils straßenweise —
  Straßen-genau ist bewusst noch nicht umgesetzt).
- **Offline:** Gemeinden werden beim ersten Öffnen gecacht (Service Worker, network-first);
  eine nie geöffnete Gemeinde ist offline noch nicht verfügbar.

## Roadmap

- **Phase 2:** Impressum-Anreicherung (§5 TMG → Ansprechpartner), Dashboard/Funnel,
  Pain×Power×Budget×Timing-Score (Hormozi).
- **Phase 3:** ✅ Routenplanung über Abfuhrkalender (datumsgenau, ganzer LK).
  ✅ **Zielkunden-Finder** im Heute-Tab: je Gebiet die restmüllintensiven Zielbranchen
  (Kliniken, Pflege-/Altenheime, Supermärkte/LEH, Gastronomie, Hotels — 1100-L-Restmüll =
  Wunschkunde), nach Potenzial sortiert, tippen → Erfassen. Pflegeheime per Textsuche
  (kein eigener Places-Typ). ✅ **Abfuhr-Erinnerung** beim Öffnen (heute/morgen, wegklickbar).
  ✅ Angebots-Generator.
- **Phase 3b:** ✅ Gewerbepark-Cluster (viele Firmen an einer Adresse, A/B/C/D werden
  zusammengefasst) über Adress-/Koordinaten-Clustering (≥3 Firmen) im Zielkunden-Finder.
  Grenze: generischer Places-Sweep max. 20 POIs je Gebietszentrum → dichte Parks am Rand
  ggf. unvollständig. Optional-Ausbau: OSM-Overpass-Gewerbeflächen als Overlay.

> Hinweis: Der LK Harburg hat **keine** Einwohnergleichwert-Tabelle; Behälter nach
> Selbsteinschätzung (§22 ABS), Gebühr 40 €/Tonne + 3,79 €/Liter/Jahr (Stand 2026).

## Luftbild-Prescore-Pipeline (Desk-Vorqualifizierung)

Automatisierte Vorstufe zum Feld-Tool: erzeugt aus offenen Daten eine nach
Behälter-Wahrscheinlichkeit **gerankte Abfahrliste** für den ganzen Landkreis — bevor
jemand losfährt. Zwei Skripte in `scripts/`:

```
① scripts/harvest_ziele.py     Overpass (OSM) → alle Gewerbe-Ziele des LK Harburg,
   (frei, keine Keys)          priorisiert nach Typ → data/ziele.geojson
                               ~2.560 Ziele, davon ~1.070 mit Bild-Prescore-Priorität
        │
        ▼
② scripts/prescore_luftbild.py  je Ziel: DOP20-Luftbild (20 cm, LGLN, kostenlos) →
   (Gemini-Key)                 Gemini-2.5-Flash-Vision → A/B/C-Score
                               → data/ziele_scored.geojson + .csv (App-Import)
```

**Datenquelle Luftbild:** WMS `opendata.lgln.niedersachsen.de/doorman/noauth/dop_wms`,
Layer `ni_dop20`, 20 cm/px, frei (dl-de/by-2.0), EPSG:25832.

**Ehrliche Grenze:** Das Luftbild erkennt zuverlässig **große Container/Mulden/Trailer**
und ob ein Entsorgungs-Hof existiert — **nicht** die exakte Volumenklasse kleiner
240/1100-L-Tonnen (bei 20 cm nur 3–4 px). Der Prescore priorisiert also Ziele; die
Endklassifikation macht **Street View** (Seitenansicht) bzw. das **Feldfoto am Abfuhrtag**.
Street View bewusst *human-in-the-loop* (Maps-Platform-ToS verbieten Bulk-KI-Auswertung).

```bash
cd scripts
python3 harvest_ziele.py ../data/ziele.geojson
export GEMINI_API_KEY=AIza…
python3 prescore_luftbild.py ../data/ziele.geojson --limit 20   # Testlauf
python3 prescore_luftbild.py ../data/ziele.geojson              # voll (hoch+flaeche)
```

Kosten Vollauf: DOP20 gratis, ~1.070 Gemini-Flash-Calls ≈ einstelliger €-Betrag.

## Fahrplan, Stade und Rotenburg (v75)

- **Heute-Tab → „Fahrplan · Fahrt am Vorabend"**: je Fahrabend die Routen (S = Stade, H = Harburg,
  R = Rotenburg) mit Abfuhrtag, Google-Maps-Link ab Seevetal und aufklappbaren Details. Fett = alle
  Rhythmen (4-wöchentlich, 14-täglich, wöchentlich) am selben Morgen. Quelle `data/fahrplan.json`,
  erzeugt aus `RSS/strategie/fahrplan.py`.
- **Termine Stade und Rotenburg** als eigene „Gemeinden" (`LK Stade · Gewerbe`, `LK Rotenburg · Gewerbe`),
  Ortsteile = Gewerbegebiete. Erzeugen/aktualisieren: `cd scripts && python3 build_gewerbe_kalender.py`
  (Stade über die Kreis-Schnittstelle, ganzes Jahr; Rotenburg aus `scripts/row_days.json`, nur per
  Browser aus dem AWR-plus-Kalender lesbar, Stand Nov/Dez 2026). Baut auch `termine-index.json` neu.
- **GPS**: Tippen auf die GPS-Leiste startet das Tracking komplett neu (kein Aus-/Einloggen mehr nötig),
  ebenso beim Zurückkommen aus dem Hintergrund.
- **Foto-Kategorien**: Zusatzfotos (Mulde, Fremdcontainer, Presse, Aufkleber, Hof/Zufahrt, Firmenschild,
  Sonstiges) im Erfassen-Tab und im Lead-Sheet; Kategorie steht unter dem Bild (`photoTags`, lokal).

## v76: Feldgerät + Übertragung ans Lead-Tool (02.11.2026)

Die App ist nur noch das **Feldgerät** für die Ist-Aufnahme. Wiedervorlagen, Status-Pipeline,
Anrufprotokoll, Angebote/One-Pager, Mailvorlagen, Termin-ICS und der Supabase-Sync sind raus
(ca. 1.400 Zeilen). Bearbeitung, Status und Nachfassen laufen im Lead-Tool (leads.rss-entsorgung.de).

- **Setup → „Mit Lead-Tool verbinden"**: Benutzername + Lead-Tool-Passwort + Gerätename. Der Server
  (`POST /v1/geraet`) gibt ein Gerätetoken zurück, nur das Token bleibt im Browser (`rss_keys.ltToken`),
  das Passwort nie. „Gerät trennen" löscht das Token auf dem Server (`DELETE /v1/geraet/<name>`).
- **Übertragung** (`syncLead`): `POST /v1/feld` (Lead mit Behältern, Entsorger, GPS, Score, Tour,
  Fahrabend), dann `PUT /v1/feld/<id>/foto` (Hauptfoto) und `PUT /v1/feld/<id>/foto/<n>?kat=<Kategorie>`
  (Zusatzfotos; Kategorie wird im Lead-Tool als Bildunterschrift gezeigt). Offline: `sync_state=pending`,
  Nachsenden beim nächsten Online-Ereignis, alle 90 s und per „Jetzt übertragen". Der Server legt
  nichts doppelt an (gleiche App-ID → derselbe Lead; gleiche Firma/Telefon → an den vorhandenen Lead gehängt).
- **Tour/Fahrabend** kommen aus `data/fahrplan.json` (Route, deren Abfuhrtag morgen ist).
- Leads-Tab heißt „Erfasst": heute erfasst, Übertragungsstatus, Score; Lead-Sheet = ein Panel
  (Fotos, Tonnen, Firma, Entsorger, Notiz, „Im Lead-Tool öffnen").
- Test gegen einen lokalen Lead-Tool-Server: in der Browser-Konsole `rss_keys.ltUrl` auf
  `http://127.0.0.1:8787` setzen (siehe `lead-tool/server/README.md`, Tests mit `pytest`).
- Alte Supabase-Daten werden nicht migriert; der JSON-Export (Setup) bleibt als Sicherung.

## v77: Firmensuche folgt dem GPS, Neu orten, offene Fotos sichtbar (02.12.2026)
- **Firmensuche:** früher nur einmal je Erfassung beim allerersten (oft groben) Fix. Jetzt erst ab ±60 m (nach 12 s ab ±200 m), neu nach 40 m Bewegung oder deutlich besserem Fix, höchstens 6 Auto-Suchen je Erfassung. Von Hand gewählte oder getippte Firma wird nie überschrieben; mit Foto und gefundener Firma wandert die Suche nicht mehr mit.
- **Stufen:** Google Places 90 m, dann 250 m; unter 3 Treffern kommt die OSM-Liste `data/firmen-stade.json` dazu (2.128 Betriebe LK Stade, Stand 02.12.2026, © OpenStreetMap-Mitwirkende, ODbL). Offline nur OSM.
- **Neu orten:** GPS-Pille oder Knopf „Neu orten und Firma neu suchen“ setzt GPS und Firmensuche zurück, Fotos bleiben. Hängt GPS 20 s: „App neu starten (Fotos bleiben)“ legt die Erfassung samt Fotos in `sessionStorage` und lädt neu. Ersetzt das Ab- und Anmelden.
- **Hinweise:** roter Kasten in Heute und Erfassen „x Erfassungen mit y Fotos noch nicht im Lead-Tool“; auf dem iPhone außerhalb der Home-Bildschirm-App ein Hinweis (Safari darf Daten nach 7 Tagen löschen). `navigator.storage.persist()` beim Start. Nachsenden alle 90 s jetzt für alle nicht übertragenen, nicht nur `pending`.
- **Fahrplan:** S3 neu (Harsefeld → Stade Hansestraße/Am Bullenhof/Altländer/Freiburger Str., Bützfleth nur bei Zeit), Termine S1/S2/S3 bis Januar 2027 (Januar hochgerechnet).
