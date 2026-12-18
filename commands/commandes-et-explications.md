# Commandes et opérations documentées

Ce fichier récapitule les commandes relevées dans le document source. Vérifier les valeurs dépendantes de l'environnement (IP, utilisateur, périphérique) avant toute réutilisation.

## Capture 1 — Mise à jour de la liste des paquets

**Commande documentée :**

```bash
sudo apt update
```

**Objectif :** Récupérer les dernières informations des dépôts Ubuntu. Cette commande prépare l’installation des logiciels.

## Capture 2 — Mise à niveau du système

**Commande documentée :**

```bash
sudo apt upgrade -y
```

**Objectif :** Installer les mises à jour disponibles pour les paquets déjà présents sur le serveur.

## Capture 3 — Installation des services du serveur

**Commande documentée :**

```bash
sudo apt install apache2 mariadb-server php libapache2-mod-php php-mysql -y
```

**Objectif :** Installer Apache pour le serveur web, MariaDB pour la base de données et PHP pour exécuter le code dynamique.

## Capture 4 — Installation du serveur SSH

**Commande documentée :**

```bash
sudo apt install openssh-server -y
```

**Objectif :** Installer le service SSH afin de permettre l’administration distante sécurisée du serveur.

## Capture 5 — Vérification de la connectivité réseau

**Commande documentée :**

```bash
hostname -I
ping -c 4 ADRESSE_IP
```

**Objectif :** Afficher l’adresse IP de la machine puis vérifier qu’elle communique avec l’autre machine du réseau.

## Capture 6 — Vérification du service Apache

**Commande documentée :**

```bash
sudo systemctl status apache2
```

**Objectif :** Vérifier qu’Apache est démarré et que son état est active (running).

## Capture 7 — Création de l’arborescence du site

**Commande documentée :**

```bash
sudo mkdir -p /var/www/projet2/uploads
sudo mkdir -p /var/www/projet2/includes
```

**Objectif :** Créer le dossier principal du site ainsi que les dossiers destinés aux fichiers téléversés et aux fichiers communs.

## Capture 8 — Préparation des fichiers du site

**Commande documentée :**

```bash
sudo chown -R www-data:www-data /var/www/projet2
sudo chmod -R 755 /var/www/projet2
```

**Objectif :** Donner à Apache la propriété des fichiers du site et appliquer des permissions de lecture/exécution adaptées.

## Capture 9 — Affichage du site dans le navigateur

**Commande documentée :**

```bash
http://ADRESSE_DU_SERVEUR/
```

**Objectif :** Vérifier visuellement que la page de gestion des étudiants s’affiche correctement dans le navigateur.

## Capture 10 — Ouverture de la console MariaDB

**Commande documentée :**

```bash
sudo mariadb
```

**Objectif :** Ouvrir le terminal SQL de MariaDB pour créer et administrer la base de données.

## Capture 11 — Création des tables et ajout des formations

**Commande documentée :**

```bash
CREATE TABLE etudiants (...);
CREATE TABLE formations (...);
INSERT INTO formations (...) VALUES (...);
```

**Objectif :** Créer la structure des tables et insérer les premières formations. Les points de suspension représentent les champs définis dans le projet.

## Capture 12 — Vérification des tables de la base

**Commande documentée :**

```bash
SHOW TABLES;
```

**Objectif :** Afficher les tables présentes dans la base projet_web et vérifier que etudiants et formations existent.

## Capture 13 — Vérification du contenu des formations

**Commande documentée :**

```bash
SELECT * FROM formations;
```

**Objectif :** Afficher les enregistrements de la table formations pour contrôler les données insérées.

## Capture 14 — Vérification des données des étudiants

**Commande documentée :**

```bash
SELECT * FROM etudiants;
```

**Objectif :** Afficher les étudiants enregistrés et vérifier les informations stockées dans la base.

## Capture 15 — Code PHP de la page de gestion

**Commande documentée :**

```bash
sudo nano /var/www/projet2/index.php
```

**Objectif :** Ouvrir le fichier principal PHP pour afficher les formations et les étudiants dans la page web.

## Capture 16 — Connexion PHP à MariaDB

**Commande documentée :**

```bash
sudo nano /var/www/projet2/connexion.php
```

**Objectif :** Configurer la connexion entre le site PHP et la base projet_web. Le fichier contient les paramètres de connexion : hôte, base, utilisateur et mot de passe.

## Capture 17 — Configuration du service SSH

**Commande documentée :**

```bash
sudo nano /etc/ssh/sshd_config
sudo systemctl restart ssh
```

**Objectif :** Modifier les paramètres du serveur SSH puis redémarrer le service pour appliquer la configuration.

## Capture 18 — Vérification du service SSH

**Commande documentée :**

```bash
sudo systemctl status ssh
```

**Objectif :** Confirmer que le service SSH fonctionne correctement.

## Capture 19 — Activation du pare-feu UFW

**Commande documentée :**

```bash
sudo ufw allow OpenSSH
sudo ufw allow 'Apache'
sudo ufw enable
```

**Objectif :** Autoriser SSH et Apache avant d’activer le pare-feu, afin de conserver l’accès distant et l’accès au site web.

## Capture 21 — Création et remplissage du dossier de sauvegarde

**Commande documentée :**

```bash
sudo mkdir -p /backup/projet2
```

**Objectif :** Créer un emplacement dédié aux sauvegardes du projet.

## Capture 22 — Sauvegarde de la base de données

**Commande documentée :**

```bash
sudo mariadb-dump --single-transaction --master-data=2 --databases projet_web > /tmp/projet_web.sql
```

**Objectif :** Exporter la base projet_web dans un fichier SQL. L’option --master-data=2 ajoute les informations de position du journal utiles à la configuration de la réplication.

## Capture 23 — Transfert du fichier SQL vers la machine secondaire

**Commande documentée :**

```bash
scp /tmp/projet_web.sql utilisateur@IP_SECONDAIRE:/tmp/
```

**Objectif :** Copier le fichier de sauvegarde vers la deuxième machine à travers SSH.

## Capture 24 — Vérification de la base de test restaurée

**Commande documentée :**

```bash
SHOW TABLES;
```

**Objectif :** Contrôler que les tables ont bien été restaurées dans la base de test.

## Capture 26 — Configuration du serveur secondaire

**Commande documentée :**

```bash
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
```

**Objectif :** Configurer un identifiant serveur distinct et le journal relais sur la machine secondaire. Le paramètre read_only limite les écritures locales.

## Capture 27 — Configuration du serveur principal

**Commande documentée :**

```bash
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
```

**Objectif :** Activer un server-id unique, le journal binaire et l’écoute réseau sur le serveur principal.

## Capture 29 — Démarrage de la réplication

**Commande documentée :**

```bash
START SLAVE;
SHOW SLAVE STATUS\G
```

**Objectif :** Démarrer la réplication puis contrôler son état. Les indicateurs Slave_IO_Running et Slave_SQL_Running doivent être à Yes.

## Capture 30 — Contrôle des données sur la machine secondaire

**Commande documentée :**

```bash
SELECT * FROM formations;
```

**Objectif :** Vérifier que les données présentes sur le serveur principal sont également visibles sur le serveur secondaire.

## Capture 31 — Repérage des disques et partitions

**Commande documentée :**

```bash
lsblk
```

**Objectif :** Lister les disques, partitions et périphériques de stockage afin d’identifier les volumes utilisés.

## Capture 32 — Préparation des partitions RAID

**Commande documentée :**

```bash
sudo fdisk -l
```

**Objectif :** Afficher les disques et leurs partitions avant de vérifier la configuration RAID.

## Capture 33 — Vérification de l’état des ensembles RAID

**Commande documentée :**

```bash
cat /proc/mdstat
```

**Objectif :** Afficher l’état des ensembles RAID. Pour le RAID 1, l’indication [UU] signifie que les deux membres sont actifs.

## Capture 34 — Création du volume physique LVM

**Commande documentée :**

```bash
sudo pvcreate /dev/sdf
```

**Objectif :** Initialiser le disque /dev/sdf afin qu’il puisse être utilisé par LVM.

## Capture 35 — Création du groupe de volumes

**Commande documentée :**

```bash
sudo vgcreate vg_projet2 /dev/sdf
```

**Objectif :** Créer le groupe de volumes vg_projet2 à partir du volume physique.

## Capture 36 — Création du volume logique

**Commande documentée :**

```bash
sudo lvcreate -L 1G -n lv_donnees vg_projet2
```

**Objectif :** Créer un volume logique de 1 Go nommé lv_donnees dans le groupe vg_projet2.

## Capture 37 — Formatage du volume logique

**Commande documentée :**

```bash
sudo mkfs.ext4 /dev/vg_projet2/lv_donnees
```

**Objectif :** Créer un système de fichiers ext4 sur le volume logique pour pouvoir y stocker des fichiers.

## Capture 38 — Montage du volume logique

**Commande documentée :**

```bash
sudo mkdir -p /mnt/lvm_donnees
sudo mount /dev/vg_projet2/lv_donnees /mnt/lvm_donnees
```

**Objectif :** Créer le point de montage puis rendre le volume accessible dans l’arborescence Linux.

## Capture 39 — Test d’écriture sur le volume

**Commande documentée :**

```bash
sudo touch /mnt/lvm_donnees/test_lvm.txt
```

**Objectif :** Créer un fichier de test pour vérifier que le volume logique est monté et accessible.

## Capture 40 — Montage automatique au démarrage

**Commande documentée :**

```bash
sudo nano /etc/fstab
sudo mount -a
```

**Objectif :** Ajouter l’UUID du système de fichiers dans /etc/fstab puis tester la configuration sans redémarrer la machine.

