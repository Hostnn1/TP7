# ADR 006 : déploiement par image publiée sur ghcr.io

Date : 03/12/2026 · Auteurs : [noms du groupe]

## Contexte
Jusqu'à la séance 8, l'image Docker de MaintAI n'existait que sur le PC qui l'avait construite, et les tests ne tournaient que si quelqu'un pensait à les lancer. Le chef de projet exige une version en service qui soit testée et remplaçable par la précédente en une minute.

## Options étudiées
1. Copier le code sur le PC de déploiement et faire `docker build` : simple, mais exige Python/le code là-bas, et la version qui tourne n'est pas forcément celle qui a passé les tests.
2. Publier l'image sur ghcr.io depuis la CI (tag `v*`) et la télécharger (`docker compose up`) : l'image est celle qui a passé les tests ; le PC de déploiement n'a besoin que de Docker. Il faut rendre le paquet public (ou s'authentifier) et dépend de GitHub.
3. Plateforme managée (Kubeflow, Azure ML) : puissante, mais coût et complexité disproportionnés pour un seul modèle et une petite équipe.

## Décision
Option 2. Un tag `v*` déclenche la CI : tests verts, puis build et push de `ghcr.io/<compte>/maintai:<tag>` avec le `GITHUB_TOKEN` temporaire (aucun mot de passe écrit). Le modèle et `data/sensors.csv` sortent du même run, en artefact `maintai-modele`. Sur le PC de déploiement : `compose.yaml`, un `.env` écrit à la main (`MAINTAI_IMAGE`, clé d'API), et `models/` + `data/` à côté. La version qui tourne est une seule ligne du `.env`.

## Retour arrière
Remettre dans `.env` le tag précédent (ex. `MAINTAI_IMAGE=ghcr.io/<compte>/maintai:v0.5.0`) puis `docker compose up -d` : quelques secondes, car l'image est déjà sur le PC.

## Conséquences
- Facilite : version traçable (tag = image = tests verts), déploiement sans Python, retour arrière en une ligne.
- Coûte : modèle transmis à la main (artefact à télécharger), `.env` non versionné à recréer, paquet à rendre public, dépendance à GitHub, aucun redéploiement automatique.
- À surveiller : cohérence modèle/image (même run), dérive des données (`python -m maintai.drift`), et le jour où plusieurs modèles ou serveurs justifieront une vraie plateforme.
