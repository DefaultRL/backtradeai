# tradebackAI (v.10)

Application web autonome (single-file HTML) dédiée au backtesting systématique, à l'optimisation génétique continue et à l'export **Pine Script v6 (`strategy()`)** pour TradingView, conçue pour une utilisation fluide sur mobile et desktop.

## Fonctionnalités clés

- **Moteur de recherche continue (Agent IA)** : boucle de mutation/sélection sur des génomes composés de **5 familles d'indicateurs orthogonaux** (1 maximum par famille) :
  - **Tendance** : `SMA200`, `EMA20_50`, `DONCHIAN20`, `SUPERTREND`
  - **Momentum** : `NONE`, `RSI14`, `MACD`, `ZSCORE20`, `ROC12`
  - **Volatilité** : `NONE`, `CHOP14`, `BBSQUEEZE`, `ATR_FILTER`
  - **Volume / Flux** : `NONE`, `VWAP`, `OBV`, `MFI14`, `CMF20`
  - **Session** : `NONE`, `OPR`, `ASIA_SWEEP`, `PARIS_00H`
- **Validation Walk-Forward & seuil 10K+ trades** :
  - Découpage Out-of-Sample configurable (4, 5 ou 6 blocs).
  - Seuil minimum de trades paramétrable (`minTradesInp`, par défaut `10 000`) avec deux modes : **Multi-TF + Boot** (pool multi-régimes + *block-bootstrap* pour les unités courtes `1m`, `5m`, `15m`, `1h`) ou **Série unique**.
- **Stress-Test automatique** : vérification du champion sous frais doublés (`×2`) et variations `SL/RR ±10 %`.
- **Données de marché** : téléchargement des klines Binance (`BTCUSDT`) avec repli automatique sur un générateur synthétique multi-régimes si l'API est indisponible ou limitée.
- **Hall of Fame & persistance locale** : sauvegarde automatique des 20 meilleures stratégies dans `localStorage` (`tradebackai_v7_mem`) et export JSON (`tradebackai-v7-champion.json`).
- **Export Pine Script v6** : génération et copie en un clic d'un `strategy()` prêt pour TradingView (commission, slippage, SL/TP ATR, limite de durée en bougies et alertes webhook JSON).

## Déploiement (GitHub Pages)

1. Renomme le fichier HTML retenu (ex. `tradebackAI-v7-fixed.html`) en `index.html` à la racine du dépôt.
2. Active **GitHub Pages** sur la branche principale (`Settings` → `Pages`).
3. Ouvre l'URL publiée sur mobile ou ordinateur : aucun build ni serveur backend n'est requis.

## Contrôles & boutons principaux

- **Charger BTC 5 ans** : récupère l'historique selon le timeframe sélectionné (`1m`, `5m`, `15m`, `1h`, `4h`, `1d`).
- **Recherche Continue / Pause Agent IA** : démarre ou met en pause la boucle d'optimisation.
- **Reset Mémoire** : efface l'état et le Hall of Fame stockés localement.
- **Export JSON** : télécharge les paramètres du champion courant.
- **Générer Pine Script v6 / Copier Pine v6** : affiche ou copie le code Pine v6.

## Limites & bonnes pratiques

- **Bootstrap statistique** : le *block-bootstrap* permet d'atteindre 10 000+ trades sur des horizons courts, mais ne remplace pas des données historiques indépendantes supplémentaires.
- **Fiabilité JS** : lors d'éditions manuelles du script, évite les retours à la ligne non échappés dans les chaînes littérales et conserve la liaison des événements dans `bindEvents()` avant l'initialisation des données.
