# Changelog

Alle nennenswerten Änderungen an diesem Projekt. Das Format folgt lose
[Keep a Changelog](https://keepachangelog.com/de/1.1.0/), die Versionen
[Semantic Versioning](https://semver.org/lang/de/).

## [Unreleased]

### Hinzugefügt — CODEOWNERS

- `.github/CODEOWNERS` names the maintainer as owner of every path; the repository ruleset requires a code-owner review for pull requests from others (the maintainer and the auto-merge app bypass it). Tags cannot be moved or deleted, and the default branch cannot be force-pushed or deleted.

### Geändert

- Contact address is now mail@ollornog.de.

### Geändert — tests/run_all.py auf Englisch

- Comments, tests and notes no longer name private infrastructure (a host or a private tool); wording is neutral. No behaviour change.
- Docstring und Bilanzzeilen von `tests/run_all.py` sind englisch (alle Repos sind englisch).

### Geändert — Python 3.13–3.15 (Testkit 0.37.0)

- Die Matrix fährt 3.13/3.14/3.15, `requires-python` ist `>=3.13` (die letzten drei stable Python-Reihen; 3.15.0 erschien am 2026-10-09).

### Geändert — Testkit 0.36.3: Text-Schnellweg, Textprüfung, Pins der Auto-Merge-Vorlage

- Ändert ein Stand nur Text von der Erlaubnisliste des Kits (`*.md` in der Wurzel, `docs/`, `backlog/`,
  `changelog.d/`), fährt `scripts/check.sh` nur `tests/test_repo.py` (Hygiene, Links, Anker, Frontmatter) statt der
  vollen Suite; die Pflicht-Checks laufen weiter und melden grün. Entscheidung: `scripts/_nur_text.sh`, im Zweifel
  volle Suite.
- Neue Prüfung auf tote Links und Anker sowie kaputtes Frontmatter in Markdown.
- Dependabot hebt `actions/create-github-app-token` hier nicht mehr (`ignore`): Den Pin besitzt die Vorlage, er
  kommt mit `repokit sync`. Vorher wurde jeder solche PR nie grün.

### Geändert — Auto-Merge mit GitHub App (Kit 0.33.0)

- Veraltete Dependabot-Zweige (Branch-Schutz „aktuell“) zieht der Auto-Merge per App-Token und Rebase nach;
  gemergt wird mit dem App-Token, der Push startet die Workflows des Standardzweigs selbst. Ohne App unverändert.

### Geändert — Dependabot-Auto-Merge aus der repokit-Vorlage (Kit 0.30.1)

- Updates mergen selbst, sobald die Pflicht-Checks grün sind — **auch Majors** (PO 2026-10-11).
  Von Hand bleiben nur fremde Commits, ein Ökosystem ohne Abnahme, eine Action, die auf dem PR
  nicht läuft, und ein roter Pflicht-Workflow; dann steht ein Kommentar am PR.
- Gemergt wird erst, wenn jeder Pflicht-Workflow für genau diesen Kopf gelaufen und grün ist.
- Der Workflow kommt aus einer Vorlage; `tests/_kit/manifest.py` prüft ihn mit.

### Geändert — Workflow-Rechte

- `dependabot-auto-merge.yml`: Schreibrechte (`contents`, `pull-requests`, `actions`) nur noch am
  Job, oben `permissions: {}` (M6/B1, least privilege). Begründete zizmor-Ausnahme für den
  Auslöser `workflow_run`: kein Checkout, kein PR-Code, Herkunft per API geprüft. Ein
  Schwachstellen-Tor (`audit.yml`) folgt mit der ersten Abhängigkeit — heute gäbe es nichts
  aufzulösen, und ein Lauf über null Pakete prüft nichts.

### Geändert — Tests

- Geteilte Testbasis auf repokit 0.27.1. `tests/test_repo.py` ruft die neue Prüfung
  `pruefe_parallel_worker`: Die Worker-Zahl paralleler Testläufe kommt aus `CI_KERNE`, nie aus
  einer Erkennung der Kerne (`nproc`, `cpu_count`, `-n auto`).

### Hinzugefügt — Drei neue Hygiene-Wächter (geteilte Testbasis auf repokit 0.14.0)

Alle drei schließen Lücken, die vorher **grün aussahen**:

- **Dateiliste vollständig.** `pruefe_geheimnisse([], …)` ist grün — eine leere oder
  unvollständige Dateiliste war von „alles sauber" nicht zu unterscheiden. Die Suite zählt
  jetzt gegen `git ls-tree -r HEAD` statt gegen eine Mindestzahl, weil der reale Fall nicht
  „leer" war: über `git archive` fehlte einmal das ganze `.github/`, also genau die Dateien,
  die die Workflow-Prüfungen ansehen sollen.
- **Keine blanken fremden Hostnamen.** `pruefe_adressen` sieht nur URLs **mit** Schema, das
  Muster für private Infrastruktur verlangt **drei** Namensteile — eine blanke
  Second-Level-Domain fiel durch beide. Der freigegebene Grundstock (`python.org`,
  `devguide.python.org`, `flaticon.com`) ist durchgesehen; jede **neue** Adresse wird rot.
- **`persist-credentials: false` an jedem `actions/checkout`.** Ausdrücklich **eigene
  Härtung, kein belegter Standard** — GitHub empfiehlt es nirgends. Seit `checkout@v6` liegt
  das Token in `$RUNNER_TEMP` statt in `.git/config`; es zählt dort, wo nach dem Checkout
  fremder Code läuft. Keine Ausnahme nötig: kein Job hier pusht über die git-Zugangsdaten,
  das Release läuft über `gh release create` mit `GITHUB_TOKEN`.

### Geändert — Python 3.12 ist die neue Untergrenze (Matrix 3.12 / 3.13 / 3.14)

`requires-python` steigt von `>=3.10` auf `>=3.12`, die CI fährt **3.12, 3.13, 3.14** statt
3.10 / 3.12 / 3.13.

Dahinter steht keine Zahl, sondern ein Fenster: **die letzten drei stable Minors**. Python 3.10
geht am 31.10.2026 EOL — eine Version, die niemand mehr fährt, ist eine Zusage ohne Deckung.
Die Obergrenze bleibt bewusst bei 3.14: 3.15 erscheint am 01.10.2026, kommt aber erst ins Gate,
wenn sie auch wirklich gelaufen ist.

Geführt wird die Matrix jetzt an **einer** Stelle (`repokit`, `tests/_kit/python_matrix.json`);
das CI-Abbild `ci-python-web` trägt dieselben drei Interpreter.

### Hinzugefügt — Backlog im Repo (`backlog/`)

Meilensteine, Aufgaben und **Entscheidungen (ADR)** liegen als Markdown mit Frontmatter unter
`backlog/`, geprüft von der Testsuite (`python3 scripts/_backlog.py list|check|index`).
Verworfene Entscheidungen werden nicht gelöscht, sondern bekommen `status: verworfen` und
`superseded_by`.

### Geändert

- **Geteilte Testbasis auf repokit 0.7.0** (`repokit sync`): bringt `tests/_kit/headers.py` mit —
  Prüfungen für Security-Header und Cookie-Flags. 1pipe setzt derzeit keine eigenen Cookies, die
  Datei liegt für später bereit. `STANDARD_POLICY` verlangt bewusst kein HSTS: das setzt der
  Reverse-Proxy, eine App-Suite kann es gar nicht sehen.
- **Projekt in `1pipe` umbenannt** (vormals ChatWisMe): Repository, Paketname, README und
  Übersetzung, Badges, Sicherheits-/Community-Dateien und Kontaktadresse.
- **Logo** auf `docs/pipe.png` (Rohrfitting statt Mikrofon) gewechselt; zwei weitere
  Pipe-Varianten `docs/pipe-2.png`/`docs/pipe-3.png` liegen als Alternativen bei. Bildnachweis
  (Flaticon, vectorsmarket15) im README beider Sprachfassungen ergänzt.
- **Bildnachweis** verlinkt jetzt direkt die Autorenseite (statt der Flaticon-Suchseite) und
  öffnet in neuem Tab; einheitliches Format `Icon: … PNG Image by … - flaticon.com`.

## [0.1.0] - 2026-07-12

### Hinzugefügt

- **Repo-Gerüst** nach dem Bootstrap der übrigen öffentlichen Repos, noch vor dem Anwendungscode:
  MIT-Lizenz, zweisprachige Doku (Root Englisch, Übersetzungen unter `i18n/`), Verhaltenskodex,
  Sicherheitsrichtlinie, Mitwirken-Leitfaden, geteilte Testbasis (`tests/_kit/`), gehärtete CI
  (SHA-gepinnte Actions, `permissions:`, `ubuntu-latest`) und Dependabot.
- **Logo** `docs/microphone.png` im README-Kopf beider Sprachfassungen.
