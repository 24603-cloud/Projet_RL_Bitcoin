# Projet RL — Allocation Bitcoin / Cash

## Auteurs

Raghye Meissara Bilal & Taleb Mohamed

## Description

Ce projet applique l’apprentissage par renforcement à une décision d’allocation quotidienne entre cash et Bitcoin. L’environnement est entièrement écrit en Python, sans Gymnasium. L’agent observe un état discret construit à partir du momentum, de la volatilité, du drawdown et de sa position actuelle, puis choisit l’action `cash` ou `Bitcoin`.

Le notebook compare **SARSA**, **Q-learning** et **Double Q-learning**, avec des baselines, une évaluation hors échantillon, une analyse multi-graines, une sensibilité aux coûts de transaction, un bootstrap temporel et une ablation de l’état.

## Résultats principaux

Sur la période de test 2023–2024, avec la convention de récompense logarithmique nette de frais utilisée par l’environnement et les métriques :

| Stratégie | Rendement total | Sharpe | Drawdown maximal |
|---|---:|---:|---:|
| Cash | 0,00 % | 0,00 | 0,00 % |
| Buy & Hold | 463,52 % | 2,02 | −26,12 % |
| SARSA | 6,51 % | 0,36 | −7,15 % |
| Q-learning | 23,59 % | 0,75 | −11,30 % |
| Double Q-learning | 22,93 % | 0,49 | −31,22 % |

Ces résultats sont historiques et pédagogiques ; ils ne constituent pas un conseil financier.

## Exécution

Le fichier `Projet_RL_Bitcoin.ipynb` est déjà exécuté et contient les sorties. Pour le reproduire dans Google Colab :

1. Ouvrir le notebook dans Colab.
2. Exécuter **Runtime → Run all**.
3. Une connexion Internet est nécessaire pour télécharger le CSV public Bitcoin.

Les dépendances sont listées dans `requirements.txt`. Le notebook utilise uniquement `numpy`, `pandas` et `matplotlib` en plus de la bibliothèque standard Python.

## Données

Les prix historiques quotidiens BTC/USD proviennent du fichier public :

<https://raw.githubusercontent.com/Habrador/Bitcoin-price-visualization/main/Bitcoin-price-USD.csv>

La période utilisée est 2017–2024, avec entraînement avant le 1er janvier 2023 et test du 1er janvier 2023 au 31 décembre 2024.

## Structure du dépôt

- `Projet_RL_Bitcoin.ipynb` : notebook complet, commenté et exécuté ;
- `README.md` : présentation du projet et instructions ;
- `requirements.txt` : dépendances Python ;
- `.gitignore` : fichiers temporaires ignorés.

## Limites

Le projet ne modélise pas la liquidité, le slippage variable, les taxes, les limites d’exécution ou les changements de régime futurs. Le résultat Buy & Hold est présenté explicitement comme baseline : un agent RL ne doit pas être déclaré supérieur uniquement parce qu’il réduit le drawdown.
