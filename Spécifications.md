# Description de la Solution

## Caractéristiques de la Solution

L’application repose sur un socle, et des parties spécifiques
(spécifique à une collectivité territoriale).

Voici le contenu du logiciel déployé (pour le site Internet ou pour les
applications) :

## Historique de la Solution
La version 1 de l’application était écrite en Sencha Touch.
La version 2 est écrite en AngularJS.

## Acteurs du projet

## Documentation Référencée

## Lexique / Glossaire

# Généralités fonctionnelles

## Acteurs

## Cas d’utilisations

### Cas d’utilisation « Trouver comment trier un déchet »

### Cas d’utilisation « Trouver un lieu »

### Cas d’utilisation « s’informer sur la filière tri »

# Règles Métier

## Règles métiers sur les recherches

### Élément recherché


| Id  | Règle | Commentaire |
| ------------- |: -------------: | ---------: |
| RM-RE_ELT-RECH_01 | Un élément recherché possède au moins les attributs suivants : un code, des mots clés, un nom. | |
| RM-RE_ELT-RECH_02 | Un code est unique, mais on ne tient pas compte de la casse. Exemple : les 2 identifiants sont identiques "Reem01" "reem01" | |
| RM-RE_ELT-RECH_03 | Un code est du texte. | |


RM-RE_ELT-RECH_04
Un nom est du texte.
RM-RE_ELT-RECH_05
Un élément recherché a si possible une image.
RM-RE_ELT-RECH_06
Un élément recherché a une source, qui contient la date.

### Mots clés

RM-RE_MOTS-CLES_01
Les mots clés sont séparés par le caractère ",".
Exemples corrects : ",pomme","pomme,", "pomme"
RM-RE_MOTS-CLES_02
Il n’y a pas de caractères "espace" inutile.
Exemple correct : "orange,pomme,"
Exemple incorrect : "orange ,pomme,"
RM-RE_MOTS-CLES_03
Il n’y a pas d’accents dans les mots clés.
Exemple : 'dechet'


Modes de recherche

  ---------------------- -----------------------------------------------------------------------------------------------------------------------
  ---------------------- -----------------------------------------------------------------------------------------------------------------------

## Règles métiers sur les remontées d'information

Commentaires

  -------------------- -----------------------------------------------------------
  -------------------- -----------------------------------------------------------

### Règles métiers sur les déchets

Déchets

  ------------------- --------------------------------------------------------------------------------------------------------------------------------
  ------------------- --------------------------------------------------------------------------------------------------------------------------------

Catégories usuelles

  ------------------ ------------------------------------------------------------------------------------------------------------
  ------------------ ------------------------------------------------------------------------------------------------------------

Emplacements

  -- ---------------------------------------------------------------------------------
  -- ---------------------------------------------------------------------------------

Horaires

  -- -----------------------------------------------------------------------------------------------------------------------------
  -- -----------------------------------------------------------------------------------------------------------------------------

## Règles métiers images
            ---------------------

Images

  ------------------ ---------------------------------------------------------------------------------------------------------------
  ------------------ ---------------------------------------------------------------------------------------------------------------

Originaux

  -- --
  -- --

## Règles métiers transverses
            --------------------------

  ------------------- ------------------------------------------------------------------------------------------------------------------------------
  ------------------- ------------------------------------------------------------------------------------------------------------------------------

  --------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------
  --------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Règles métiers navigation
            -------------------------

  ------------------ ---------------------------------------------------------------------------------------------------------------------------------------------------
  ------------------ ---------------------------------------------------------------------------------------------------------------------------------------------------

## Règles métiers interactions avec le téléphone

  ---------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------
  ---------------------- ---------------------------------------------------------------------------------------------------------------------------------------------------------------

1.  1.  1.  Règles métiers gestion des langues
            ----------------------------------

  ------------------- ----------------------------------------------------------------------------------------------------
  ------------------- ----------------------------------------------------------------------------------------------------

## Règles métiers accessibilité
            ----------------------------

  -------------------- --------------------------------------------------------------
  -------------------- --------------------------------------------------------------

## Règles métiers Neutralité du net
            --------------------------------

  ----------------------- ------------------------------------------------------------------------------------------------
  ----------------------- ------------------------------------------------------------------------------------------------

## Règles métiers paramétrage
            --------------------------

  -- --
  -- --

1.  1.  1.  

  -- --
  -- --

1.  1.  1.  Règles métiers 
            ---------------

# Temp

## Autorisations


L’application fournit du contenu en lecture, mais pas de modification.
Toutes les fonctionnalités sont donc accessibles à tous les
utilisateurs.

## Navigation
        --------------------------------------

&lt;Si l’application utilise des fonctions de « mailing » préciser ici
de quelle façon doit être utilisé l’outil mail.

Exemples : L’application envoi le mail immédiatement ; Les mails sont
stockés et envoyés toutes les heures ;L’adresse mail utilisée pour le
FROM est xxx ;L’administrateur de l’application est en copie de tous les
mails… &gt;

## Gestion des langues
        -----------------------------------------------

&lt;Définir ici les règles de gestion des langues au sein de
l’application.

Préciser quelles sont les langues que l’application gère ; Comment
passer d’une langue à l’autre ; Comment sauvegarder la préférence de
l’utilisateur ; Est-ce que le navigateur choisit la langue « locale » au
système, dans le cas d’une application web.…&gt;

>Workflow
        ------------------------------------

&lt; Indiquer si l’application repose sur un Wokflow global de
validation &gt;

1.  1.  <span id="anchor-21"></span>Accessibilité
        -----------------------------------------

&lt; Définir ici quels sont les moyens mis en place au sein de
l’application pour une utilisation par les personnes déficientes
visuelles ou pour tout autre type de handicap.&gt;

1.  1.  <span id="anchor-22"></span>Traitements planifiés
        -------------------------------------------------

&lt; Fournir ici la liste des traitements planifiés.Indiquer la
fréquence, l’horaire de démarrage.&gt;

1.  <span id="anchor-23"></span>Diagrammes d’activités
    ==================================================

&lt; Insérer ici les diagrammes d’activités principaux, en particulier
si l’application repose sur un Workflow de validation &gt;

1.  <span id="anchor-24"></span>Fonctionnalités détaillées
    ======================================================

&lt;Décrire ici de manière globale les relations entre chaque
fonctionnalité du projet. En quelques lignes.&gt;

Recherche unique

Sur la première page, L’utilisateur a possibilité de trouver directement
ce qu'il cherche concernant le tri : une association, un déchet…

Exemple : Jean cherche comment trier une bouteille de vin : il tape
« vin ». L’application fournit une liste comportant « bouteille de
vin », « bouchon de liège », « impasse du vin ».

Recherche intelligente

-   Plusieurs termes.

    Si on saisit plusieurs termes dans une recherche, les résultats sont
    la somme de tous les résultats. Les éléments correspondant à
    plusieurs termes sont affichés en premier.

    Exemple “voiture” et “huile” renvoie “huile végétale”, “huile de
    friture”, “bouteille d’huile”, “batterie de voiture”.

-   Singulier-pluriel.

    Si on fait une recherche, on peut mettre au singulier ou au pluriel.
    Dans une première phase, on retirera uniquement le “s” à la fin des
    mots, même si cela n’est pas toujours pertinent (exemple “sens”
    équivaut à “sen”).

-   Accent

    Pour une recherche, les accents ne sont pas pris en compte.

    Exemple “lamoricière” équivaut à “lamoriciere”.

Pour les lieux, on présente par les lieux présentés en fonction de la
distance vis à vis de la localisation actuelle.

Sur les recherches par adresse, on ne garde que le nom. Exemple “rue de
Lamoricière” correspond à la recherche “lamoricière”.

1.  1.  <span id="anchor-25"></span>Fonctionnalité “Nom” / Evolution “nom”
        ------------------------------------------------------------------

        1.  ### <span id="anchor-26"></span>Description

&lt;Description du processus, de la fonctionnalité d’un point de vue
utilisateur &gt;

&lt;Pour chaque fonctionnalité présentée, décrire CE QU’ELLE FAIT et non
pas COMMENT elle le fait.&gt;

1.  1.  1.  ### <span id="anchor-27"></span>Règles métier

&lt;Règles métiers, règles de gestion associés à la fonctionnalité
décrite. &gt;

  ---- -------------------------
  ---- -------------------------

1.  1.  1.  ### <span id="anchor-28"></span>Données

&lt;Faire le distinguo entre les données fournies à la fonctionnalité
(en entrée) des données gérées par la fonctionnalité (traitement) de
celles générées (en sortie).

Faire une description détaillée des données si nécessaire: : Name – Code
- Abréviation/Short description - Type (texte, numeric..) – Length –
Semantic - Référence values list - Value limits

Lister toutes les données nécessaires (de référence)&gt;

1.  1.  1.  ### <span id="anchor-29"></span>Ecrans / Affichage

&lt;Présenter les règles spécifiques à cette fonctionnalité en terme
d’affichage, de gestion des règles d’ergonomie, de transition entre les
écrans, de formatage de données, de contrôles fait sur les saisies
utilisateur, …

Lister l’ensemble des éléments présentés à l’utilisateur: menu, boutons,
listbox….&gt;

1.  1.  1.  ### <span id="anchor-30"></span>Interconnexions

<span id="anchor-31"></span>&lt;Liste les applications ou autres
fonctions avec lesquelles des données sont échangées.

Définir les règles d’échange:

Type de communication (Synchrone, asynchrone)

Fréquence (Quotidien, Hebdomadaire, Mensuel, Annuel, …)

Volumétrie

Mécanismes de sécurité

Principes d’alertes / Surveillance

…

&gt;

1.  1.  1.  ### <span id="anchor-32"></span>Workflow

&lt; Indiquer si la fonctionnalité repose sur un Wokflow de validation
&gt;

1.  1.  1.  ### <span id="anchor-33"></span>Rapports

&lt;Décrire de manière exhaustive le contenu du rapport :

Différentes sections de données (structuration hiérarchique, …) mode de
sélection des données

Type de présentation (Impression, Fichier texte, Export vers Excel, PDF,
…)

Template utilisé si particuliers

Liste des colonnes, …&gt;

1.  1.  1.  ### <span id="anchor-34"></span>Aide utilisateur

&lt;Définir, si nécessaire, le mode d’aide qui est proposé à
l’utilisateur pour la fonctionnalité: Manuel Utilisateur, Aide en ligne,
Info bulle… &gt;

1.  1.  <span id="anchor-35"></span>Fonctionnalité “Nom” / Evolution “nom”
        ------------------------------------------------------------------

        1.  ### <span id="anchor-36"></span>Description

        2.  ### <span id="anchor-37"></span>Règles métier

…

# Annexes

## Annexe 1
