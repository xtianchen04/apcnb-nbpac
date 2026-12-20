# REPRISE — Site APCNB / NBPAC

Mis à jour le 20 décembre 2026.

## À quoi ça sert
Site bilingue de l'Association professionnelle de criminologie du Nouveau-Brunswick : code de déontologie, adhésion, répertoire, formation, publications, consultation.

## Où c'est publié
**www.apcnb-nbpac.ca** (une redirection depuis l'adresse Vercel de secours est dans `vercel.json`).

## Où est le code et services
- Code : ce dépôt, branche `main`. Site statique ; des scripts Node (`generate-docs.js`, `generate-pdf.js`) produisent les documents Word et PDF.
- Services : Vercel.

## État actuel
Dernier commit le 29 octobre 2026 (code de déontologie). Les pages « espace membre » et « espace formateur » sont à vérifier : si elles sont statiques, elles ne protègent aucun contenu.

## Branches non fusionnées
`claude/claude-md-1797552350` (documentation, autre session).

## Comment relancer
```bash
npm install
npx serve .       # voir README.md pour la structure
```

## Comptes à vérifier
GitHub, Vercel, registraire du nom de domaine apcnb-nbpac.ca.
