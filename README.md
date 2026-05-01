# LAB 1 : Mise en place du lab (Mobexler + snapshot clean)

## Description
Ce laboratoire documente la mise en place de l'environnement de test pour le cours de **Sécurité des applications mobiles**. L'objectif est de configurer la machine virtuelle **Mobexler**, de vérifier la connectivité réseau et de valider le lien avec le terminal Android via ADB.

---

## 1. Authentification et premier accès
Démarrage de la VM Mobexler. L'utilisateur se connecte à l'interface graphique pour accéder aux outils de pentest mobile.

![Interface de connexion Mobexler](img/login.png)

## 2. Gestion des instantanés (Snapshots)
Pour garantir l'intégrité du laboratoire, un instantané "propre" est créé. Cela permet de revenir à un état initial fonctionnel après chaque manipulation.

* **Nom du snapshot :** `CLEAN_BASELINE_TP1`
* **Date :** 07/04/2026

![Gestion des snapshots VirtualBox](img/snapshot.png)

## 3. Configuration et connectivité réseau
La machine doit être capable de communiquer sur le réseau local et d'accéder aux ressources externes.

### 3.1. Adresse IP
L'interface `enp0s17` est configurée avec l'adresse IP `10.0.2.15`.

![Résultat de la commande ip a](img/ip-a.png)

### 3.2. Routage
La passerelle par défaut est identifiée à l'adresse `10.0.2.2`.

![Résultat de la commande ip route](img/ip-route.png)

### 3.3. Test de connectivité
Un test vers les serveurs DNS de Google (`8.8.8.8`) confirme que la VM possède un accès Internet fonctionnel (0% de perte de paquets).

![Résultat du ping](img/ping.png)

## 4. Liaison Android Debug Bridge (ADB)
L'outil ADB est utilisé pour interagir avec le système Android.

* **Version installée :** 1.0.39
* **Connexion :** Liaison établie avec le device distant sur `10.0.2.2:5555`.
* **Vérification :** Le terminal est bien listé dans les périphériques attachés (`device`).

![Configuration et connexion ADB](img/adb.png)

---

## Outils et commandes récapitulatifs

| Action | Commande |
| :--- | :--- |
| Vérification IP | `ip a` |
| Vérification Route | `ip route` |
| Test Réseau | `ping -c 2 8.8.8.8` |
| Connexion Device | `adb connect 10.0.2.2:5555` |
| Liste des Devices | `adb devices` |
