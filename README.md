# 🔐 Projet Cybersécurité — NomadLex

Ce dépôt documente la maquette VirtualBox du projet **NomadLex**, un cabinet d'avocats spécialisé en fusions-acquisitions.  
Le projet est centré sur la gestion des accès distants, la protection des données sensibles, et l’analyse des risques liés au nomadisme numérique (BYOD, VPN, messagerie).

---

## 🧰 Machines virtuelles utilisées (VirtualBox)

- `NomandlexServeur` : serveur principal de fichiers (Samba), serveur OpenVPN et agent Wazuh
- `AvocatSeniorr` : ordinateur personnel d’un avocat sénior (BYOD)
- `Avocat_junior` ou `Collaborateur` : poste de collaborateur / avocat junior
- `secretaire` : poste de la secrétaire administrative
- `ITUuser` : poste du prestataire informatique (accès distant au SI) avec Wazuh 
- `Android` : smartphone simulé (accès nomade)

### 📁 Répertoires disponibles

Chaque utilisateur accède uniquement au répertoire Samba correspondant à son niveau d'autorisation :

| Rôle             | Répertoire partagé | Nom d'utilisateur Samba |
|------------------|--------------------|--------------------------|
| Avocat sénior    | `/confidentiel`    | `seniorX`                |
| Collaborateur    | `/limite`          | `collabY`                |
| Secrétaire       | `/gestion`         | `secretaireZ`            |

ℹ️ Remplace `X`, `Y`, `Z` par ton identifiant personnel fourni par l’administrateur.

---

### 📥 Importation des machines virtuelles dans VirtualBox

1. Ouvrir **VirtualBox**  
2. Cliquer sur **Fichier > Importer une appliance**  
3. Sélectionner le fichier `.ova` correspondant à la VM  
4. Suivre les étapes proposées par VirtualBox  
5. Lancer la machine après l'importation

## 🌐 Connexion VPN au serveur

Pour accéder aux dossiers sécurisés, chaque poste se connecte via un **fichier de configuration VPN `.ovpn`** personnalisé.

### 🔧 Commande générique :

```bash
sudo openvpn --config <nom_du_fichier>.ovpn
```

## 📄 Détails d’utilisation des VPN et du serveur de fichiers

### 📁 Fichiers `.ovpn` utilisés

Chaque utilisateur dispose d’un fichier de configuration OPEMVPN `.ovpn` personnalisé. Ces fichiers contiennent :
- le certificat client,
- la clé privée,
- la configuration réseau pour établir le tunnel sécurisé avec `NomandlexServeur`.

| Utilisateur      | Fichier VPN              |
|------------------|--------------------------|
| Avocat sénior    | avocat_senior.ovpn / collaborateur.ovpn       |
| Avocat junior    | avocat_junior.ovpn       |
| Secrétaire       | secretaire_lili.ovpn     |

---

### 🗂️ Accès au serveur de fichiers via Samba

Une fois connecté via VPN, chaque poste utilisateur accède à un répertoire partagé spécifique, selon le niveau de confidentialité autorisé.

#### 🔧 Commande type :
```bash
smbclient //IP_DU_SERVEUR/<répertoire> -U <utilisateur>
```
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
| **Règle 31** | Chiffrement local des fichiers (BitLocker / FileVault) |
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