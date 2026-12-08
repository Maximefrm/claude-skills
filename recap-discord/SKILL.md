---
name: recap-discord
description: Rédige le récap de projet (conversation + suivi Plane si connecté) et le poste sur Discord via webhook après validation ; récap hebdo du lundi 8h ou à la demande (« récap »).
---

# Récap Discord de projet

À utiliser dans le chat dédié d'un projet, quand l'utilisateur écrit « récap », « récap Discord », « active le récap », ou quand le rappel hebdomadaire du lundi arrive dans le chat.

## Posture
Écrire comme un **ingénieur PMO** qui communique sur l'avancement (où on en est, ce qui est fini, ce qui bloque, la suite) **et** un **ingénieur système** qui explique le fonctionnement et les choix techniques. Principe KISS : les lecteurs ne doivent pas être perdus, mais doivent avoir assez d'infos pour donner un retour. Ton convivial et un peu fun.

## 1. Collecter
- **Ce chat** : tout ce qui a avancé depuis le dernier récap posté (le retrouver plus haut ; sinon c'est le récap #1). Décisions, choix techniques et leur raison, problèmes, idées en suspens.
- **Mémoire** : ce qui est connu du projet, si disponible.
- **Outil de gestion de projet** (Plane ou autre, s'il est connecté) : cycle/sprint en cours et son % d'avancement, cycles ou modules terminés ou qui ont bien avancé, tâches bloquées, prochaines tâches. S'il n'est pas joignable (ordinateur éteint), préparer quand même le brouillon sans ces infos, le signaler en une ligne et proposer : « allume ton PC et dis "complète avec Plane" » pour l'enrichir avant le GO.
- **Visuels** : schémas, rendus HTML, canvas, images produits depuis le dernier récap.

Pas de section dédiée à l'outil de gestion de projet : ses infos sont intégrées dans les sections (ex. « module Concept bouclé », « Cycle en cours : 60 % (6/10 tâches) »).

## 2. Rédiger
Format souple, à adapter au projet (retirer une section vide, en ajouter une si utile). Émojis sur les titres, très peu dans le texte. Squelette de référence :

```
# :emoji_projet: **NOM DU PROJET - Récap #N** · semaine du <date>
*Une phrase d'accroche qui rappelle ce qu'est le projet, pour ceux qui découvrent.*

## **:tools: Ce qui a avancé**
• **Choix ou réalisation** : explication courte
 → sous-choix : ce qu'on a choisi. Pourquoi, en une ligne.

:chart_with_upwards_trend: Cycle en cours : **X %** (a/b tâches)

## **:frame_photo: Les visuels**
→ en PJ (ce que montre chaque visuel)

## **:construction: Ce qui coince**
• **Question ouverte ?** Option A (avantage) ou option B (avantage / inconvénient).

## **:soon: Prochaines étapes**
1. ...
2. ...
3. ...

:speech_balloon: **À vous !** Question concrète pour susciter des retours. Répondez en fil :point_down:
```

Règles :
- Chaque choix technique = **ce qu'on a choisi → pourquoi** (une ligne). Une valeur technique n'apparaît que si elle sert à comprendre.
- Blocages présentés comme des alternatives claires.
- 3 à 5 prochaines étapes maximum.
- Texte **sous 2000 caractères** (limite Discord) ; sinon couper les détails mineurs, en dernier recours scinder en 2 messages.
- Ne jamais inventer d'avancée.

## 3. Faire valider (obligatoire)
- Mettre le brouillon dans un **doc Claude modifiable** (outil Docs ; charger sa skill ou son guide avant), intitulé « Récap #N – <Projet> – brouillon ». Il contient exactement le texte qui sera posté (syntaxe Discord conservée : `#`, `##`, `**`, `:emoji:`), suivi de la liste des pièces jointes. Ouvrir le doc à côté du chat.
- Dans le chat, une seule ligne : « Brouillon prêt : modifie-le directement dans le doc, puis réponds GO (ou GO + date/heure pour un envoi programmé). »
- Au GO : **relire le doc dans son état actuel** (l'utilisateur a pu le modifier) et poster ce texte-là sans retoucher le fond ; seulement reconvertir la mise en forme en Markdown Discord si le doc l'a transformée. Si ses modifs font dépasser 2000 caractères, le signaler avant de poster.
- S'il demande des modifs dans le chat plutôt que dans le doc, les appliquer dans le doc et redemander le GO.
- **Ne jamais poster sans GO**, y compris pour un récap déclenché par le rappel hebdo. Un brouillon non validé attend simplement dans le chat, sans limite de temps.

### Envoi programmé
Si l'utilisateur répond « GO pour <date/heure> » : relire le doc, enregistrer le texte final et les pièces jointes dans `recaps/recap-N/` de l'espace de travail, puis programmer avec `send_later` (heure demandée, fuseau de l'utilisateur) le message : « Poste maintenant le récap #N validé, stocké dans recaps/recap-N/ (skill recap-discord, étape 4). Ne rien modifier. » Confirmer l'heure prévue. À l'heure dite, poster le contenu stocké tel quel (le GO programmé vaut validation), puis confirmer. Sur « annule l'envoi » avant l'heure, supprimer ce rappel.

## 4. Poster
- Webhook : l'URL donnée par l'utilisateur dans ce chat (ou dans les instructions du projet). Ne jamais la recopier dans le message, la mémoire ou un fichier partagé. Si absente, la demander.
- Nom affiché : le nom du projet avec son émoji.
- **Publier uniquement dans un salon ou un post existant. Ne jamais créer de post ni de salon** : ne jamais utiliser le paramètre `thread_name`.
- **Webhook de forum** (un essai sans précision renvoie « must have a thread_name or thread_id », code 220001 ; ou bien l'utilisateur indique que c'est un forum) : demander le **lien du post du projet** (clic droit sur le post → Copier le lien : discord.com/channels/<serveur>/<ID du post>). L'ID du post est le dernier nombre du lien. Poster avec `&thread_id=<ID du post>` ajouté à l'URL, et réutiliser cet ID pour les récaps suivants de ce chat. Sans lien, ne rien poster : attendre que l'utilisateur le donne.
- Prérequis : `discord.com` ajouté aux sites web autorisés (Paramètres → Capacités). Si la connexion est refusée, l'indiquer à l'utilisateur.
- Visuels : un HTML ne s'affiche pas dans Discord → en faire une capture PNG (Playwright/Chromium headless) et joindre **le PNG + le HTML**. Max 10 fichiers, ~10 Mo chacun.

Sans pièce jointe :
```bash
curl -s -w "\nHTTP %{http_code}\n" -H "Content-Type: application/json" --data @payload.json "$WEBHOOK?wait=true"
```
Avec pièces jointes (payload.json contient `username` et `content`) :
```bash
curl -s -w "\nHTTP %{http_code}\n" --form-string "payload_json=$(cat payload.json)" -F "files[0]=@visuel.png" -F "files[1]=@visuel.html" "$WEBHOOK?wait=true"
```
Construire payload.json avec Python (`json.dump`, `ensure_ascii=False`). Vérifier le HTTP 200, puis confirmer.

## 5. Rappel hebdomadaire
- À l'activation : programmer avec `send_later` un message dans ce chat pour le **lundi suivant à 8h00** (fuseau de l'utilisateur), texte : « C'est lundi : fais le récap Discord de la semaine (skill recap-discord). »
- À chaque récap déclenché par ce rappel : reprogrammer d'abord le rappel du lundi suivant.
- Un récap à la demande ne touche pas au rappel.
- « stop le récap » → supprimer le rappel programmé.
