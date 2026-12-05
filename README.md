# TP : MultiBranch PipeLine — HOSAYNI Mohamed

## Objectif
Configurer un **Multibranch Pipeline** sous Jenkins connecté à GitHub via un **Webhook** exposé par **ngrok**, permettant la détection et l'exécution automatiques des pipelines à chaque `git push` sur différentes branches (`main` et `dev`).

## Mise en place & Déroulement
1. **Tunnel ngrok** : exposition du serveur Jenkins local (`http://localhost:8080`) en HTTPS via `ngrok http 8080`.
2. **Webhook GitHub** : ajout d'un webhook sur le dépôt pointant vers `https://<NGROK_DOMAIN>/github-webhook/` avec le type `application/json` et l'événement `Just the push event` (réponse **HTTP 200** sur le `ping`).
3. **Vérification System Log Jenkins** : confirmation de la réception du webhook dans `Manage Jenkins -> System Log` (`PING webhook received`).
4. **Multibranch Pipeline** : création du job `MultiBranchPipeLine-HosayniMohamed` avec source **GitHub** et configuration **by Jenkinsfile** (`Jenkinsfile`).
5. **Déclenchement automatique multi-branches** :
   - Scan initial et build de la branche **`main`** (`#2`, `1 min 1 s`, sortie : `Hello DevOps, Today is Tuesday, 17 Avril 2026, V1`).
   - Création et push de la branche **`dev`** avec mise à jour de `Hello.java` ; détection automatique par webhook et exécution réussie de **`dev #1`** (`51 s`, sortie : `Hello DevOps, Today is Tuesday, 17 Avril 2026, V2 - dev branch`).

## Captures d'exécution

### 1. Tunnel ngrok actif
![Tunnel ngrok actif](images/01-ngrok.png)

### 2. Webhook GitHub (Ping HTTP 200)
![Webhook GitHub - Ping HTTP 200](images/02-github-webhook.png)

### 3. Jenkins System Log (Réception du Webhook)
![Jenkins System Log - Webhook reçu](images/03-jenkins-system-log.png)

### 4. Configuration du Multibranch Pipeline
![Configuration Multibranch Pipeline](images/04-multibranch-config.png)

### 5. Statut Multibranch (Branches `main` et `dev` vertes)
![Statut Multibranch - Branches main et dev](images/05-multibranch-status.png)

### 6. Console Output (Branche `dev` #1)
![Console Output - Branche dev](images/06-console-output.png)

## Rapport PDF
- [Rapport_TP_MultiBranchPipeline_HOSAYNI_MOHAMED.pdf](Rapport_TP_MultiBranchPipeline_HOSAYNI_MOHAMED.pdf)
