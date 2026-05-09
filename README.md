# Trading — Processus Kasper 7 Étapes

Stratégie de trading documentée à partir de la vidéo **"Mon Processus de Prise de Trade de A à Z"** de Kasper (YouTube, 2 mai 2026).

## Contenu du dépôt

| Fichier | Description |
|---|---|
| `kasper-7-etapes.md` | Processus complet détaillé étape par étape |
| `kasper-strategy.pine` | Indicateur Pine Script v6 pour TradingView |
| `conversation-resume.md` | Résumé de la session de travail avec Claude |

## Résumé rapide

Le processus repose sur **7 étapes** avant chaque prise de trade :

1. **Météo** — Contexte de marché (tendance vs range) + Equal Highs/Lows
2. **News** — Calendrier économique + Twitter + Financial Juice
3. **Order Blocks** — Top-down analyse 4H → 1H → 30m → 15m → 5m → 1m
4. **Scénarios** — Anticiper les 2 mouvements les plus probables
5. **Confirmation** — CHoCH / FVG / Clôture de bougie
6. **Exécution** — Entrée sans hésiter si confluence validée
7. **SL/TP** — Stop au-dessus de l'OB, TP vers la prochaine poche de liquidité

## Actif principal
**XAU/USD (Or)** — Timeframes favoris : 5 min et 15 min

## TradingView
Le script Pine détecte automatiquement :
- Equal Highs / Equal Lows (liquidité)
- Order Blocks (bullish & bearish)
- Fair Value Gaps (imbalances)
- CHoCH (Change of Character)
- Signaux BUY/SELL avec SL et TP calculés

> ⚠️ L'étape 2 (news économiques) n'est pas automatisable en Pine Script — elle doit être vérifiée manuellement.
