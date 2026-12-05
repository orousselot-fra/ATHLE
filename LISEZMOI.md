# Piste & Podium – déploiement

Le même code fonctionne sur **Cloudflare** et sur **Netlify**. Choisissez l'un des deux.

```
public/                  l'application (fichiers statiques)
worker.js, wrangler.toml version Cloudflare (Worker + Durable Object SQLite)
netlify/functions/api.mjs, netlify.toml   version Netlify (fonction + Netlify Blobs)
```

## Option A – Cloudflare (Workers)

Prérequis : un compte Cloudflare (le forfait gratuit suffit) et Node.js.

1. Dans ce dossier : `npx wrangler login` (une seule fois, ouvre le navigateur).
2. `npx wrangler deploy`
3. L'adresse s'affiche : `https://piste-podium.<votre-sous-domaine>.workers.dev`. Ouvrez-la sur le téléphone puis « Ajouter à l'écran d'accueil ».

Déploiement automatique depuis Git : Cloudflare → *Workers & Pages* → *Create* → *Import a repository*, commande de déploiement `npx wrangler deploy`.

Nom de domaine personnalisé : tableau de bord Cloudflare → votre Worker → *Settings* → *Domains & Routes*.

Essai en local avant déploiement : `npx wrangler dev` (adresse http://localhost:8787).

Notes :
- Les données des clubs sont conservées dans un Durable Object SQLite par club (créé automatiquement au premier usage, aucune base à configurer). Chaque club est traité une requête à la fois : pas de perte quand plusieurs personnes saisissent en même temps.
- Pour changer le nom du service, modifiez `name` dans `wrangler.toml`.

## Option B – Netlify

1. Mettez le dossier dans un dépôt GitHub, puis Netlify → *Add new site* → *Import from Git* (aucun réglage), **ou** `npx netlify-cli deploy --prod` dans ce dossier.
2. Le glisser-déposer (Netlify Drop) ne gère pas la fonction serveur : ne l'utilisez pas.

## Passer d'un hébergeur à l'autre

Les données d'un club sont stockées chez l'hébergeur et dans le navigateur de chaque utilisateur, propres à chaque adresse. En changeant d'adresse :

1. Sur l'ancienne adresse : onglet **Club → Sauvegarde → Exporter**.
2. Sur la nouvelle adresse : **Club → Sauvegarde → Importer**, puis **Créer le club**.
3. Invitez les autres membres avec les nouveaux codes (les anciens codes ne fonctionnent pas sur la nouvelle adresse).

## Fichiers d'exemple (dossier `exemples/`)

- `exemple-athletes.csv` : import de la liste des athlètes (Club → Importer → Athlètes).
- `exemple-competitions.csv` : import de compétitions, y compris des épreuves combinées (Club → Importer → Compétitions).
- `exemple-engagements.csv` et `exemple-engagements.txt` : engagements de 20 athlètes, en CSV ou au format texte d'une liste d'engagés (compétition → Préparation → Importer des engagements).
