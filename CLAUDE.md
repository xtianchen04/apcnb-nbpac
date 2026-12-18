# CLAUDE.md — Guide de reprise du projet APCNB / NBPAC

Site web bilingue (FR/EN) de l'Association professionnelle des criminologues du
Nouveau-Brunswick. Le propriétaire n'est pas développeur : expliquer en langage
simple, en français, et confirmer avant toute action difficile à annuler.

## En ligne
- Domaine officiel : https://www.apcnb-nbpac.ca (hébergé sur Vercel)
- `apcnb-nbpac.vercel.app` redirige vers le domaine officiel (voir `vercel.json`)
- Courriel de contact affiché : info@apcnb-nbpac.ca
- Branche unique : `main`

## Nature technique
- Site **statique** : HTML + CSS + JavaScript, sans serveur ni base de données.
- Ouvrir `index.html` dans un navigateur suffit pour le voir.
- Node.js sert uniquement à fabriquer les documents Word/PDF.

## Où trouver quoi
- Pages du site : `*.html` à la racine (accueil, adhésion, formation, FAQ, etc.)
- Style : `assets/css/` ; scripts : `assets/js/` ; traductions FR/EN : `assets/js/i18n.js`
- En-tête et pied de page partagés : `assets/js/layout.js`
- Documents de gouvernance (versions web) : `documents/`
- **Contenu source de tous les documents Word/PDF : `lib-content.js`**
- Fichiers téléchargeables générés : `telechargements/` (pdf-fr, pdf-en, Word, zip)
- Détails de structure : `README.md`

## Régénérer les documents après une modification de `lib-content.js`
```bash
npm install            # une seule fois
node generate-docs.js  # Word
node generate-pdf.js   # PDF
```
Penser à mettre à jour aussi la version web correspondante dans `documents/`
et le zip `telechargements/Documents-APCNB-Word-PDF.zip` si nécessaire.

## Conventions
- Tout texte visible doit exister en français ET en anglais.
- Nom FR : APCNB ; nom EN : NBPAC (le nom change selon la langue).
- Aucun secret ni clé dans le dépôt (il n'y en a aucun actuellement).

## État du projet (au 18 décembre 2026)
Dernier commit : 29 octobre 2026 (code de déontologie étoffé). Site publié.

### À finir
- Brancher les formulaires (contact, adhésion, sondages) sur un vrai service :
  pour l'instant rien n'est envoyé nulle part.
- Pages encore en **maquette/démo** : bottin des membres (`directory.js`),
  portail membre, portail formateur.
- Faire réviser par un conseiller juridique du N.-B. les statuts, le code de
  déontologie et les politiques.
- Vérifier adresse, courriels, numéro de C.P. et montants des cotisations.
- Le `README.md` est en partie périmé (parle de 12 documents au lieu de plus de 30,
  ancienne adresse `info@apcnb.ca`) : à mettre à jour.

## Services externes
Vercel (hébergement), Google Fonts (polices), unpkg/Lucide (icônes).
Le registrar du domaine .ca n'est pas documenté ici : à noter par le propriétaire.
