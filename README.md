# 🔐 Projet Cybersécurité — NomadLex

Ce dépôt documente le projet **NomadLex**, un cabinet d'avocats spécialisé en fusions-acquisitions.  
Le projet est centré sur la gestion des accès distants, la protection des données sensibles, et l’analyse des risques liés au nomadisme numérique (BYOD, VPN, messagerie).

---

## 🧰 Machines virtuelles utilisées (VirtualBox)

- `NomandlexServeur` : serveur principal de fichiers (Samba), serveur OpenVPN, serveur email et agent Wazuh
- `AvocatSeniorr` : ordinateur personnel d’un avocat sénior (BYOD)
- `Avocat_junior` ou `Collaborateur` : poste de collaborateur / avocat junior
- `secretaire` : poste de la secrétaire administrative
- `ITUuser` : poste du prestataire informatique (accès distant au SI) avec Wazuh manager
- `Android` : smartphone simulé (accès nomade)

### 📁 Répertoires disponibles

Chaque utilisateur accède uniquement au répertoire Samba correspondant à son niveau d'autorisation :

| Rôle             | Répertoire partagé | Nom d'utilisateur Samba |
|------------------|--------------------|--------------------------|
| Avocat sénior    | `/confidentiel` `/gestion`    `/limitees`   | `avocat_senior`                |
| Collaborateur    | `/limitees`          | `collaborateur`                |
| Secrétaire       | `/gestion`    `/limitees`        | `secretaire_lili`            |
| Avocat junior    | `/limitees`    | `avocat_junior`                |

---

### 📥 Importation des machines virtuelles dans VirtualBox

1. Ouvrir **VirtualBox**  
2. Cliquer sur **Fichier > Importer une appliance**  
3. Sélectionner le fichier `.ova` correspondant à la VM  
4. Suivre les étapes proposées par VirtualBox  
5. Lancer la machine après l'importation

---

### 🌐 Table des IP des machines virtuelles

| Machine               | Rôle                                 | IP LAN (interne) enp0s3  | IP Wi-Fi (publique locale) enp0s8 | IP VPN (OpenVPN) tun0 |
|-----------------------|--------------------------------------|---------------------|-----------------------------|-------------------|
| `NomandlexServeur`    | Serveur Samba / VPN / Mail / Wazuh   | `192.168.10.1`       | `192.168.20.1`              | `10.8.0.1`        |
| `AvocatSeniorr`       | BYOD avocat sénior                   | `192.168.10.11`      | `192.168.20.11`             | `10.8.0.11`       |
| `Avocat_junior`       | Collaborateur / junior               | `192.168.10.12`      | `192.168.20.12`             | `10.8.0.12`       |
| `Secretaire`          | Secrétaire administrative            | `192.168.10.13`      | `192.168.20.13`             | `10.8.0.13`       |
| `ITUuser`             | Prestataire IT / Wazuh Manager       | `192.168.10.5`       | `192.168.20.5`              | `10.8.0.5`        |
| `Android`             | Smartphone simulé                    | `192.168.10.21`      | `192.168.20.21`             | `10.8.0.21`       |

🛈 *Les IP publiques (VPN) sont attribuées dynamiquement par le serveur OpenVPN (`10.8.0.x`).*

---

### 🔌 Activation manuelle des interfaces réseau

À chaque démarrage de la machine virtuelle, vous devez **obligatoirement appliquer la configuration réseau** avec la commande suivante :

```bash
sudo netplan apply
```

#### 💻 Sur les machines Linux classiques (ex. : Avocat, Serveur, ITUuser)

Ensuite, vous voulez désactivée manuellement une interface:

```bash
# Exemple avec l’interface enp0s3
sudo ip link set enp0s3 down
sudo ip link set enp0s3 up
```
Pour connaître le nom exact de l’interface :

```bash
ip link
```
#### 🤖 Sur la machine Android (VM Android x86)

Appuyez sur `Alt + F1` pour accéder à un terminal root

Entrez les commandes suivantes selon le réseau souhaité,activer seulement une à la fois :

```bash
# Pour activer l'accès Internet (LAN interne)
sh /data/local/userinit.sh

# Pour activer la carte Wi-Fi simulée (NAT ou bridgée)
sh /data/local/start_eth1.sh
```
Appuyez sur `Alt + F7` pour revenir à l’interface graphique Android

## 🌐 Connexion VPN au serveur

Pour accéder aux dossiers sécurisés, chaque poste se connecte via un **fichier de configuration VPN `.ovpn`** personnalisé.

## 📄 Détails d’utilisation des VPN et du serveur de fichiers

### 📁 Fichiers `.ovpn` utilisés

Chaque utilisateur dispose d’un fichier de configuration OPEMVPN `.ovpn` personnalisé. Ces fichiers contiennent :
- le certificat client,
- la clé privée,
- la configuration réseau pour établir le tunnel sécurisé avec `NomandlexServeur`.

| Utilisateur      | Fichier VPN              |
|------------------|--------------------------|
| Avocat sénior   | avocat_senior.ovpn      |
| Avocat junior , ITUuser, Collaborateur    | avocat_junior.ovpn       |
| Secrétaire       | secretaire_lili.ovpn     |

### 🔧 Commande générique :

```bash
sudo openvpn --config <nom_du_fichier>.ovpn
```

---

### 🗂️ Accès au serveur de fichiers via Samba

Une fois connecté via VPN, chaque poste utilisateur accède à un répertoire partagé spécifique, selon le niveau de confidentialité autorisé.

1. **Activez d'abord le VPN** avec la commande suivante :
   ```bash
   sudo openvpn --config <fichier_utilisateur>.ovpn
   ```
#### 🔧 Commande type :
```bash
smbclient //IP_DU_TUNNEl_OU_SERVEUR/<répertoire> -U <utilisateur>
```
### 📧 Utilisation de Thunderbird pour la messagerie interne

Thunderbird est déjà installé et configuré sur chaque poste. Pour envoyer ou recevoir un e-mail via le serveur **NomadLex** :

1. **Activez d'abord le VPN** avec la commande suivante, si vous etes dans le reseau publique  :
   ```bash
   sudo openvpn --config <fichier_utilisateur>.ovpn
   ```
2. Ouvrez Thunderbird (déjà préconfiguré sur chaque machine).

Envoyez un message à un utilisateur interne parmi les adresses suivantes :

- `nomadlex@nomadlex.local`
- `avocat_senior@nomadlex.local`
- `avocat_junior@nomadlex.local`
- `collaborateur@nomadlex.local`
- `secretaire_lili@nomadlex.local`

L'envoi et la réception fonctionnent uniquement si le VPN est actif et que le serveur `NomandlexServeur` est en ligne.

## ✅ Prérequis

Avant d'utiliser cette maquette, vous devez disposer de :

- VirtualBox installé (version ≥ 7.x)
- `openvpn` installé sur chaque poste client
- Accès aux fichiers `.ova` pour chaque machine virtuelle
- Accès aux fichiers `.ovpn` fournis par l’administrateur
- Adresse IP du serveur VPN (`NomandlexServeur`)
- Identifiants Samba valides

## 🔐 Mesures de sécurité implémentées (référentiel ANSSI)

| Règle ANSSI | Mesure appliquée |
|-------------|------------------|
| **Règle 31** | Chiffrement local des fichiers  |
| **Règle 32** | Connexion VPN obligatoire pour accéder aux données |
| **Règle 13** | Authentification forte (mot de passe complexe + OTP simulé) |
| **Règle 24** | Sécurisation de la messagerie (TLS, redirection bloquée, simulation phishing) |

---


## 📦 Maquette – Téléchargement des machines

outes les machines virtuelles utilisées dans le projet sont regroupées dans un dossier OneDrive partagé, accessible ici :

🔗 **Lien de téléchargement :**  
[📥 Télécharger toutes les machines – OneDrive](https://lustd-my.sharepoint.com/:f:/g/personal/eliana_ibrahim_st_ul_edu_lb/Ekkhd6C9RSJJo9N4FuyEh40BCE5ynZ0M8xsynLIEtsRLAg?e=xUUwiV)

L’archive contient les fichiers suivants :

- `NomandlexServeur.ova`
- `AvocatSeniorr.ova`
- `Avocat_junior.ova`
- `secretaire.ova`
- `ITUuser.ova`
- `Android.ova`

---

### ⚙️ Configuration importante

✅ **Tous les logiciels nécessaires sont déjà installés** sur chaque machine virtuelle (OpenVPN, client Samba, Wazuh, etc.).

 **Toujours démarrer les machines suivantes en premier :**
- `NomandlexServeur` : le serveur principal (fichiers, VPN, Wazuh)
- `ITUuser` : le poste du prestataire IT (assure supervision et accès distant)

Ces deux machines doivent **rester allumées pendant toute la durée de la simulation.**