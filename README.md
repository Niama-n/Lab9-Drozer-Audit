# LAB 9 : Audit Android avec Drozer — Analyse personnalisée

Ce laboratoire a pour objectif de guider une démarche d'audit Android sur l'application volontairement fragile **Diva**. Je vais expliquer le travail en profondeur, en utilisant un vocabulaire différent pour rendre cette analyse plus personnelle et plus didactique.

## Pourquoi ce labo est intéressant

Ce TP n'est pas seulement une suite de commandes : il s'agit de comprendre comment un composant Android mal configuré peut devenir une porte d'entrée pour un attaquant. Drozer est un outil adapté à ce type d'évaluation, car il permet d'interroger directement les éléments exposés de l'application depuis l'extérieur.

### Les points clés analysés
* Mettre en place un environnement d'audit cohérent avec l'émulateur et ADB.
* Se connecter à l'agent Drozer installé sur l'appareil.
* Examiner la structure de l'application à partir du manifeste Android.
* Localiser les composants exposés (Activities, Services, Broadcast Receivers, Content Providers).
* Vérifier les permissions et identifier les erreurs de configuration critiques.

---

## Étape 1 : Mise en place de l'environnement

Je commence par installer les deux éléments indispensables :

1. `drozer-agent.apk` sur l'appareil Android.
2. `DivaApplication.apk` comme application cible.

La connexion se fait via ADB, ce qui permet de piloter l'appareil depuis la machine hôte. Cette première phase est essentielle : sans agent Drozer actif, nous ne pouvons pas analyser les composants internes de l'application.

## Étape 2 : Création de la liaison Drozer

Pour dialoguer avec l'agent Drozer, je redirige le port TCP `31415` de l'émulateur vers ma machine. Cette redirection est le pont qui me permet d'ouvrir une session interactive avec Drozer.

Ensuite, j'ouvre la console Drozer et je m'assure que la communication fonctionne : l'agent doit être en écoute et la session doit être stable.

---

## Étape 3 : Identification du package cible

La première commande utile consiste à retrouver le nom du package de l'application installée. Cela permet de s'assurer que l'on travaille bien sur la bonne cible.

Dans le cas du TP, le package retenu est : `jakhar.aseem.diva`.

Une fois le package identifié, je récupère les informations générales :
* l'UID de l'application
* le répertoire de données
* les permissions déclarées dans le manifeste

Ces éléments donnent déjà un premier aperçu du modèle de menace : l'application demande-t-elle des permissions excessives ? Est-elle susceptible de manipuler des données sensibles ?

---

## Étape 4 : Analyse du manifeste Android

Le `AndroidManifest.xml` est le document de référence pour comprendre comment l'application s'expose.

Je l'extrais pour :
* identifier les activités déclarées,
* vérifier les services proposés,
* analyser les broadcast receivers,
* localiser les content providers.

Chaque composant exposé est un vecteur potentiel. Le manifeste nous montre le design voulu par le développeur, mais aussi les erreurs de configuration éventuelles.

---

## Étape 5 : Cartographie détaillée de la surface d'attaque

Je passe en revue les composants un par un.

### Activités exportées

Les activités sont des écrans ou des flux d'application. Quand une activité est exportée sans restriction, elle peut être déclenchée par une autre application.

Dans ce TP, des activités comme `APICredsActivity` et `APICreds2Activity` apparaissent avec `Permission: null`. Cela signifie qu'elles sont ouvertes à toute application du système, ce qui est dangereux si elles manipulent des données sensibles ou exécutent des actions sans contrôle.

### Services et Broadcast Receivers

Les services peuvent exposer des interfaces de fond, et les broadcast receivers peuvent écouter des événements système.

Ici, l'analyse montre qu'il n'y a pas de service exporté ni de récepteur de diffusion externe intéressant, ce qui limite ce vecteur.

### Content Providers exposés

Le point critique est le `NotesProvider` : un fournisseur de contenu exporté sans permissions.

Un content provider public peut laisser n'importe quelle application lire ou écrire des données si les protections ne sont pas correctement définies. Cela peut conduire à une fuite d'information ou à une manipulation de la base de données interne.

---

## Étape 6 : Vérification des URI du provider

Je liste les URI exposées par le provider à l'aide des commandes Drozer. Ces URI définissent les points d'accès aux données stockées.

Une URI sensible identifiée est :

`content://jakhar.aseem.diva.provider.notesprovider/notes/`

Elle indique un accès direct aux notes stockées par l'application. Si cette URI est accessible sans authentification, elle constitue une faille de confidentialité majeure.

---

## Conclusion personnelle

Ce laboratoire montre qu'une application Android peut être vulnérable non pas à cause d'une erreur de codage complexe, mais simplement à cause d'une mauvaise configuration de ses composants exposés.

En résumé :
* l'absence de restrictions sur certaines activités permet à une application malveillante de les invoquer,
* un provider exporté sans permissions facilite l'exfiltration ou la modification des données,
* Drozer fournit des commandes précises pour identifier ces points faibles et confirmer leur impact.

Cet exercice m'a permis de mieux comprendre le rôle de chaque type de composant Android et l'importance de verrouiller correctement le manifeste pour protéger la surface d'attaque.

## Realise par:
Niama Naftaoui
