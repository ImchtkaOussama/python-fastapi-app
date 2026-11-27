# TP 8 – Stratégies GitHub Actions

## Q1. Combien de jobs sont générés ?

6 jobs :
- Ubuntu + Python 3.11
- Ubuntu + Python 3.12
- Ubuntu + Python 3.13
- Windows + Python 3.11
- Windows + Python 3.12
- Windows + Python 3.13

## Q2. Combien de jobs au total ?

6 jobs : 5 combinaisons après exclude et 1 combinaison ajoutée par include.

## Q3. Que se passerait-il si vous tentiez d'exclure la combinaison 3.14 ?

La combinaison 3.14 serait ajoutée après l'application de exclude, car exclude s'applique avant include.

## Q4. Quelle est la différence entre fail-fast true et false ?

- true : les autres jobs en cours ou en attente peuvent être annulés après un échec.
- false : tous les jobs continuent leur exécution.

## Q5. Donnez deux raisons d'utiliser max-parallel en entreprise.

1. Limiter la consommation des ressources et réduire les coûts.
2. Contrôler la charge des runners.