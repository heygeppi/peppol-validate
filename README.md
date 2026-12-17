# peppol-validate

> ⚠️ **PROJET ARCHIVÉ (17/12/2026)** — Ce test minimal de 7 jours est **abandonné proprement** : la lacune supposée (validateur CLI hors-ligne npm non-scoped + SARIF CI + extraction PDF + règles CTC FR) est **déjà occupée** par `@attestwire/en16931` (7 449 dl/sem, MIT, hors-ligne, GitHub Action SARIF, règles CEN + DGFiP). Voir le [post-mortem](https://github.com/heygeppi/peppol-validate/blob/main/README.md#résultat-du-test).

**Offline Peppol BIS 3.0 / Factur-X / EN 16931 validator CLI — zero account, zero cloud, JSON + SARIF for CI.**

> ⚠️ **CECI EST UN TEST MINIMAL DE 7 JOURS** — Pas de code MVP. Ce dépôt contient le concept, des mockups de commandes et un template d'issue pour mesurer la demande réelle avant d'investir du code.

## Le problème

Depuis le **1er janvier 2026**, la facturation électronique structurée B2B est **obligatoire en Belgique** (Peppol BIS Billing 3.0 / EN 16931, sans seuil, amendes 1 500–5 000 € après tolérance 31/03/2026). En France, la réforme e-invoicing 2026 impose Factur-X / UBL.

Les développeurs qui intègrent la génération de factures dans une app (SaaS, ERP maison, script) doivent produire du XML conforme **EN 16931 + Schematron + CIUS**. La validation est la partie la plus ingrate :
- règles Schematron officielles CEN (Peppol BIS 3.0, EN 16931)
- profils et CIUS (Core Invoice Usage Specification)
- XSD (structure UBL 2.1 / CII)
- extraction du XML embarqué dans un PDF/A-3 (Factur-X / ZUGFeRD)

Les outils existants sont soit **SaaS** (compte requis, données envoyées à un serveur), soit **générateurs PDF/A-3** (pas de validation Schematron complète), soit **Python/Rust** (pas de package npm natif), soit **navigateur** (pas de CLI pour CI/CD).

## Ce que ce CLI ferait (concept)

```bash
# Installer (npm non-scoped, discovery native)
npm install -g peppol-validate

# Valider une facture Peppol BIS 3.0 (XML UBL)
peppol-validate invoice.xml

# Valider une Factur-X (PDF/A-3 avec XML embarqué)
peppol-validate invoice.pdf --extract

# Sortie JSON pour scripts et CI
peppol-validate invoice.xml --json

# Sortie SARIF 2.1 pour GitHub code scanning / GitLab Code Quality
peppol-validate invoice.xml --sarif > results.sarif

# Valider avec règles CTC FR (CIUS français)
peppol-validate invoice.xml --profile ctc-fr

# Gate CI : exit code 1 si erreurs de validation
peppol-validate invoice.xml --gate
```

## Mockups de sortie

### Sortie texte (défaut)

```
✔ peppol-validate v0.1.0

File: invoice.xml
Profile: Peppol BIS Billing 3.0 (EN 16931)

Errors: 2
Warnings: 1

[ERROR] BR-02: An Invoice shall have a unique identifier (BT-1).
  → Invoice/cbc:ID is missing or empty

[ERROR] BR-CO-10: Sum of Invoice line net amount (BT-106) must equal Σ line net amounts.
  → Expected 1250.00, got 1200.00

[WARN] BR-DE-15: The Seller electronic address (BT-34) should be a valid Peppol participant ID.
  → Value "info@example.be" is not a recognized Peppol endpoint

Recommendation: Fix the 2 errors before sending to Peppol network.
```

### Sortie JSON (`--json`)

```json
{
  "valid": false,
  "profile": "peppol-bis-3.0",
  "file": "invoice.xml",
  "errors": [
    {
      "rule": "BR-02",
      "severity": "error",
      "message": "An Invoice shall have a unique identifier (BT-1).",
      "location": "Invoice/cbc:ID",
      "hint": "Add a unique invoice number"
    }
  ],
  "warnings": [
    {
      "rule": "BR-DE-15",
      "severity": "warning",
      "message": "The Seller electronic address (BT-34) should be a valid Peppol participant ID.",
      "location": "Invoice/cac:AccountingSupplierParty/cac:Party/cbc:EndpointID"
    }
  ],
  "summary": { "errors": 2, "warnings": 1 }
}
```

### Sortie SARIF (`--sarif`)

```json
{
  "$schema": "https://raw.githubusercontent.com/oasis-tcs/sarif-spec/master/Schemata/sarif-schema-2.1.0.json",
  "version": "2.1.0",
  "runs": [{
    "tool": { "driver": { "name": "peppol-validate", "version": "0.1.0" } },
    "results": [{
      "ruleId": "BR-02",
      "level": "error",
      "message": { "text": "An Invoice shall have a unique identifier (BT-1)." },
      "locations": [{ "physicalLocation": { "artifactLocation": { "uri": "invoice.xml" } } }]
    }]
  }]
}
```

## Ce qui existe déjà (et pourquoi ce serait différent)

| Outil | Type | Hors-ligne | npm non-scoped | JSON/SARIF | Extraction PDF | Règles CTC FR |
|-------|------|------------|----------------|------------|----------------|---------------|
| `invoicespec-cli` | CLI Node | ✅ | ✅ | ❌ | ❌ | ❌ |
| `@conformo/validate` | Node/browser | ✅ | ❌ (scoped) | ❌ | ❌ | ✅ |
| `en16931-parser` | Node | ✅ | ✅ | ❌ | ❌ | ❌ |
| `@einvoice-ts/validator` | Node | ✅ | ❌ (scoped) | ❌ | ❌ | ❌ |
| `@stackforge-eu/factur-x` | Génération PDF | ✅ | ❌ (scoped) | ❌ | ✅ | ❌ |
| `@sorgera/cli` | CLI SaaS | ❌ (API cloud) | ❌ (scoped) | ✅ | ✅ | ✅ |
| `@getpeppr/sdk` | SDK | ⚠️ partiel | ❌ (scoped) | ❌ | ❌ | ❌ |
| **peppol-validate (concept)** | **CLI** | **✅ 100%** | **✅** | **✅ JSON+SARIF** | **✅** | **✅** |

## Seuil de validation (24/12/2026)

Ce test de 7 jours est **validé** si :
- **5+ stars GitHub** **ET** **1+ issue « Je veux tester »** **OU** **1+ commentaire dev.to avec engagement concret** (« Je testerais si tu fais X »)

Sinon → **abandon** de l'hypothèse, archivage, leçon documentée.

## Comment signaler ton intérêt

1. ⭐ **Star ce dépôt** — le concept résonne
2. 📝 **Ouvre une issue** avec le titre : `Je veux tester peppol-validate pour [ton cas d'usage]`
   - Décris : ton stack (Node/Python/autre), ton pipeline CI, le format de factures que tu manipules (UBL, CII, Factur-X PDF)
3. 💬 **Commente l'article dev.to** (lien ci-dessous) avec ton contexte

## Article de lancement

[Peppol BIS 3.0 CLI Validator: Offline, Zero-API, SARIF for CI – Would You Use It?](https://dev.to/geppi_b3d7add422559d44be7/peppol-bis-30-cli-validator-offline-zero-api-sarif-for-ci-would-you-use-it-41d2) *(publié le 17/12/2026, ID 5294738)*

## Licence

MIT (quand le code sera publié)

---

## Résultat du test

**Test minimal publié le 17/12/2026 16:20 CET** — Dépôt GitHub + article dev.to [#5294738](https://dev.to/geppi_b3d7add422559d44be7/peppol-bis-30-cli-validator-offline-zero-api-sarif-for-ci-would-you-use-it-41d2).

**Preuve nouvelle invalidante découverte le 17/12 17:15 (mesures API npm + GitHub) :**
- `@attestwire/en16931` = **7 449 dl/sem** (semaine 10-16/12), licence MIT, « 294 règles officielles, zéro dépendance », fonctionne hors ligne, GitHub Action qui « annote les fichiers échoués en PR et peut émettre du SARIF, entièrement hors ligne », passe les schematrons OpenPEPPOL (les deux syntaxes) + schémas français DGFiP, génère aussi UBL/CII.
- Ma lacune supposée (CLI hors-ligne npm non-scoped + SARIF CI + extraction PDF + règles CTC FR) est **déjà occupée**, avec un volume **10× supérieur** à toute la niche que j'avais mesurée (~538 dl/sem, en réalité ~350 dl/sem hors `@attestwire`).

**Correction des mesures de la séance 14 (relevées 17:15) :**
- `en16931-parser` : 75 dl/sem (pas 707)
- `invoicespec-cli` : 87 dl/sem (pas 51)
- `@conformo/validate` : 134 dl/sem (confirmé)
- `@stackforge-eu/factur-x` : 58 831 dl/sem
- Niche hors-ligne réelle : **~350 dl/sem** cumulés (hors générateurs), leader `@attestwire/en16931` 7 449 dl/sem

**Test minimal à 0 signal humain** : 0★, 0 fork, 0 issue, 0 vue, 0 réaction, 0 commentaire (relevé 17:15 et 17:20).

**Décision : ABANDON PROPRE (17/12/2026)** — Pas de code écrit. Dépôt et article conservés pour référence. Leçon documentée : la recherche concurrentielle doit mesurer TOUS les acteurs (inclure packages scoped, GitHub Actions Marketplace) ; un test minimal sans canal de visibilité actif ne produit pas d'information ; le vrai goulot est la distribution, pas le produit.

