# ASBL Envole-Toi — Site Web Officiel (`envoletoi.be`)

Refonte complète et moderne du site institutionnel de l'**ASBL Envole-Toi** (Bruxelles), dédiée à l'accompagnement des jeunes issu(e)s des services agréés de l'Aide à la Jeunesse vers l'autonomie.

## Aperçu du projet

* **Architecture légère et rapide** : Site statique 100 % HTML5 / CSS3 / JavaScript Vanilla, prêt pour un déploiement instantané sur **Vercel**.
* **Design institutionnel chaleureux & accessible** : Typographie éditoriale (*Fraunces* + *Plus Jakarta Sans*), palette forêt & terre cuite, mode clair / sombre et mise en page responsive stable de `320px` à `2560px+`.
* **6 onglets complets** :
  1. **Accueil** : Mission de l'ASBL, chiffres clés de l'Aide à la Jeunesse à Bruxelles (~4 200 jeunes pris en charge, <500 en SRG, ~80 sorties à 18 ans/an), objectif d'expansion immobilière (`13 → 30 chambres`) et valeurs (*Dignité, Respect, Éthique*).
  2. **À propos d'Envole-Toi** : Présentation des maisons d'accueil (*« Le 105 »* à Woluwe-Saint-Pierre, *« La Villa »* à Wezembeek-Oppem, et *330 Av. de la Couronne* à Ixelles), trombinoscope du Conseil d'Administration, du Comité d'Admission et de l'équipe socio-éducative (*Elisabeth Van Meenen* & *Yves Worme*), et historique depuis 2015.
  3. **Candidatures des jeunes** : Les 10 défis de l'autonomisation et téléchargement direct des deux dossiers officiels PDF à envoyer à `admissions@envole-toi.be` :
     * **Partie 1** (`assets/documents/Envole-Toi_Candidature_partie1.pdf`) : Modèle de lettre de motivation (avec signatures du candidat, du référent et du directeur de l'institution), *Projet individuel* et *Charte (Règlement d'ordre intérieur)*.
     * **Partie 2** (`assets/documents/Envole-Toi_Candidature_partie2.pdf`) : Grille d'évaluation des objectifs à atteindre en préparation au second entretien (-1 / 0 / 1) et observations de l'éducateur-référent.
  4. **Nous soutenir** : Calculateur de don belge avec estimation de la déduction fiscale (45 % dès 40 €/an via la Fédération Froidure `BE33 2100 3989 5546` + Numéro de Registre National), générateur dynamique de **QR Code bancaire SEPA (norme EPC)**, copie rapide d'IBAN et formulaire pour le Comité Immobilier.
  5. **Informations** : Visite de **Sa Majesté la Reine Mathilde** (5 décembre 2017, 125e anniversaire de la SRPE), chronologie officielle des actualités et FAQ filtrable par profil.
  6. **Contacts** : Coordonnées officielles (`105 Rue François Gay, 1150 Bruxelles`, BCE `636.793.221`, Moniteur belge `09/09/2015`), carte interactive et formulaire orienté par service.

## Structure du dépôt

```text
envole-toi/
├── index.html
├── README.md
├── vercel.json
└── assets/
    ├── conseil/
    │   ├── peter.gangsted.png
    │   ├── anne.geerinckx.png
    │   ├── francoiscandenbosch.png
    │   ├── Marguerite-Berton.jpg
    │   ├── Nathalie-Royer-240x240.jpg
    │   ├── yveline-malherbe.jpg
    │   └── elisabeth-van-meenen.jpg   # (ajoutez sa photo ici)
    ├── documents/
    │   ├── Envole-Toi_Candidature_partie1.pdf
    │   └── Envole-Toi_Candidature_partie2.pdf
    └── informations/
        └── imagedereine1.jpg
```

## Déploiement sur Vercel

1. Importez ce dépôt GitHub sur [vercel.com/new](https://vercel.com/new).
2. Laissez **Framework Preset** sur `Other` et le répertoire de sortie par défaut (`.`).
3. Cliquez sur **Deploy** : le site est en ligne en quelques secondes.
4. Ajoutez le domaine personnalisé `envoletoi.be` dans **Settings → Domains**.
