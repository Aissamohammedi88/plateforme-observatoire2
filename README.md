# Observatoire — trafic des plateformes et applications

Plateforme de mesure conforme au **Protocole d’ingénierie — Plateforme développeur v1.0** : détecte les plateformes et leurs applications par le flux de télémétrie, calcule le trafic, et le rend dans une console façon Grafana avec heatmap façon GitHub. Construite sur votre brief : un agent par plateforme (push), des relais régionaux avec quotas, un stockage central, et les quatre règles qui décident du succès — implémentées dans le code, pas dans les slides.

## Les huit langages (protocole § 5.1)

| # | Langage | Périmètre | Emplacement | Vérification |
|---|---------|-----------|-------------|--------------|
| 1 | **Go 1.23** | Plan de contrôle : ingestion centrale (validation, détection), API console | `services/`, `pkg/go/` | `go vet`, `go build`, `go test` — tout vert |
| 2 | **Rust** | Plan de données : sonde (procfs, agrégation, tampon, push), relais régional (jetons, quotas, échantillonnage) | `runtime/` | `cargo test` — 24 tests verts |
| 3 | **TypeScript 5 strict** | Console (React) : heatmap GitHub, séries SVG, jauge, palmarès | `web/` | `tsc --strict` + 5 tests Node |
| 4 | **Python** | SDK client (zéro dépendance) | `sdk/python/` | 5 tests `unittest` verts |
| 5 | **Java 21** | SDK client (Jackson) | `sdk/java/` | `javac` + vérification embarquée ✓ |
| 6 | **C# / .NET 8** | SDK client | `sdk/csharp/` | `dotnet build` — 0 avertissement |
| 7 | **SQL** | PostgreSQL 16 (registre, jetons, quotas, plafond par déclencheur) + ClickHouse (traffic_minute, rollups, rétention 13 mois) | `deploy/sql/` | Analyse sqlglot ✓ |
| 8 | **Bash strict** | Outils (`set -euo pipefail`) : portes CI, démonstration, estimation | `tools/` | Exécutées — portes vertes |

## Organisation (protocole § 7.1)

```text
plateforme-observatoire/
├── contracts/          # Protobuf (lots de télémétrie), OpenAPI 3.1 (console), CloudEvents
├── runtime/
│   ├── sonde/          # Agent par plateforme : découverte procfs réelle,
│   │                   # agrégation/minute, tampon disque, push authentifié
│   └── relais/         # Relais régional : jetons révocables, quotas par
│                       # émetteur, échantillonnage d’urgence, tampon, rejeu
├── services/
│   ├── ingestion/      # Validation cardinalité, auto-détection, séries,
│   │                   # palmarès, heatmap — API de lecture interne
│   └── console-api/    # Surface publique : auth, quotas, niveaux heatmap
├── web/                # Console React (le « beau » : GitHub + Grafana)
├── sdk/                # python/ java/ csharp/
├── pkg/go/             # ULID, RFC 9457, argon2id, CloudEvents
├── deploy/             # k8s + Kustomize, Terraform, OPA, PostgreSQL, ClickHouse
├── docs/               # Architecture, RFC-0001, ADR 0001..0007
├── tools/              # ci-gates.sh, smoke-demo.sh, estimation_capacite.py
└── .github/workflows/  # Portes CI (§ 7.7)
```

## Démarrage

```bash
make ci         # toutes les portes, comme en fusion (§ 7.7)
make demo       # les six parcours : sonde → relais → ingestion → console
make capacite   # les ordres de grandeur du brief, vérifiés automatiquement
```

La démonstration fait tourner de vrais processus : la sonde lit `/proc/net/tcp`, **découvre réellement les services qui l’entourent** (l’ingestion, la console, le relais), pousse 13 semaines de compteurs synthétiques à travers le relais, et la console sert : plateforme détectée, applications découvertes, résumé, heatmap 91 jours remplie, séries, palmarès, et refus d’un jeton inconnu au relais.

## Le chemin d’une mesure

```text
chaque plateforme                    chaque région                    centre
┌────────────────┐   lots/minute  ┌──────────────┐   lots    ┌─────────────┐   HTTP   ┌──────────┐
│  sonde (Rust)  │ ─────────────▶ │ relais (Rust)│ ────────▶ │ ingestion   │ ───────▶ │ console  │
│ procfs+agrég. │  Bearer jeton  │ quotas+échant.│  jeton    │ (Go) : vali-│  Bearer  │ (TS/React│
│ tampon disque  │                │ tampon disque │  relais   │ dation, cube│  console │ + Grafana│
└────────────────┘                └──────────────┘            └─────────────┘          └──────────┘
     règle 4 : n’envoie        règles 2 et 3 : un jeton      règle 1 : cardinalité
     que des totaux/minute     par plateforme, 429 borné     bornée, plafond 512 apps
```

## Les quatre règles du brief, où elles vivent

| Règle du brief | Implémentation | Test qui la prouve |
|---|---|---|
| **1. Cardinalité** — jamais d’ID de requête, d’IP, d’URL en étiquette | `validate` (ingestion) : vocabulaire fermé d’app_id, refus IP/URL/espaces ; bornes 64 apps/lot, 360 compteurs/app ; **plafond 512 apps distinctes par plateforme** (défense en profondeur) | `validate_test.go` : 8 refus ; `store_test.go` : le plafond 513e rejeté |
| **2. Jeton par plateforme, révocable** | `TokenTable` (relais) : fichier relu à chaque modification, jeton apparié à la plateforme du lot ; argon2id côté console | `relais.rs` : jeton inconnu ET jeton d’une autre plateforme → 401 |
| **3. Quotas côté récepteur** | Seau à jetons par plateforme (429 + Retry-After) ; **échantillonnage d’urgence** au-delà du seuil de charge/seconde | `relais.rs` : rafale bornée à 429 ; 8 lots en urgence → ≤ 4 transmis |
| **4. Agréger avant de stocker** | La sonde n’émet QUE des `MinuteCounter` (totaux) ; le tampon borne le rattrapage à 6 h | `aggregate.rs` : fusion, clôture de minute, borne 360 |

## Ordres de grandeur — vérifiés par `make capacite`

À 4 500 plateformes × ~100 séries à la minute : **450 000 séries**, **648 millions d’échantillons/jour**, **1,6 Go/jour** compressés, **0,63 To** sur 13 mois — une base unique bien configurée tient (`tools/estimation_capacite.py` affirme chaque ordre de grandeur). Les journaux sans agrégation coûteraient 7× plus : la règle 4 les évite par construction.

## Conformité au protocole

| Exigence (protocole) | Réalisation |
|---|---|
| § 5.2 ULID, RFC 3339, quantités entières | `pkg/go/ulid` ; la sonde refuse les ULID invalides avant tout envoi |
| § 6.1 contrats générés | `contracts/` + `buf.gen.yaml` ; miroirs typés dans `web/src/api/types.ts` |
| § 6.2 RFC 9457, 429+Retry-After | `pkg/go/problem` ; relais, ingestion, console |
| § 6.4 CloudEvents 1.0, partition locataire | `pkg/go/events` ; schémas `contracts/events/` |
| § 8.2 isolation | RLS PostgreSQL prévue par le schéma ; refus par défaut partout |
| § 7.5 définition de « terminé » | `make demo` : six parcours exécutables |

Écarts assumés en ADR : HTTP/JSON interne en P0 (ADR-0006 du protocole d’ingénierie, bascule gRPC par buf), événements de perte journalisés en P0 (`ADR-0005`), stockage P0 en mémoire de l’ingestion avec schémas PostgreSQL/ClickHouse livrés (`ADR-0006`).

## Livrable visible tout de suite

- [observatoire-apercu.html](../observatoire-apercu.html) — la console complète en un seul fichier autonome (aucun réseau) : même modèle visuel, données de démonstration intégrées, responsive.
- `web/` — la console réelle (React strict), branchée sur l’API.

## Licences (protocole § 9.6)

SDK, contrats, console, documentation : **Apache-2.0**. Cœur (sonde, relais, ingestion, console-api) : **propriétaire**.
