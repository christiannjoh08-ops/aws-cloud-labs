# aws-cloud-labs
Mon parcours vers le métier d'ingénieur Cloud AWS. Labs, Linux, Docker, EC2, Terraform et Kubernetes.
# AWS Cloud Labs

## Début du parcours

Date de démarrage : 8 décembre 2026

Aujourd'hui marque le début officiel de mon parcours vers le métier d'Ingénieur Cloud AWS.

Je pars de zéro dans le cloud et j'ai décidé de documenter tous mes laboratoires, mes réussites, mes erreurs et mes apprentissages afin de construire un portfolio technique réel.

---

# Lab 01 - Première instance EC2 et premier serveur Linux

## Objectif

Découvrir AWS, créer une machine virtuelle dans le cloud et apprendre à administrer un serveur Linux.

## Matériel de travail

- MacBook Pro Intel 2019
- Visual Studio Code
- Git
- Python
- Docker Desktop
- Compte AWS

---

## Ce qui a été réalisé aujourd'hui

### Préparation du poste de travail

Installation et vérification de :

- Visual Studio Code
- Git
- Python
- Docker Desktop

Validation de Docker avec :

```bash
docker run hello-world
```

Résultat :

```text
Hello from Docker!
```

---

### Découverte d'AWS

Connexion à AWS.

Découverte des principaux services :

- EC2
- S3
- IAM
- CloudWatch

Obtention de crédits AWS pour l'apprentissage.

---

### Création de ma première instance EC2

Configuration :

- Amazon EC2
- Amazon Linux 2023
- Type d'instance : t3.micro
- Région : eu-north-1
- Paire de clés RSA (.pem)

L'instance a été lancée avec succès.

---

### Première connexion SSH

Connexion au serveur Linux :

```bash
ssh -i ma-cle.pem ec2-user@IP_PUBLIQUE
```

Première connexion réussie.

---

### Premières commandes Linux

Commandes utilisées :

```bash
whoami
pwd
uname -a
cat /etc/os-release
ls
date
df -h
```

Résultats :

- Utilisateur : ec2-user
- Répertoire personnel : /home/ec2-user
- Système : Amazon Linux 2023

---

### Installation de Nginx

Installation :

```bash
sudo dnf install nginx -y
```

Démarrage :

```bash
sudo systemctl start nginx
```

Activation au démarrage :

```bash
sudo systemctl enable nginx
```

Validation :

```bash
curl localhost
```

Résultat :

```text
Welcome to nginx!
```

---

### Vérifications avancées

Validation de l'écoute du port 80 :

```bash
sudo ss -tlnp | grep :80
```

Validation HTTP :

```bash
curl -I localhost
```

Résultat :

```text
HTTP/1.1 200 OK
Server: nginx
```

---

## Compétences acquises aujourd'hui

- AWS EC2
- Amazon Linux 2023
- SSH
- Linux
- Gestion des services systemd
- Nginx
- Docker
- Git
- Sécurité AWS (Security Groups)

---

## Difficultés rencontrées

- Installation de Homebrew
- Configuration Docker
- Compréhension des groupes de sécurité AWS
- Publication de Nginx sur Internet

---

## Prochaines étapes

- AWS CLI
- Terraform
- Kubernetes (kubectl)
- S3
- IAM
- VPC
- RDS
- CI/CD
- Projet Cloud complet

---

Premier laboratoire AWS terminé. 🚀
# AWS Cloud Labs

## À propos

Je m'appelle Christian.

Je construis ce dépôt dans le cadre de mon apprentissage autodidacte du Cloud Computing avec AWS.

L'objectif est de documenter tous mes laboratoires, mes erreurs, mes découvertes et mes projets afin de développer des compétences concrètes en administration système, cloud, DevOps et automatisation.

Début du parcours : 8 décembre 2026.

---

# Lab 01 - Première instance EC2, accès SSH et installation de Nginx

Date : 8 décembre 2026

## Objectif

Créer une machine virtuelle AWS, s'y connecter en SSH et installer un premier serveur web sous Linux.

## Environnement utilisé

- MacBook Pro Intel 2019
- AWS
- Amazon EC2
- Amazon Linux 2023
- Docker Desktop
- Git
- Python
- VS Code

## Étapes réalisées

### Vérification de l'environnement local

Commandes exécutées :

```bash
git --version
python3 --version
docker --version
```

Résultat :

- Git opérationnel
- Python opérationnel
- Docker opérationnel

### Validation de Docker

Commande exécutée :

```bash
docker run hello-world
```

Résultat :

```text
Hello from Docker!
```

### Création de la machine virtuelle AWS

Configuration :

- Région AWS : eu-north-1
- Type : t3.micro
- Système : Amazon Linux 2023
- Authentification : clé RSA (.pem)

### Connexion SSH

Connexion réussie à l'instance EC2.

### Commandes Linux réellement exécutées

```bash
whoami
pwd
uname -a
cat /etc/os-release
ls
date
df -h
```

Résultats observés :

- Utilisateur : ec2-user
- Répertoire : /home/ec2-user
- Distribution : Amazon Linux 2023

### Vérification de l'adresse IP publique

Commande exécutée :

```bash
curl ifconfig.me
```

Résultat :

```text
13.60.xxx.xxx
```

### Installation de Nginx

Commande exécutée :

```bash
sudo dnf install nginx -y
```

### Démarrage du service

Commandes exécutées :

```bash
sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl status nginx
```

### Vérification du serveur web

Commande exécutée :

```bash
curl localhost
```

Résultat :

```text
Welcome to nginx!
```

### Vérification de l'écoute réseau

Commande exécutée :

```bash
sudo ss -tlnp | grep :80
```

Résultat :

Nginx écoute correctement sur le port 80.

### Vérification HTTP

Commande exécutée :

```bash
curl -I localhost
```

Résultat :

```text
HTTP/1.1 200 OK
Server: nginx
```

## Compétences acquises

- AWS EC2
- Amazon Linux 2023
- SSH
- Administration Linux
- Nginx
- Docker
- Sécurité AWS (Security Groups)
- Navigation dans la console AWS

## Difficultés rencontrées

- Installation de Homebrew
- Configuration Docker Desktop
- Compréhension des groupes de sécurité AWS
- Publication de Nginx sur Internet

## Prochaines étapes

- AWS CLI
- Terraform
- Kubernetes
- IAM
- S3
- VPC
- RDS
- CI/CD

---

Projet réalisé dans le cadre d'un apprentissage autodidacte du Cloud AWS.
