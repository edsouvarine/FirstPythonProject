# Guide de Setup VPS - Environnement de Développement Distant

## Objectif

Mettre en place un VPS qui sert à la fois de :
- **Environnement de développement** (accessible via VS Code Remote SSH)
- **Serveur de production** (hébergement des applications)
- **Espace de travail mobile** (accessible via Termius depuis téléphone)

```
┌─────────────────────────────────────────────────────────────────┐
│                            VPS                                   │
│                                                                  │
│   Développement          Production         Mobile Access        │
│   ─────────────          ──────────         ─────────────       │
│   ~/projets/             Nginx              tmux sessions       │
│   Python/Node            Docker             Claude Code CLI     │
│   Git repos              PostgreSQL                             │
│                          SSL/HTTPS                              │
└─────────────────────────────────────────────────────────────────┘
                    ▲               ▲               ▲
              ┌─────┴─────┐   ┌────┴────┐   ┌─────┴─────┐
              │ VS Code   │   │ Browser │   │ Termius   │
              │ (PC)      │   │ (Users) │   │ (Mobile)  │
              └───────────┘   └─────────┘   └───────────┘
```

---

## Phase 1 : Commander le VPS

### Fournisseurs recommandés

| Fournisseur | Offre recommandée | Prix/mois | Lien |
|-------------|-------------------|-----------|------|
| **Hetzner** | CX22 (2 vCPU, 4 Go RAM) | ~4,50€ | https://www.hetzner.com/cloud |
| **OVH** | VPS Starter | ~7€ | https://www.ovhcloud.com/fr/vps/ |
| **Contabo** | Cloud VPS S | ~6€ | https://contabo.com/en/vps/ |
| **Scaleway** | DEV1-M | ~9€ | https://www.scaleway.com/en/virtual-instances/ |

### Specs minimales recommandées
- **OS** : Ubuntu 24.04 LTS (ou 22.04 LTS)
- **CPU** : 2 vCPU
- **RAM** : 4 Go
- **Stockage** : 40-80 Go SSD
- **Localisation** : Europe (France ou Allemagne pour la latence)

---

## Phase 2 : Préparation sur ton PC local

### 2.1 Générer une clé SSH

```bash
# Windows (PowerShell) / Mac / Linux
ssh-keygen -t ed25519 -C "ton-email@example.com"

# Appuie sur Entrée pour accepter l'emplacement par défaut
# Choisis une passphrase (optionnel mais recommandé)
```

Ta clé publique sera dans : `~/.ssh/id_ed25519.pub`

### 2.2 Copier la clé publique

```bash
# Afficher ta clé publique
cat ~/.ssh/id_ed25519.pub
```

**Garde ce contenu**, tu en auras besoin pour la configuration du VPS.

### 2.3 Installer les outils sur ton PC

- **VS Code** : https://code.visualstudio.com/
- **Extension "Remote - SSH"** : Dans VS Code, Ctrl+Shift+X → chercher "Remote - SSH"
- **Termius** (mobile) : App Store / Google Play

---

## Phase 3 : Première connexion au VPS (en root)

### 3.1 Se connecter

```bash
ssh root@IP_DU_VPS
# Entrer le mot de passe fourni par l'hébergeur
```

### 3.2 Script d'initialisation rapide

Copie-colle ce script complet sur le VPS en tant que root :

```bash
#!/bin/bash
#==============================================================================
# SCRIPT D'INITIALISATION VPS - À exécuter en root
#==============================================================================

set -e

# Configuration - MODIFIER CES VALEURS
USERNAME="dev"                    # Ton nom d'utilisateur
SSH_PUBLIC_KEY="COLLE_TA_CLE_PUBLIQUE_ICI"

echo "=========================================="
echo "  Initialisation du VPS"
echo "=========================================="

# 1. Mise à jour système
echo "[1/7] Mise à jour du système..."
apt update && apt upgrade -y

# 2. Installer les paquets essentiels
echo "[2/7] Installation des paquets essentiels..."
apt install -y \
    git \
    curl \
    wget \
    vim \
    htop \
    tmux \
    ufw \
    build-essential \
    libssl-dev \
    zlib1g-dev \
    libbz2-dev \
    libreadline-dev \
    libsqlite3-dev \
    libffi-dev \
    liblzma-dev \
    unzip

# 3. Créer l'utilisateur
echo "[3/7] Création de l'utilisateur $USERNAME..."
if id "$USERNAME" &>/dev/null; then
    echo "L'utilisateur $USERNAME existe déjà"
else
    adduser --gecos "" --disabled-password $USERNAME
    echo "$USERNAME ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/$USERNAME
    chmod 440 /etc/sudoers.d/$USERNAME
fi

# 4. Configurer SSH pour l'utilisateur
echo "[4/7] Configuration SSH pour $USERNAME..."
mkdir -p /home/$USERNAME/.ssh
echo "$SSH_PUBLIC_KEY" > /home/$USERNAME/.ssh/authorized_keys
chown -R $USERNAME:$USERNAME /home/$USERNAME/.ssh
chmod 700 /home/$USERNAME/.ssh
chmod 600 /home/$USERNAME/.ssh/authorized_keys

# 5. Sécuriser SSH
echo "[5/7] Sécurisation de SSH..."
sed -i 's/#PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config
sed -i 's/PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config
sed -i 's/#PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config
sed -i 's/PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config
sed -i 's/#PubkeyAuthentication yes/PubkeyAuthentication yes/' /etc/ssh/sshd_config

# 6. Configurer le firewall
echo "[6/7] Configuration du firewall..."
ufw default deny incoming
ufw default allow outgoing
ufw allow OpenSSH
ufw allow 80/tcp
ufw allow 443/tcp
ufw --force enable

# 7. Redémarrer SSH
echo "[7/7] Redémarrage du service SSH..."
systemctl restart sshd

echo ""
echo "=========================================="
echo "  INITIALISATION TERMINÉE"
echo "=========================================="
echo ""
echo "IMPORTANT: Teste la connexion AVANT de fermer cette session!"
echo ""
echo "Dans un NOUVEAU terminal, exécute:"
echo "  ssh $USERNAME@IP_DU_VPS"
echo ""
echo "Si ça fonctionne, tu peux fermer cette session root."
echo "=========================================="
```

### 3.3 Exécuter le script

1. Crée le fichier sur le VPS :
```bash
nano /root/init-vps.sh
```

2. Colle le script (en modifiant `SSH_PUBLIC_KEY` avec ta vraie clé)

3. Exécute :
```bash
chmod +x /root/init-vps.sh
./root/init-vps.sh
```

4. **TESTE LA CONNEXION** dans un nouveau terminal avant de fermer :
```bash
ssh dev@IP_DU_VPS
```

---

## Phase 4 : Configuration de l'environnement de dev

### 4.1 Se connecter en tant que ton utilisateur

```bash
ssh dev@IP_DU_VPS
```

### 4.2 Script d'installation de l'environnement de développement

```bash
#!/bin/bash
#==============================================================================
# SCRIPT D'INSTALLATION ENVIRONNEMENT DE DEV
#==============================================================================

set -e

echo "=========================================="
echo "  Installation environnement de dev"
echo "=========================================="

# 1. Installer pyenv (gestionnaire de versions Python)
echo "[1/5] Installation de pyenv..."
curl https://pyenv.run | bash

# Ajouter à .bashrc
cat >> ~/.bashrc << 'EOF'

# Pyenv
export PYENV_ROOT="$HOME/.pyenv"
command -v pyenv >/dev/null || export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init -)"
EOF

# Charger pyenv
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init -)"

# 2. Installer Python
echo "[2/5] Installation de Python 3.12..."
pyenv install 3.12.0
pyenv global 3.12.0

# 3. Installer Node.js (optionnel mais utile)
echo "[3/5] Installation de Node.js..."
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

# 4. Installer Claude Code CLI
echo "[4/5] Installation de Claude Code..."
npm install -g @anthropic-ai/claude-code

# 5. Configurer tmux
echo "[5/5] Configuration de tmux..."
cat > ~/.tmux.conf << 'EOF'
# Activer la souris
set -g mouse on

# Historique long
set -g history-limit 50000

# Barre de status
set -g status-bg colour234
set -g status-fg white
set -g status-left '#[fg=green]#S '
set -g status-right '#[fg=yellow]%H:%M'

# Commencer les numéros de fenêtre à 1
set -g base-index 1
setw -g pane-base-index 1

# Raccourcis plus intuitifs pour split
bind | split-window -h -c "#{pane_current_path}"
bind - split-window -v -c "#{pane_current_path}"
EOF

# Créer le dossier projets
mkdir -p ~/projets

echo ""
echo "=========================================="
echo "  INSTALLATION TERMINÉE"
echo "=========================================="
echo ""
echo "Ferme et rouvre ta session SSH pour appliquer les changements."
echo ""
echo "Commandes utiles:"
echo "  python --version    # Vérifier Python"
echo "  node --version      # Vérifier Node"
echo "  claude              # Lancer Claude Code"
echo "  tmux                # Démarrer une session persistante"
echo "=========================================="
```

### 4.3 Exécuter le script

```bash
nano ~/setup-dev.sh
# Coller le script
chmod +x ~/setup-dev.sh
./setup-dev.sh
```

Puis reconnecte-toi :
```bash
exit
ssh dev@IP_DU_VPS
```

---

## Phase 5 : Configurer VS Code Remote SSH

### 5.1 Sur ton PC, éditer la config SSH

Fichier : `~/.ssh/config` (créer s'il n'existe pas)

```
Host mon-vps
    HostName IP_DU_VPS
    User dev
    IdentityFile ~/.ssh/id_ed25519
    ServerAliveInterval 60
    ServerAliveCountMax 3
```

### 5.2 Se connecter depuis VS Code

1. **Ctrl+Shift+P** → "Remote-SSH: Connect to Host"
2. Sélectionner **mon-vps**
3. VS Code s'ouvre sur le serveur distant
4. Ouvrir le dossier `/home/dev/projets`

---

## Phase 6 : Configurer Termius (Mobile)

### 6.1 Installer Termius

- **iOS** : https://apps.apple.com/app/termius/id549039908
- **Android** : https://play.google.com/store/apps/details?id=com.server.auditor.ssh.client

### 6.2 Configurer la connexion

1. Ouvrir Termius
2. **Hosts** → **+** (nouveau)
3. Remplir :
   - **Alias** : Mon VPS
   - **Hostname** : IP_DU_VPS
   - **Username** : dev
4. **Keys** → Importer ta clé privée (`~/.ssh/id_ed25519`)
5. Sauvegarder et connecter

### 6.3 Workflow mobile avec tmux

```bash
# Créer une session nommée (première fois)
tmux new -s claude

# Lancer Claude Code
claude

# Te détacher (la session continue)
# Appuie sur: Ctrl+B puis D

# Fermer Termius, faire autre chose...

# Revenir plus tard
tmux attach -s claude
# Tu retrouves Claude exactement où il en était !
```

### Commandes tmux essentielles

| Action | Raccourci |
|--------|-----------|
| Créer session | `tmux new -s nom` |
| Se détacher | `Ctrl+B` puis `D` |
| Lister sessions | `tmux ls` |
| Rejoindre session | `tmux attach -s nom` |
| Tuer session | `tmux kill-session -s nom` |
| Split horizontal | `Ctrl+B` puis `|` |
| Split vertical | `Ctrl+B` puis `-` |
| Changer de pane | `Ctrl+B` puis flèches |

---

## Phase 7 : Premier projet

### 7.1 Cloner un projet existant

```bash
cd ~/projets
git clone https://github.com/ton-user/ton-repo.git
cd ton-repo
```

### 7.2 Workflow quotidien

```
MATIN (PC)
──────────
1. VS Code → Remote SSH → mon-vps
2. Ouvrir ~/projets/mon-projet
3. Discuter avec Claude Code, définir les tâches
4. Lancer Claude en autonomie si besoin

JOURNÉE (Mobile - optionnel)
────────────────────────────
1. Termius → mon-vps
2. tmux attach -s claude
3. Vérifier l'avancement
4. Répondre aux questions de Claude
5. Ctrl+B, D pour se détacher

SOIR (PC)
─────────
1. Review du code produit
2. Tests, commits, push
3. Planifier les tâches du lendemain
```

---

## Checklist finale

### Setup initial
- [ ] VPS commandé (Ubuntu 24.04)
- [ ] Clé SSH générée sur PC
- [ ] Script init-vps.sh exécuté (en root)
- [ ] Connexion testée avec nouvel utilisateur
- [ ] Script setup-dev.sh exécuté
- [ ] Python/Node/Claude Code installés

### PC
- [ ] VS Code installé
- [ ] Extension Remote-SSH installée
- [ ] Config SSH (~/.ssh/config) créée
- [ ] Connexion VS Code → VPS testée

### Mobile
- [ ] Termius installé
- [ ] Clé SSH importée
- [ ] Connexion testée
- [ ] tmux maîtrisé (attach/detach)

---

## Dépannage

### "Permission denied" à la connexion
```bash
# Vérifier les permissions sur le VPS
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

### "Connection refused"
```bash
# Vérifier que SSH tourne
sudo systemctl status sshd

# Vérifier le firewall
sudo ufw status
```

### Session tmux perdue
```bash
# Lister toutes les sessions
tmux ls

# S'il n'y en a pas, en créer une nouvelle
tmux new -s claude
```

### Claude Code ne se lance pas
```bash
# Vérifier l'installation
which claude

# Réinstaller si besoin
npm install -g @anthropic-ai/claude-code
```

---

## Ressources

- **Hetzner Cloud** : https://www.hetzner.com/cloud
- **VS Code Remote SSH** : https://code.visualstudio.com/docs/remote/ssh
- **Termius** : https://termius.com/
- **tmux Cheat Sheet** : https://tmuxcheatsheet.com/
- **Claude Code** : https://github.com/anthropics/claude-code

---

*Guide créé le $(date +%Y-%m-%d)*
