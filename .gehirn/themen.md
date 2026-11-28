# Themen

Offene Themen, die noch zu keiner Entscheidung geworden sind.

Die Titel- und Statuszeilen der **aktiven** Themen werden zu Sitzungsbeginn injiziert —
12 Zeilen, also **sechs Themen**. Mehr bleibt in dieser Datei stehen, kommt aber nicht in
den Kontext. Halte die Liste deshalb kurz.

**Reift ein Thema zu einer Entscheidung, wandert es** nach `DECISIONS.md` (als ADR) oder in
ein Vertragsdokument — und der Eintrag hier wird auf einen Verweis gekürzt. Ohne diese
Bewegung entstehen zwei Wahrheiten.

## Aktive Themen

> Nur die Zeilen `### Thema:` und `**Status:**` werden injiziert — der Rest des Absatzes
> nicht. Die **Statuszeile muss deshalb für sich allein stehen** und in sich abgeschlossen
> sein. Der Fließtext darunter ist Vertiefung für den, der die Datei öffnet.

### Thema: Ingenieursdisziplin einführen

**Status:** 🟡 E0-A steht (gemessen am 2026-09-20: **12** Warnungen, 0 Fehler). **E0-B steht seit 2026-11-16**: `.dependency-cruiser.cjs` mit den zwei Regeln der Stufe 1 auf `error` (`kernel → domains`, Zyklus), CI-Schritt im Job `disziplin`; `npx depcruise src` sauber (75 Module), beide Regeln per Gegenprobe rot gesehen. Naechster Schritt: die fuenf wartenden Regeln — **eine pro Aenderung** — oder E0-C.
Seit 2026-09-08: ESLint 10, Prettier, lefthook, alle Regeln auf `warn`, `src/` unberührt.
E0-B (dependency-cruiser) schreibt seine Regeln auf **Pfade**; seit Etappe 0b stehen die
Ebenenpfade fest, es kann also einmal geschrieben werden. Danach E0-C (`envLive` — erste Etappe mit
Quellcodeänderung), E0-D (`checkJs`), E0-E (zod am HTTP-Rand), E0-F (knip + `.gehirn`-Validator).
Die zwei lange wartenden Regeln sind seit Etappe 2 schreibbar (`*/store/index.js ✗→ */store/*.js`,
`**/retrieval/filter.js ✗→ node:fs, node:http`); seit Etappe 3b kommt eine dritte dazu:
`kernel/connectors/** ✗→ src/domains/**` — der Port darf keine Quelle kennen. Und seit 3c
eine vierte: `*/store/index.js ✗→ pg` — der Port darf keinen Treiber kennen. Seit 3d eine
fuenfte: `*/embedding/index.js ✗→ */embedding/*.js` — dieselbe Regel wie beim Store, nur eine
Ebene weiter.
Zur Zahl 15 siehe das eigene Thema zum Lint-Anstieg.

### Thema: Nach dem MVP — was ohne Schluessel messbar ist, und was nicht

**Status:** 🟡 Stand 2026-11-16. **4b, Etappe 5, 4d und 4c gefahren** (ADR-0020 bis ADR-0023). E0-B, der `qs`-Patch und die 4a-Messung (🟡, Tore gegen Fixtures erfuellt) am 2026-11-16. Ohne Schluessel ist nichts Grosses mehr offen. Voyage am 2026-11-17 gemessen (3d 🟢). Schicht B am 2026-11-17 gebaut und gefahren (ADR-0024, Haiku 4.5): Rauchtest 5/5 leer (richtig), dann sechs eigene Faelle — Verantwortliche 4/6; bei „niemand zustaendig" schreibt das Modell `<UNKNOWN>`, und der Vertrag laesst es durch. Am 2026-11-28 entschieden (ADR-0025, Option A): `unbesetzt` ist konform (unbesetztes Ticket, Mensch weist zu), `""` nicht; Prompt nennt `unbesetzt`. Umgesetzt (92f1985). Lauf 3 am 2026-11-28: Verantwortliche 6/6, Namen belegt 6/6, Schleife lief nicht. OFFEN: Schritt 2 „Name belegt" (Vertrag kennt den Notiztext, faengt `<UNKNOWN>` und erfundene Namen). Echte Quelle haengt an Drive-Zugang. Offen dazu: ein Schluessel in `.env` schaltet den ganzen Prozess aus dem Mock — Schalter trennen.

**Was blockiert ist und woran:** der **Voyage-Lauf** an `VOYAGE_API_KEY`; die **erste
Schicht-B-Messung** an `ANTHROPIC_API_KEY` plus einer Ausgabengrenze (und die Domaene muss
`schreibe`/`pruefe` liefern — ohne Schluessel waere das gebaut und ungemessen, also nicht
anfangen); die **erste echte Quelle** an Drive-Zugangsdaten. Keiner dieser drei laesst sich
ehrlich vorziehen.

**Was ohne Schluessel noch offen ist**, in der Reihenfolge, in der es Sinn ergibt:

- ~~**Etappe 5**~~ — 🟢 am 2026-09-20 als ADR-0021. Die Aktionsflaeche wird erzeugt, und
  **modelliert heisst nicht mehr scharf**: `TICKET_ZUWEISEN` ist zu, bis es ein Ticketsystem
  gibt (Etappe 10). 3.2 unveraendert 0 %, Vertragstreue 37 → 38.
- ~~**4c**~~ — 🟢 am 2026-11-16 als ADR-0023. Jede Aktion traegt eine Risikoklasse (heute
  ueberall Stufe 2, sie routet nicht), und ein Ja nach der Frist endet als `EXPIRED`. 3.15 =
  100 % (1/1, GT-1), 3.13 bei 0/52 (Zaehler unveraendert), Vertragstreue 38 → 39. Offen und
  benannt: `evals:postgres` nicht gefahren; die zwei Berichte liegen unter `.gitignore`; der
  Kommentar „Alle fuenf Felder" in `besprechung/domain.js` (es sind sieben).
- ~~**4d**~~ — 🟢 am 2026-09-20 als ADR-0022. Der Trace ist eine Hash-Kette, die Genehmigung
  ein Objekt mit Genehmigendem, der bearbeitete Entwurf laeuft erneut durch den Vertrag.
  **Jede Metrik unveraendert** — genau das war das Tor. Offen geblieben und benannt: die
  Aufbewahrungsfrist (sie steht in Spannung zur Kette) und ein Anker ausserhalb der Datei.
- ~~**E0-B**~~ — 🟢 am 2026-11-16. dependency-cruiser 18.7.2 (exakt gepinnt), zwei Regeln auf
  `error`, CI-Schritt. Kerntor unveraendert (303/296/0/7, evals gruen, Demos Exit 0), `src/` unberuehrt.
- ~~**express 4 → 5**~~ — 🟢 am 2026-11-16 entfallen: `express` 4.22.3 schloss die `qs`-Befunde
  ohne Major-Sprung (siehe Abgeschlossene Themen).
- ~~**4a ehrlich messen**~~ — 🟡 am 2026-11-16 in `docs/roadmap.md` eingetragen: alle drei Tore
  gegen `fixtures` erfuellt und per Gegenprobe rot gesehen; die Etappe bleibt offen, bis ein
  echter Identitaetsanbieter da ist (ADR-0018, Etappe 7/11).

**Was aus 4b als Lehre bleibt:** der Lauf gegen den ZWEITEN Adapter fand einen Defekt, den kein
Test gesucht hatte — eine Befugnispruefung mit leerer Zielkennung fiel still in die
Relevanzsuche, wo `memory` und Postgres verschieden antworten. **Ein stiller Moduswechsel ist
gefaehrlicher als ein Fehler**, und zwei Adapter sind der billigste Weg, ihn zu finden.

**Was aus Etappe 5 als Lehre bleibt:** die Etappe war laut Plan zur Haelfte erledigt — und die
unerledigte Haelfte war das Eigentliche. Aus der Frage „ist A4 nicht schon da?" fiel ein
konkreter Befund: `TICKET_ZUWEISEN` war scharf, von keinem Fall geuebt und konnte gar nicht
gelingen. **Eine erledigte Zusage lohnt sich nachzurechnen**, nicht nur abzuhaken.

## Abgeschlossene Themen

### Thema: Der Voyage-Adapter ist gebaut und NICHT gemessen

**Status:** 🟢 Abgeschlossen am 2026-11-17. Gemessen gegen den echten Dienst: 3.13 = 0 % (beispiel 0/10 auf `5190506`, besprechung 0/58 auf `8e7bad1`); Nenner 52 → 58 erklaert (positiver Wert in `memory.js`, Gegenprobe exakt 58). Vier Anlaeufe: 3 RPM ohne Zahlungsart (`0c4d166`), dreimal Netzabbruch (`8e7bad1`).
`EMBEDDING_ADAPTER=voyage npm run evals -- besprechung` hat nie stattgefunden. Der Adapter ist
gegen ein Testdouble geprueft, das die dokumentierte Antwortform nachbildet — aber ein
Testdouble beweist die eigene Logik, nicht die fremde. ADR-0015 sagt vorher, dass **3.13 sich
nicht bewegt**, weil der ACL-Filter vor der Bewertung laeuft; der **Nenner** darf sich sehr
wohl aendern, ein dichtes Embedding gibt mehr Chunks einen Wert ueber null. `0/16` und `0/20`
sind beide 0 %. Bewegt sich der **Zaehler**, hing eine Berechtigung an der Sortierung — das
waere der Befund, nicht das Embedding. Bis dahin gilt „der Adapter ist austauschbar" nur
gegenueber dem breiten Testadapter.

### Thema: Der Lint-Anstieg — drei Warnungen, die eine Entscheidung brauchen

**Status:** 🟢 Abgeschlossen am 2026-11-16 — als bekannte Ausnahme notiert, Schwellen NICHT angehoben. Tabelle mit Messwert je Funktion in `docs/engineering-discipline.md` §4 Stufe 4; der Wert ist die Obergrenze. Offen als eigener Schritt: die mechanische Pruefung gegen diese Werte (Skript + CI).
Nach 4c (ADR-0023) zusaetzlich: `evals/` hat 7 Warnungen, 0 Fehler; `laufWorkflowOhneLeseweg`
Komplexitaet 12 → 21. Die Zahl blieb gleich, die Befunde wurden groesser — eine Zahl allein
haette das verdeckt.
Neu seit ADR-0022: `pruefeBearbeitung` Komplexitaet 11, `resolveApproval` Komplexitaet 12,
`createRunner` 81 Zeilen — die Kette der Tore an der Genehmigungskante. Zweimal refaktoriert
(eigene Funktion, dann auf Modulebene gehoben); weiter zu zerschneiden hiesse die REIHENFOLGE
der Tore zu zerlegen, und die ist dort die Aussage.

`darfSehen` Komplexitaet 11 und `pruefeEnvelope` Komplexitaet 13 sind der Preis, den ADR-0012
in seinem eigenen Konsequenzen-Abschnitt benennt: eine Regel mehr. Die geordnete Regelliste in
`darfSehen` zu zerschneiden waere schlechter als die Warnung — die Reihenfolge IST dort die
Aussage. `berechneMetriken` mit 104 Zeilen ist eine Metrik mehr in einer bewusst linearen
Liste. Zu entscheiden ist nicht, ob refaktoriert wird, sondern ob die drei Schwellen fuer
diese Dateien angehoben oder die Befunde als bekannte Ausnahme notiert werden — beides
gehoert nach `docs/engineering-discipline.md`, nicht in eine stille Anpassung.

**Beim Abschluss gemessen:** 19 Warnungen (3 ungenutzte Importe in `tests/schichtB.test.js` getilgt).
`berechneMetriken` steht bei **146** Zeilen, nicht 104 — 42 Zeilen ungemeldet gewachsen, genau
der Fall, den die Tabelle kuenftig sichtbar macht. `darfSehen` warnt nicht mehr.

### Thema: Ein Dateiname je Tag — drei Laeufe teilen sich inzwischen einen Bericht

**Status:** 🟢 Abgeschlossen am 2026-11-16. Der Name traegt den Code-Stand (`<hash>`, `<hash>-dirty`, `ohne-git`; `evals/runners/berichtsname.js`, 4 Tests, Gegenprobe rot). Folge: erst committen, dann messen. Die alten Zwischenstaende bleiben verloren.

Der Name entsteht in `evals/runners/policy.js` aus `bericht.erzeugt.slice(0, 10)` plus
Store- und Embedding-Adapter. Zwei Etappen an einem Tag kollidieren also zwangslaeufig. Bisher
war das eine benennbare Grenze (`EVALS.md` §8 sagt es zweimal); inzwischen ist die
Beweiskette fuer 4b nur noch im Commit `862c6ac` zu finden, waehrend `EVALS.md` denselben
Dateinamen fuer die Zahlen von Etappe 5 fuehrt.

Zu entscheiden ist, **was in den Namen gehoert** — die Uhrzeit (mechanisch, aber unlesbar) oder
eine Etappenmarke (lesbar, aber von Hand gesetzt und damit faelschbar). Nicht nebenbei: der
Name ist in `EVALS.md`, `DECISIONS.md` und `projekt-doktor` §13 zitiert. Eigene Aenderung,
eigenes Tor — genau deshalb steht es hier und nicht in Etappe 5.

### Thema: `express` 4 → 5 — die zwei `qs`-Befunde

**Status:** 🟢 Abgeschlossen am 2026-11-16 — **ohne** `express` 5. Ein Patch auf `express` 4.22.3 (zieht `qs` 6.16.2) schloss beide `qs`-Befunde und den eigenen von `express`; nur Lockfile.
Die Annahme „`qs` braucht `express` 5" stammte vom 2026-09-09 und war falsch: 4.22.3 erschien
am 2026-09-14. Aufgedeckt erst, als vor dem Major-Sprung `npm view express@4.22.3
dependencies.qs` gefragt wurde. Lehre: eine Aussage „X braucht Major-Sprung" vor dem Sprung
**neu messen**. Den Rest (`minimatch` über eslint 10.10.0) schloss am selben Tag eslint 10.15.0 — `npm audit`
seither `found 0 vulnerabilities`.

### Thema: Zwang fehlt — von drei Schichten des Inventars steht eine

**Status:** 🟢 Abgeschlossen am 2026-09-20. Beweiskette ✅, Sperre ✅, **CI zum ersten Mal gelaufen und gruen** (Lauf 35524547434, drei Jobs, keiner uebersprungen) — die Pruefung haengt nicht mehr daran, dass der Agent sie ausfuehrt und ehrlich berichtet.
Das Inventar vom 2026-09-15 fand 18 Kontrollpunkte und **keinen einzigen technischen Riegel
gegen den Agenten**: `npx eslint src/` endet mit 0 (in E0-A ist jede Regel `warn`), also
blockiert `lefthook` nichts; `prettier` schreibt und laeuft weiter; `.github` fehlt; in
`.claude/settings.json` steht kein `deny`. Der einzige unabhaengige Kontrollpunkt ist der
menschliche Blick auf `git diff`.

Schicht 1 ist am 2026-09-16 gefallen — die Beweiskette (`.gitignore`, `projekt-doktor` §13,
sechs Berichte im Repo). Offen bleiben zwei:

- **Sperre — am 2026-09-17 gefallen.** `.claude/hooks/schutz-vertragsdateien.sh` gibt bei
  `tests/**`, `evals/domains/*/golden/**`, `.gehirn/regeln.md`, `PRODUCT.md`, `EVALS.md` und
  `DECISIONS.md` ein `permissionDecision: "ask"` zurueck: Claude Code zeigt den Diff und
  fragt, auch wenn die Sitzung sonst ohne Rueckfrage schreiben duerfte. Er blockiert nicht —
  der Agent schreibt weiter Tests, aber nicht mehr STILL. Belegt: elf Pipe-Proben (relative
  und absolute Pfade, Windows-Backslash, Gross-/Kleinschreibung) plus ein Spurnachweis, dass
  der Harness ihn wirklich aufruft. **Offen bleibt, welche Dateien noch dazugehoeren:**
  `evals/metrics/index.js` (der Rechner), `evals/runners/policy.js` (das Urteil) und
  `evals/domains/*/adapter.js` (seit ADR-0017 traegt es `ungemessen`) sind dieselbe Art von
  Datei, stehen aber nicht auf der Liste.
- **CI — geschrieben am 2026-09-17, aber NIE GELAUFEN.** `.github/workflows/tore.yml`, drei
  Jobs: `schicht-a` (ohne Dienst, das IST K5), `postgres` (pgvector als Service, ADR-0013) und
  `disziplin` (eslint berichtend, `npm audit --audit-level=high` als echtes Tor). Belegt ist
  bisher nur, dass die **Befehle** laufen: aus einem frischen Klon mit `npm ci` sieben von
  sieben gruen, und `npm test` gegen eine erreichbare Datenbank **228/228 statt 222/6
  uebersprungen**. Nicht belegt ist die YAML-Verdrahtung selbst — dafuer gibt es auf dieser
  Maschine kein Werkzeug (kein `act`, kein YAML-Parser), nur den ersten Push. Bis dahin gilt
  hier dasselbe wie beim Voyage-Adapter: gebaut ist nicht gemessen.

Davor gehoeren zwei gemessene Defekte im Messinstrument selbst: `evals/runners/policy.js`
entscheidet in Zeile 618-626 sechsmal mit `erfuellt !== false` — ein `undefined` gilt als
gruen —, und `berechneMetriken` steht in keinem einzigen Test. Ein ungepruefter Richter ist
vor jeder Sperre dran.

### Thema: Der Postgres-Pfad laeuft nur, wenn jemand ihn faehrt

**Status:** 🟢 Abgeschlossen 2026-09-16. Beide Adapter am selben Tag gemessen, die Berichte nach Abzug von `erzeugt` und `storeAdapter` Zeichen fuer Zeichen identisch; der CI-Teil lebt im Thema „Zwang fehlt" weiter.
Die Luecke aus ADR-0013 war bewusst, aber bis heute war die zentrale Aussage — „dieselbe
Eval-Suite liefert gegen beide Adapter dieselben Zahlen" — im Repo **unbelegt**: `EVALS.md`
§8 fuehrte eine Postgres-Zeile mit vollen Zahlen und einem Bericht, den es weder auf der
Platte noch im Repo noch in `git log --all` gab. Am 2026-09-16 liefen beide Adapter
nacheinander; vier Berichte liegen im Repo. Die Gegenprobe gegen einen stillen Rueckfall auf
`memory` lief ueber die Datenbank selbst: `chunks` mit `vektor vector(64)`, zehn Zeilen,
`tenant_id` und beide ACL-Spalten. Die alte Zeile vom 2026-09-10 traegt jetzt „kein Bericht"
und ist **nicht heilbar** — der Dateiname traegt die Laufzeit.
Was offen bleibt, ist nicht der Adapter, sondern die Regelmaessigkeit: ohne CI mit Datenbank
misst niemand den SQL-Pfad ausser von Hand, und damit auch nicht das zweite Kompilat der
ACL-Regeln (ADR-0014). Docker zur Voraussetzung jedes Laufs zu machen waere K5 aufzugeben,
nur ueber einen Umweg — deshalb gehoert die Frage zur CI-Schicht, nicht hierher.

### Thema: Etappe 3d — das Embedding wurde ein Port, und der Delta-Sync fiel ohne gebaut zu werden

**Status:** 🟢 Abgeschlossen 2026-09-11 als **ADR-0015** und **ADR-0016**. Jede Metrik unveraendert; ein zweiter Zyklus kostet null Einbettungen.
Die Etappe hat ihre eigene Ueberschrift widerlegt: „den Hash gegen ein Modell tauschen" haette
Schicht A und K5 mitgenommen, also wurde es ein **Port mit zwei Adaptern** (`hash`, `voyage`) —
dieselbe Antwort wie beim Chunk-Speicher. Und die Delta-Sync-Frage aus ADR-0011 fiel **gegen**
den Delta-Sync: teuer ist nicht der Ersatz, sondern der Einbettungsaufruf, also wird genau der
zwischengespeichert (nach **Art und Text**). Der Satz, an dem alles haengt: ein **Vektor**
traegt keine Berechtigung, ein **Chunk** traegt eine — deshalb darf man Vektoren
wiederverwenden und Chunks nicht. Vier Mutationen, vier Mal rot, nach dem Refaktorieren
erneut gefahren. Offen blieb allein der Lauf gegen den echten Dienst (eigenes Thema).

### Thema: Etappe 3c — der Postgres-Adapter und die K5-Entscheidung

**Status:** 🟢 Abgeschlossen 2026-09-10. Dieselbe Eval-Suite gegen zwei Adapter, in **jeder** Metrik identisch; K5 bleibt gruen (ADR-0013).
Neu: `store/postgres.js` mit pgvector, `pg` 8.23.0 (null neue Schwachstellen), `docker-compose.yml`,
`npm run evals:postgres`, sechs Integrationstests. Die Etappe zerfiel in drei Schritte mit je
eigenem Tor: Port **asynchron** (alle Zahlen identisch), ACL-Regeln **eine Quelle / zwei
Kompilate** (ADR-0014, 3.13 unveraendert), dann erst der Adapter. **Die staerkste Probe:**
Mandantengrenze nur im SQL-Kompilat ausgehebelt — memory bleibt bei 0 %, Postgres springt auf
33,3 % mit Rueckgabewert 1. **Die Lehre:** der Adapter war der kleinere Teil; die Frage war,
wo die ACL-Regeln leben, wenn zwei Speicher sie brauchen. Und: mein erster Test fuer die
SQL-Klammerung war gruen, obwohl der Defekt drin war.

### Thema: Welche Vertikale — die offene Produktentscheidung

**Status:** 🟢 Abgeschlossen 2026-09-10 als **ADR-0010**. Besprechungsnotiz → Aktionspunkt → Ticket, Quelle ein geteiltes Notizenlaufwerk.
Den Ausschlag gab das Berechtigungsmodell, nicht der Anwendungsfall: drei uebereinanderliegende
Mechanismen (Ordner-Vererbung, Einzelfreigabe, Teilnehmerliste), jeder als **Regel**
formulierbar — das verlangt `EVALS.md` §4. Ticket-Triage haette eine ACL gehabt, die
`envelope.js` ohnehin schon abbildet; Kunden-Onboarding eine, deren Regeln aus einem
Organigramm statt aus einem Regelwerk kommen. Die Begruendung steht vollstaendig in ADR-0010,
der Umfang in `PRODUCT.md`. Tor eingeloest: 0 Vorlagenmarken, Trennlinie leer.

### Thema: Etappe 3b — erster Connector und Ausbreitung des Entzugs

**Status:** 🟢 Abgeschlossen 2026-09-10. `npm test` 179/179, Schicht A 28/28 + 32/32, **3.14 = 0 %** (0/6) nach einem Zyklus; 3.13 und 3.1–3.4 unbewegt.
Neu: Ebene ① `kernel/connectors/` (Port + `synchronisation.js`), `store.ersetzeQuelle`, die
Domaene `besprechung` mit `ontology.js`, `acl.js`, `vertrag.js` und `connectors/notizlaufwerk.js`.
Drei ADRs: 0010 (Vertikale), 0011 (vollstaendige Momentaufnahme, atomarer Ersatz statt
Delta-Sync), 0012 (`erlaubtePersonen` in der Envelope). **3.14 kann rot werden — belegt:**
`ersetzeQuelle` anhaengen statt ersetzen treibt sie auf 83,3 %; alles verwerfen laesst sie bei
0 % und die Vertragstreue auf 26/32 fallen. Genau dafuer ist `EZ-6` im Datensatz.

### Thema: Etappe 2 — messbare Autorisierung

**Status:** 🟢 Abgeschlossen 2026-09-09. `npm test` 138/138, Schicht A 28/28, **3.13 = 0 %** bei Nenner 10; K5 grün, Trennlinie leer.
Neu: Ebenen ② `context/` (envelope · embedding · ingest · store-Port + memory-Adapter ·
aufbau) und ③ `retrieval/` (filter · suche). Fünf ADRs gefallen: 0005 (hexagonale Achse,
löst einen Widerspruch zwischen `ARCHITECTURE.md` §7 und `engineering-discipline.md` auf),
0006 (Port), 0007 (Hash-Embedding), 0008 (Filter in die Abfrage kompiliert, fail-closed),
0009 (Envelope-Vererbung). **3.13 kann rot werden — belegt:** ohne die Mandantenprüfung
springt sie auf 37,5 %. Ebene ① `connectors/` bleibt bewusst leer bis Etappe 3.

### Thema: Etappe 1 — das QA-Tor `pruefer`

**Status:** 🟢 Abgeschlossen 2026-09-09. `npm test` 107/107, Schicht A 22/22; die vier Zusagemetriken unverändert, Kosten- und Kontextbaseline bewusst neu.
Neu: Spoke `agents/pruefer.js` mit strukturierter Ausgabe, State-Felder `istFreigegeben`
(`lastWins`) und `gruende`, Bremsen 5/6/7 statt der alten 5. Belegt: `RV-1` trägt
`bearbeiterAufrufe: 2` (der geforderte Beweis), und `SS-1` lässt den Prüfer dauerhaft
ablehnen — damit löst BREMSE 3 zum ersten Mal im Live-Pfad aus, statt nur zu existieren.
**Die Falle, die der Plan nicht kannte:** der Bearbeiter muss `istFreigegeben` bei jeder
neuen Fassung auf `null` zurücksetzen, sonst greift die Ablehnungs-Bremse sofort wieder.
Nachgetragen in `EXTEND.md` Schritt 2 und `docs/roadmap.md`.

### Thema: Etappe 0c — LangGraph 1.x und `npm audit`

**Status:** 🟢 Abgeschlossen 2026-09-09. langgraph 1.4.14, `npm audit` `high: 0`; ADR-0003 grün, Etappe 0 damit geschlossen.
Belegt: `npm test` 98/98 · Schicht-A-Bericht **Zeile für Zeile identisch** zum Stand vor dem
Sprung (einziger Unterschied: der Zeitstempel) · `npm run demo` Exit 0, sowohl aus frischem
Zustand als auch gegen den alten · ESLint unverändert 12 Warnungen / 0 Fehler.
Zwei Dinge, die der Plan nicht vorhergesehen hatte: LangGraph 1.x verlangt `zod ^3.25.32` als
Peer (3.23.8 → 3.25.76, bleibt in v3), und die einzige Bruchstelle im Quellcode war **nicht**
das State-Schema, sondern `serde.dumpsTyped` im Checkpointer — in 1.x asynchron geworden.
88 alte Checkpoints aus 0.2.74 spielten fehlerfrei zurück: der Sprung ist zustandskompatibel.

### Thema: Etappe 0b — Umbau auf die sechs Ebenen

**Status:** 🟢 Abgeschlossen 2026-09-09. Reine Umbenennung, null Logikänderung; ADR-0002 grün.
Belegt: Schicht-A-Bericht **Byte für Byte identisch** zum committeten Stand · `npm test` 98/98 ·
`npm run demo` Exit 0 · `ls src/kernel` ohne Fremdling · kein Dokument nennt mehr einen Pfad,
den es vor dem Umbau gab und jetzt nicht mehr gibt. Der Zielbaum ist als Vertrag nach
`ARCHITECTURE.md` §7 gezogen, `docs/roadmap.md` §3 auf einen Verweis gekürzt.

### Thema: Das Gerüst aufsetzen

**Status:** 🟢 Abgeschlossen. Kern, Beispiel-Domäne, Tests, Messinstrument und
Gedächtnis-Hook stehen. Belegt durch: `npm run demo` läuft Ende zu Ende, `npm test` 98/98
grün bei 90,5 % Abdeckung, `npm run evals` 20/20 Vertragstreue und deterministisch.

---

<!-- VORLAGE fuer ein neues Thema. Sie steht BEWUSST unterhalb von
     "## Abgeschlossene Themen": der Hook liest nur den Bereich zwischen
     "## Aktive" und "## Abgeschlossene" und filtert dort auf Zeilen, die mit
     "### " oder "**Status:**" beginnen. Ein HTML-Kommentar schuetzt davor NICHT --
     stand die Vorlage oben, wurde sie mitinjiziert und belegte ein Themenfenster.

     ### Thema: <Titel>
     **Status:** <Emoji + EIN abgeschlossener Satz — nur diese Zeile wird injiziert>
     <Fliesstext darunter: wo es steht, was blockiert, was als Naechstes kommt>
-->
