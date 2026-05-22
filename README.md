# Mini-Projet Ansible : Déploiement d'une Application

Projet réalisé dans le cadre d'un bootcamp **Eazytraining**. Il consiste à déployer une application web en deux étapes :
- **Partie 1** : déploiement classique avec un playbook Ansible simple (Nginx sur la machine)
- **Partie 2** : déploiement conteneurisé avec Docker et Nginx en tant que reverse proxy, en utilisant les **rôles Ansible**

---

## Prérequis

| Outil | Version testée |
|-------|---------------|
| Ubuntu | 25.04 |
| Ansible | core 2.18.1+ |
| Python | 3.13+ |
| Docker | 29.2.1+ |
| OpenSSH | 9.9+ |

---

## Configuration initiale (à faire une seule fois)

### 1. Cloner le dépôt

```bash
git clone https://github.com/Marvin-Git-Project/ansible-projet.git
cd ansible-projet
```

### 2. Trouver l'IP de votre machine cible

```bash
ip a | grep inet
```

### 3. Générer une clé SSH et la copier vers la machine cible

```bash
ssh-keygen -t rsa -b 4096
ssh-copy-id <votre_user>@<votre_ip>
# Exemple utilisé : ssh-copy-id testlinux@192.168.211.128
```

### 4. Autoriser sudo sans mot de passe

```bash
sudo visudo
```

Ajouter à la fin du fichier :
```
# Exemple utilisé: testlinux ALL=(ALL) NOPASSWD: ALL
<votre_user> ALL=(ALL) NOPASSWD: ALL
```

### 5. Fichiers à adapter

Dans **chaque partie** (`app-init/` et `app-template/`), adapter les fichiers suivants :

**`host_vars/client1.yml`** et **`host_vars/client2.yml`** :
```yaml
# Exemple utilisé : ansible_host: 192.168.211.128
ansible_host: <VOTRE_IP>
```

**`group_vars/all.yml`** :
```yaml
# Exemple utlisé : ansible_user: testlinux
ansible_user: <VOTRE_USER>
ansible_ssh_private_key_file: /home/<VOTRE_USER>/.ssh/id_rsa
```

> **Important** : Les fichiers `host_vars/` ont une **priorité plus haute** que le fichier `hosts` dans Ansible. C'est ici qu'on définit les IPs, pas dans `hosts`.

---

## Structure du projet

```
ansible-projet/
├── README.md
├── screenshots/                     ← Captures d'écran du projet
├── app-init/                        ← Partie 1 : playbook simple
│   ├── ansible.cfg                  ← Configuration Ansible
│   ├── hosts                        ← Inventaire (groupes prod/staging)
│   ├── host_vars/
│   │   ├── client1.yml              ← IP de client1 - A MODIFIER
│   │   └── client2.yml              ← IP de client2 - A MODIFIER
│   ├── group_vars/
│   │   └── all.yml                  ← User SSH, clé privée - A MODIFIER
│   ├── vars/
│   │   └── logos.yaml               ← Logos Ubuntu/CentOS en base64
│   ├── templates/
│   │   └── index.html-easter_egg.j2 ← Template Jinja2 de la page web
│   ├── files/
│   │   └── playbook_stacker.zip     ← Jeu easter egg
│   └── nginx_playbook.yaml          ← Playbook principal
│
└── app-template/                    ← Partie 2 : rôles + Docker
    ├── ansible.cfg
    ├── hosts
    ├── host_vars/
    │   ├── client1.yml              ← A MODIFIER
    │   └── client2.yml              ← A MODIFIER
    ├── group_vars/
    │   └── all.yml                  ← A MODIFIER
    ├── nginx_webapp_playbook.yaml   ← Playbook principal
    ├── nginx/                       ← Rôle Nginx (reverse proxy Docker)
    │   ├── tasks/
    │   │   ├── main.yml             ← Crée réseau Docker, lance proxy
    │   │   └── nginx.conf           ← Config reverse proxy
    │   └── handlers/main.yml
    └── webapp/                      ← Rôle Webapp (conteneur Docker)
        ├── tasks/main.yml           ← Déploie l'app dans Docker
        ├── templates/index.html.j2  ← Template Jinja2 de la page
        ├── files/
        │   └── playbook_stacker.zip
        └── meta/main.yml            ← Dépendance : role nginx
```

---

## Partie 1 : Déploiement avec un playbook simple

### Architecture

```
Navigateur → Machine Ubuntu (Nginx) → Page "Dive Into Ansible"
```

### Lancement

```bash
cd app-init/
ansible prod -m ping  # Vérifier la connexion
```

![Ansible ping - Connexion réussie](screenshots/ansible_ping.png)

```bash
ansible-playbook nginx_playbook.yaml
```

![Exécution du playbook Partie 1](screenshots/partie1_playbook_1.png)
![PLAY RECAP - ok=8 changed=4 failed=0](screenshots/partie1_playbook_2.png)

### Ce que fait le playbook

1. Détecte l'OS (`when: ansible_os_family`) → **condition Ansible**
2. Installe Nginx
3. Déploie la page web via `index.html-easter_egg.j2` → **templating Jinja2**
4. Décompresse le jeu `playbook_stacker`
5. Vérifie que le site répond HTTP 200 → **handler Ansible**

### Configuration host_vars et group_vars

![Fichier hosts configuré](screenshots/partie1_hosts.png)
![Configuration host_vars et group_vars](screenshots/partie1_vars.png)

### Vérification

Ouvrir dans un navigateur : `http://<VOTRE_IP>`

![Partie 1 - Page Dive Into Ansible](screenshots/partie1_resultat.png)

---

## Partie 2 : Déploiement conteneurisé avec Docker et rôles Ansible

### Architecture

```
Navigateur → conteneur nginx:80 (reverse proxy)
                      |
             conteneur webapp1:8082
                      |
          Page "Mastering Ansible" (Jinja2)
```

Les deux conteneurs communiquent via un réseau Docker dédié `custom_net`.

### Lancement

```bash
cd app-template/
ansible prod -m ping   # Vérifier la connexion

# Nettoyage préalable si des conteneurs/réseau existent déjà
docker rm -f nginx webapp1
docker network rm custom_net

ansible-playbook nginx_webapp_playbook.yaml
```

### Ce que font les rôles

**Rôle `nginx`** :
1. Crée le réseau Docker `custom_net`
2. Pull l'image `nginx:latest`
3. Copie la config reverse proxy (`nginx.conf`)
4. Lance le conteneur nginx sur le port 80

**Rôle `webapp`** :
1. Pull l'image `nginx:latest`
2. Génère la page HTML via template Jinja2
3. Lance le conteneur `webapp1` sur le port 8082
4. Redémarre nginx pour qu'il résolve `webapp1` sur le réseau Docker
5. Vérifie que l'app répond HTTP 200

### Vérification

Ouvrir dans un navigateur : `http://<VOTRE_IP>`

![Partie 2 - Page Mastering Ansible](screenshots/partie2_resultat.png)

Vérifier les conteneurs Docker :
```bash
docker ps
```

![Docker PS - Conteneurs en cours d'exécution](screenshots/docker_ps.png)

---

## Notions Ansible couvertes

| Notion | Où | Description |
|--------|----|-------------|
| **Inventaire YAML** | `hosts` | Groupes `prod` et `staging` |
| **host_vars** | `host_vars/*.yml` | Variables par hôte (IP) — priorité haute |
| **group_vars** | `group_vars/all.yml` | Variables partagées (user, SSH) |
| **Templating Jinja2** | `templates/*.j2` | `{{ variable }}` remplacé dynamiquement |
| **Conditions** | `nginx_playbook.yaml` | `when: ansible_distribution == 'Ubuntu'` |
| **Handlers** | `handlers/main.yml` | Déclenché par `notify:` |
| **Rôles** | `nginx/`, `webapp/` | Code structuré et réutilisable |
| **Dépendances de rôle** | `meta/main.yml` | `webapp` dépend de `nginx` |
| **Modules Docker** | `webapp/tasks/main.yml` | `community.docker.docker_container` |

---

## Commandes utiles

```bash
# Installation des prérequis
sudo apt update && sudo apt install ansible -y
sudo apt install openssh-server -y
sudo apt install sshpass -y
sudo systemctl enable ssh && sudo systemctl start ssh

# Installation Docker (si pas déjà installé)
sudo apt install docker.io -y
sudo systemctl enable docker && sudo systemctl start docker

# Installation du module Docker pour Ansible
ansible-galaxy collection install community.docker

# Tester la connexion Ansible
ansible prod -m ping

# Lancer un playbook
ansible-playbook <playbook.yaml>

# Voir les conteneurs Docker actifs
docker ps

# Voir les logs d'un conteneur
docker logs nginx
docker logs webapp1

# Supprimer les conteneurs et le réseau
docker rm -f nginx webapp1
docker network rm custom_net

# Tester le proxy depuis l'intérieur du conteneur
docker exec nginx curl http://webapp1:80

# Vérifier les ports utilisés
sudo ss -tlnp | grep :80

# Vider le cache du navigateur Firefox pour rafraichir l'affichage
CTRL + SHIFT + R
```

---

## Auteur

Projet réalisé par **Marvin-Git-Project** dans le cadre d'un bootcamp proposé par **Eazytraining**.
