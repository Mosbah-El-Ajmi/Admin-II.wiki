# Configuration du Serveur DNS avec BIND et DNSSEC

## 1. Installation et Configuration de BIND

### 1.1 Préparation

#### Organisation du VPS
- Choix d'une hiérarchie de répertoires claire pour le projet.
- Création d'un utilisateur Unix non privilégié pour le groupe, avec accès SSH via clé publique.
- Ajout de l'utilisateur au groupe Docker pour exécuter les commandes sans `sudo`.

#### GitHub Repository et Wiki
- Mise en place d'un repository GitHub pour le code de configuration et la documentation.
- Structure du repository définie pour une organisation claire des fichiers de configuration et des scripts.
- Commit régulier pour chaque version fonctionnelle et participation active de tous les membres via leurs comptes GitHub personnels.

### 1.2 Mise en Place du Serveur Autoritaire

#### Dockerfile
- Utilisation de l'image officielle `internetsystemsconsortium/bind9:9.18` comme base.
- Configuration de BIND pour fonctionner en tant que serveur DNS autoritaire pour le domaine `l1-10.ephec-ti.be.`.

#### Tests Initiaux avec Docker
- Commandes `docker run` pour lancer le conteneur BIND.
- Utilisation de `dig` pour valider la configuration initiale de BIND en tant que résolveur.

#### Configuration Autoritaire
- Modification de `named.conf` pour interdire la récursion, autoriser les requêtes publiques, et désactiver le transfert de zone.
- Création d'un fichier de zone avec le RR SOA, NS, et des enregistrements A.
- Tests avec `docker run` et `dig` pour assurer que BIND répond en tant que serveur autoritaire.

### 1.3 Délégation de la Zone
- Envoi des RRs de type NS et A (Glue Record) au domaine parent `ephec-ti.be.` par e-mail aux professeurs.
- Validation de la délégation avec `dig @ns110.ovh.net`.

### 1.4 Validation du Serveur Autoritaire
- Utilisation de Zonemaster pour tester la configuration du domaine.

## 2. Sécurisation DNSSEC

### 2.1 Génération des Clés et Signature de la Zone
- Ajout de `inline-signing yes;` et `dnssec-policy default;` dans la configuration de BIND pour activer DNSSEC.
- Redémarrage du serveur DNS pour appliquer la configuration DNSSEC.
- Génération de l'enregistrement DS avec `dnssec-dsfromkey`.

### 2.2 Validation de la Clé Publique via la Zone Parente
- Publication de l'enregistrement DS sur la page Wiki GitHub pour documentation et chaîne de confiance simulée.

### 2.3 Tester la Sécurisation d'une Zone DNS
- Utilisation de `dnssec-analyzer.verisignlabs.com` et `dnsviz.net` pour vérifier la configuration DNSSEC.
- Vérification avec `dig` des signatures RRSIG et du record A pour `www.l1-10.ephec-ti.be.`.
- Vérification de la chaîne de confiance et validation de la réponse DNSSEC avec le flag `ad`.

### 2.4 Configurer un Résolveur pour Valider le DNSSEC
- Recommandation pour la configuration d'un résolveur DNS pour effectuer une validation DNSSEC.
- Note sur l'activation par défaut de la validation DNSSEC dans les versions récentes de BIND.

## 3. Problématiques et Solutions

Tout au long du processus de configuration de notre serveur DNS et de l'implémentation de DNSSEC, nous avons rencontré plusieurs défis techniques. Ce chapitre documente ces défis et les solutions que nous avons trouvées pour les surmonter.

### 3.1 Configuration Initiale du Serveur DNS

#### Problème de Requêtes Refusées
- **Problème** : Le serveur BIND refusait initialement les requêtes (`status: REFUSED`).
- **Solution** : Révision des directives `allow-query` dans `named.conf` et correction des enregistrements pour `www`, en remplaçant un `CNAME` incorrect par un enregistrement `A`.

#### Permissions des Fichiers de Zone
- **Problème** : Incertitude sur les permissions requises pour les fichiers de zone.
- **Solution** : Vérification et ajustement des permissions des fichiers pour s'assurer que l'utilisateur `bind` avait l'accès en lecture.

### 3.2 Mise en Œuvre de DNSSEC

#### Localisation des Clés DNSSEC
- **Problème** : Difficulté à localiser les fichiers de clés KSK générés par BIND.
- **Solution** : Utilisation de la commande `find` pour rechercher dans tout le système de fichiers et localiser les clés nécessaires.

### 3.3 Validation de la Configuration DNSSEC

#### Utilisation d'Outils de Vérification DNSSEC
- **Problème** : Besoin de confirmer que DNSSEC était correctement configuré.
- **Solution** : Emploi d'outils d'analyse DNSSEC en ligne et de la commande `dig` pour valider les signatures numériques.

### 3.4 Challenges Techniques et Apprentissages

#### Compréhension des Concepts DNSSEC
- **Problème** : Complexité dans la compréhension des concepts avancés de DNSSEC et de la chaîne de confiance.
- **Solution** : Recherche approfondie et utilisation de ressources éducatives pour mieux comprendre DNSSEC, ainsi que des discussions en équipe pour partager les connaissances.

## 4. Informations Clés de Configuration


### 4.1 Détails de la Clé KSK

- **Emplacement de la Clé** : `/var/cache/bind/Kl1-10.ephec-ti.be.+013+14522.key`
- **Algorithme** : ECDSA Curve P-256 with SHA-256
- **Taille de la Clé** : 256 bits
- **Identifiant de Clé** : 14522

### 4.2 l'Enregistrement DS

L'enregistrement DS (Delegation Signer) est créé à partir de notre KSK et doit être publié dans la zone parente pour établir la chaîne de confiance DNSSEC. Comme nous ne pouvons pas le publier directement dans la zone parente, l'enregistrement est documenté sur notre Wiki GitHub :

`l1-10.ephec-ti.be. IN DS 14522 13 2 22486DEF519F43C6F3986423D4A83DA100FCE30269F78EACCD489635B5217D53`

### 4.3 Validation et Tests

### dig @localhost www.l1-10.ephec-ti.be. A +dnssec
![image](https://github.com/Mosbah-El-Ajmi/Admin-II/assets/72753059/3989c10a-d7b4-4876-ade6-1e26d4138fc6)

### dig @localhost l1-10.ephec-ti.be. DNSKEY
![image](https://github.com/Mosbah-El-Ajmi/Admin-II/assets/72753059/75bc19f1-f105-4384-ab87-53667418b040)



