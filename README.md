# claude-skills

Mes skills pour Claude.

## recap-discord

Rédige un récap d'avancement de projet et le poste sur Discord via un webhook, **uniquement après validation**.

- **Sources** : la conversation du chat dédié au projet, la mémoire de Claude et, si connecté, l'outil de suivi de projet (Plane) : avancement du cycle, modules terminés, tâches bloquées.
- **Format** : accroche, ce qui a avancé (choix → pourquoi), visuels en pièces jointes, ce qui coince, prochaines étapes, appel aux retours. Posture PMO + ingénieur système, ton convivial.
- **Validation** : brouillon dans un doc Claude modifiable, puis « GO » (ou « GO pour <date/heure> » pour un envoi programmé).
- **Rythme** : chaque lundi à 8h via un rappel dans le chat, ou à la demande avec « récap ».
- **Discord** : publie seulement dans un salon ou un post existant, ne crée jamais de post. Pour un forum, demande le lien du post du projet.

### Installation

1. Ajouter le dossier `recap-discord/` comme skill dans Claude (zipper le dossier en `recap-discord.skill` si l'import le demande).
2. Dans Claude : Paramètres → Capacités → Sites web autorisés → ajouter `discord.com`.
3. Créer un webhook dans le salon ou le forum Discord visé (Paramètres du salon → Intégrations → Webhooks).
4. Dans le chat du projet : coller l'URL du webhook (et le lien du post si c'est un forum), puis écrire « active le récap Discord ».

L'URL du webhook ne doit jamais être commitée : quiconque l'a peut poster dans le salon.
