# Réseau Social Académique

Une plateforme communautaire privée dédiée aux échanges entre étudiants, intégrant un fil d'actualité, une messagerie en temps réel, la gestion d'un réseau de contacts et un espace d'administration.

---

## Description & Fonctionnement

Le projet s'organise autour de deux portails :

### 1. Espace Étudiant
* **Publications :** Rédaction de messages, mentions *J'aime* et commentaires sous chaque post.
* **Contacts :** Recherche dans l'annuaire étudiant et gestion des demandes d'amis permettant d'ouvrir l'accès au chat.
* **Messagerie :** Envoi instantané de messages texte et d'images entre contacts acceptés.

### 2. Espace Administration
* **Modération :** Consultation des statistiques, retrait des publications inappropriées et suspension de comptes.
* **Super-administration :** Gestion globale incluant la création des accès modérateurs et administrateurs.

---

## Équipe & Contributions

* **ZANNOU Charbel** *(Team Lead)* : Architecture frontend et module de gestion des contacts.
* **GANDAHO Immaculée** : Portail d'administration et profil utilisateur.
* **MESSANVI Sarah** : Page d'accueil et affichage des publications.
* **DOHETO Christelle** : Messagerie instantanée et authentification.

---

## Installation & Démarrage

### 1. Configuration SMTP (Envoi des codes par email)
1. Activez la validation en deux étapes sur votre compte Google et créez un **Mot de passe d'application** (16 caractères).
2. Créez un fichier `.env` dans le dossier `backend` :

```env
SMTP_USER=votre.email@gmail.com
SMTP_PASS=votre_mot_de_passe_application
```

### 2. Lancement du Backend (Docker)

```bash
cd backend
docker compose up -d --build
```

### 3. Initialisation de la Base de Données
Connectez-vous à **PhpMyAdmin**, sélectionnez la base `social_network`, ouvrez l'onglet **SQL** et exécutez le script ci-dessous :

<details>
<summary>Afficher le script SQL de création des tables</summary>

```sql
-- 1. TABLE DES UTILISATEURS
CREATE TABLE IF NOT EXISTS `users` (
  `id` INT AUTO_INCREMENT PRIMARY KEY,
  `firstname` VARCHAR(50) NOT NULL,
  `lastname` VARCHAR(50) NOT NULL,
  `email` VARCHAR(100) NOT NULL UNIQUE,
  `password` VARCHAR(255) NOT NULL,
  `avatar` VARCHAR(255) DEFAULT 'none.png',
  `role` ENUM('user', 'moderator', 'admin') DEFAULT 'user',
  `is_active` TINYINT(1) DEFAULT 1,
  `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 2. TABLE DES PUBLICATIONS
CREATE TABLE IF NOT EXISTS `posts` (
  `id` INT AUTO_INCREMENT PRIMARY KEY,
  `contenu` TEXT NOT NULL,
  `user_id` INT NOT NULL,
  `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (`user_id`) REFERENCES `users`(`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 3. TABLE DES MENTIONS J'AIME
CREATE TABLE IF NOT EXISTS `likes` (
  `id` INT AUTO_INCREMENT PRIMARY KEY,
  `user_id` INT NOT NULL,
  `article_id` INT NOT NULL,
  `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (`user_id`) REFERENCES `users`(`id`) ON DELETE CASCADE,
  FOREIGN KEY (`article_id`) REFERENCES `posts`(`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 4. TABLE DES COMMENTAIRES
CREATE TABLE IF NOT EXISTS `comments` (
  `id` INT AUTO_INCREMENT PRIMARY KEY,
  `texte` TEXT NOT NULL,
  `user_id` INT NOT NULL,
  `post_id` INT NOT NULL,
  `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (`user_id`) REFERENCES `users`(`id`) ON DELETE CASCADE,
  FOREIGN KEY (`post_id`) REFERENCES `posts`(`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 5. TABLE DES DEMANDES D'INVITATION
CREATE TABLE IF NOT EXISTS `friend_requests` (
  `id` INT AUTO_INCREMENT PRIMARY KEY,
  `sender_id` INT NOT NULL,
  `receiver_id` INT NOT NULL,
  `status` ENUM('pending', 'accepted', 'declined') DEFAULT 'pending',
  `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (`sender_id`) REFERENCES `users`(`id`) ON DELETE CASCADE,
  FOREIGN KEY (`receiver_id`) REFERENCES `users`(`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 6. TABLE DES AMIS OFFICIELS
CREATE TABLE IF NOT EXISTS `friends` (
  `id` INT AUTO_INCREMENT PRIMARY KEY,
  `user_id` INT NOT NULL,
  `friend_id` INT NOT NULL,
  `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (`user_id`) REFERENCES `users`(`id`) ON DELETE CASCADE,
  FOREIGN KEY (`friend_id`) REFERENCES `users`(`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 7. TABLE DES MESSAGES
CREATE TABLE IF NOT EXISTS `messages` (
  `id` INT AUTO_INCREMENT PRIMARY KEY,
  `sender_id` INT NOT NULL,
  `receiver_id` INT NOT NULL,
  `message` TEXT NULL,
  `image_url` VARCHAR(255) NULL,
  `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (`sender_id`) REFERENCES `users`(`id`) ON DELETE CASCADE,
  FOREIGN KEY (`receiver_id`) REFERENCES `users`(`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 8. TABLE DES CODES DE VÉRIFICATION
CREATE TABLE IF NOT EXISTS `verification_codes` (
  `id` INT AUTO_INCREMENT PRIMARY KEY,
  `user_id` INT NOT NULL,
  `code` VARCHAR(6) NOT NULL,
  `status` ENUM('not_used', 'used') DEFAULT 'not_used',
  `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (`user_id`) REFERENCES `users`(`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

</details>

### 4. Lancement du Frontend (React)

```bash
cd frontend
npm install
npm run dev
```

---

## Accès Locaux

* **Espace Étudiant :** `http://localhost:5173`
* **Portail Administration :** `http://localhost:5173/admin-login/`
* **API Backend (PHP) :** `http://localhost`
* **PhpMyAdmin :** `http://localhost:8080` *(Hôte : `db` | Utilisateur : `beldev` | Mot de passe : `dev`)*
