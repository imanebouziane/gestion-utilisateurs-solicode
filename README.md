# Projet PHP POO — Gestion des apprenants · Solicode Tanger

> **Durée estimée :** 3 jours · **Technologies :** PHP 8, MySQL, PDO, Bootstrap 5

---

## Contexte

Solicode Tanger souhaite une application web interne pour gérer ses apprenants.  
En tant que développeur, vous devez concevoir cette application en utilisant la **Programmation Orientée Objet (POO)** en PHP, sans framework.

L'application permettra de :
- Lister tous les apprenants
- Consulter la fiche détaillée d'un apprenant
- Ajouter un nouvel apprenant
- Modifier les informations d'un apprenant
- Supprimer un apprenant

---

## Base de données

Créez une base de données nommée `solicode_db` contenant la table suivante :

```sql
CREATE DATABASE solicode_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

USE solicode_db;

CREATE TABLE users (
    id               INT AUTO_INCREMENT PRIMARY KEY,
    nom              VARCHAR(50)  NOT NULL,
    prenom           VARCHAR(50)  NOT NULL,
    email            VARCHAR(100) NOT NULL UNIQUE,
    role             ENUM('apprenant', 'formateur', 'admin') DEFAULT 'apprenant',
    date_naissance   DATE NOT NULL,
    date_inscription DATE NOT NULL,
    actif            TINYINT(1) DEFAULT 1
);
```

Insérez quelques enregistrements de test :

```sql
INSERT INTO users (nom, prenom, email, role, date_naissance, date_inscription, actif) VALUES
('Benmoussa', 'Ali',    'ali.benmoussa@solicode.ma',  'admin', '1980-03-15', '2018-09-01', 1),
('Alaoui',    'Sara',   'sara.alaoui@solicode.ma',    'apprenant', '1999-07-22', '2024-09-01', 1),
('Idrissi',   'Yassir', 'yassir.idrissi@solicode.ma', 'formateur', '1990-11-05', '2022-01-10', 1),
('Chraibi',   'Nadia',  'nadia.chraibi@solicode.ma',  'apprenant', '2001-01-30', '2024-09-01', 0);
```

---

## Architecture du projet

Respectez **obligatoirement** la structure suivante :

```
solicode-users/
│
├── classes/
│   ├── Database.php          ← connexion PDO (singleton)
│   ├── User.php              ← entité avec validations et méthodes métier
│   └── UserRepository.php    ← toutes les requêtes SQL
│
├── pages/
│   ├── liste.php             ← tableau de tous les apprenants
│   ├── profil.php            ← fiche détaillée (?id=)
│   ├── ajouter.php           ← formulaire d'ajout
│   ├── modifier.php          ← formulaire de modification (?id=)
│   └── supprimer.php         ← suppression avec confirmation (?id=)
│
├── includes/
│   ├── header.php            ← head HTML + navbar
│   └── footer.php            ← fermeture HTML
│
├── assets/
│   └── css/
│       └── style.css
│
├── index.php                 ← redirige vers pages/liste.php
└── config.php                ← constantes de connexion à la BDD
```

---

## Travail demandé

### Partie 1 — `Database.php`

Créez une classe `Database` qui gère la connexion PDO.

**Exigences :**

- Utiliser le **patron Singleton** : une seule instance de connexion pour toute l'application
- La connexion doit utiliser les constantes définies dans `config.php`
- Activer le mode d'erreur `PDO::ERRMODE_EXCEPTION`
- Définir le `FETCH_MODE` par défaut sur `PDO::FETCH_ASSOC`

**`config.php` à créer :**

```php
<?php
define('DB_HOST', 'localhost');
define('DB_NAME', 'solicode_db');
define('DB_USER', 'root');
define('DB_PASS', '');
define('DB_CHARSET', 'utf8mb4');
```

---

### Partie 2 — `User.php`

Créez la classe `User` qui représente un apprenant.

#### 2.1 Propriétés

Toutes les propriétés doivent être **privées** :

| Propriété | Type PHP |
|---|---|
| `$id` | `int` |
| `$nom` | `string` |
| `$prenom` | `string` |
| `$email` | `string` |
| `$role` | `string` |
| `$dateNaissance` | `string` (format `YYYY-MM-DD`) |
| `$dateInscription` | `string` (format `YYYY-MM-DD`) |
| `$actif` | `int` (`0` ou `1`) |

#### 2.2 Getters

Créez un getter pour chaque propriété (`getId()`, `getNom()`, `getEmail()`...).

#### 2.3 Setters avec validation

Chaque setter doit lever une `InvalidArgumentException` si la valeur est invalide.

| Setter | Règle de validation |
|---|---|
| `setNom(string $v)` | Minimum 2 caractères, lettres et espaces uniquement |
| `setPrenom(string $v)` | Minimum 2 caractères, lettres et espaces uniquement |
| `setEmail(string $v)` | Format email valide (`filter_var` avec `FILTER_VALIDATE_EMAIL`) |
| `setRole(string $v)` | Doit être `apprenant`, `formateur` ou `admin` |
| `setDateNaissance(string $v)` | Format `YYYY-MM-DD`, âge entre **16 et 60 ans** |
| `setActif(int $v)` | Doit être `0` ou `1` |

#### 2.4 Méthodes métier

Ces méthodes **calculent ou formatent** des informations à partir des propriétés existantes.  
Elles ne font **aucune requête SQL**.

| Méthode | Retour | Description |
|---|---|---|
| `getAge()` | `int` | Calcule l'âge à partir de `$dateNaissance` et la date du jour |
| `getNomComplet()` | `string` | Retourne `Prenom NOM` (prénom en normal, nom en majuscules) |
| `getInitiales()` | `string` | Retourne les initiales, ex : `A.B` pour Ali Benmoussa |
| `getAnciennete()` | `int` | Nombre de jours écoulés depuis `$dateInscription` |
| `isActif()` | `bool` | Retourne `true` si `$actif === 1` |
| `getStatutLabel()` | `string` | Retourne `"Actif"` ou `"Inactif"` |
| `getStatutBadge()` | `string` | Retourne `"success"` ou `"secondary"` (classe CSS Bootstrap) |
| `getRoleLabel()` | `string` | Retourne le rôle formaté : `"Apprenant"`, `"Formateur"`, `"Admin"` |

> **PROTOTYPE :** Testez cette classe dans un fichier `test.php` temporaire **avant** de toucher à la base de données.

```php
<?php
// test.php — à supprimer avant de rendre le projet
require_once 'classes/User.php';

$user = new User();
$user->setNom('Benmoussa');
$user->setPrenom('Ali');
$user->setEmail('ali@solicode.ma');
$user->setRole('apprenant');
$user->setDateNaissance('2000-03-15');
$user->setDateInscription('2024-09-01');
$user->setActif(1);

echo $user->getNomComplet();  // → Ali BENMOUSSA
echo $user->getAge();         // → 24
echo $user->getInitiales();   // → A.B
echo $user->getAnciennete();  // → nombre de jours depuis le 01/09/2024
echo $user->getStatutLabel(); // → Actif
```

---

### Partie 3 — `UserRepository.php`

Créez la classe `UserRepository` qui contient **toutes les interactions avec la base de données**.

**Règle absolue :** aucune requête SQL ne doit apparaître en dehors de cette classe.

#### Méthodes à implémenter

| Méthode | Description |
|---|---|
| `__construct(PDO $pdo)` | Reçoit la connexion en paramètre |
| `findAll(): array` | Retourne un tableau d'objets `User` (tous les enregistrements) |
| `findById(int $id): ?User` | Retourne un objet `User` ou `null` si non trouvé |
| `findByEmail(string $email): ?User` | Retourne un objet `User` ou `null` |
| `save(User $user): void` | INSERT si `id = 0`, UPDATE sinon |
| `delete(int $id): void` | Supprime l'enregistrement |

#### La méthode privée `hydrater(array $row): User`

Créez une méthode privée `hydrater()` qui transforme un tableau associatif (ligne MySQL) en objet `User`. Appelez-la dans `findAll()` et `findById()` pour éviter la duplication de code.

```php
private function hydrater(array $row): User {
    $user = new User();
    $user->setId($row['id']);
    $user->setNom($row['nom']);
    // ... etc
    return $user;
}
```

> **Important :** Utilisez **obligatoirement des requêtes préparées** (`prepare` + `execute`) pour toutes les requêtes avec des paramètres. Ne jamais concaténer des variables dans une requête SQL.

---

### Partie 4 — Les pages

#### `pages/liste.php`

Affiche un tableau Bootstrap avec tous les apprenants.

Colonnes à afficher :

- Initiales (dans un cercle coloré)
- Nom complet (`getNomComplet()`)
- Email
- Rôle (`getRoleLabel()`)
- Statut (`getStatutLabel()` avec badge coloré via `getStatutBadge()`)
- Actions : boutons **Voir**, **Modifier**, **Supprimer**

#### `pages/profil.php`

Reçoit un `?id=` en GET. Affiche la fiche complète d'un apprenant.

Informations à afficher :

- Nom complet et initiales
- Email et rôle
- Date de naissance et **âge calculé** (`getAge()`)
- Date d'inscription et **ancienneté en jours** (`getAnciennete()`)
- Statut actif/inactif avec badge

> Si aucun `id` n'est fourni ou si l'apprenant n'existe pas, redirigez vers `liste.php`.

#### `pages/ajouter.php`

Affiche un formulaire vide (GET) et traite la soumission (POST).

- Champs : nom, prénom, email, rôle (select), date de naissance, actif (checkbox)
- La date d'inscription est définie automatiquement à la date du jour
- En cas d'erreur, le formulaire doit **se re-remplir** avec les valeurs saisies
- Afficher les messages d'erreur sous chaque champ concerné
- Vérifier que l'email n'est pas déjà utilisé (via `findByEmail()`)
- En cas de succès, rediriger vers `liste.php`

#### `pages/modifier.php`

Reçoit un `?id=` en GET. Affiche le formulaire pré-rempli avec les données actuelles.

- Même logique de validation que `ajouter.php`
- En cas de succès, rediriger vers `pages/profil.php?id=X`

#### `pages/supprimer.php`

Reçoit un `?id=` en GET.

- Afficher une page de confirmation avec le nom de l'apprenant
- Deux boutons : **Confirmer la suppression** (POST) et **Annuler** (lien vers liste)
- Après suppression, rediriger vers `liste.php?message=supprime`

---

## Contraintes techniques

- Toutes les données affichées dans le HTML doivent être passées dans `htmlspecialchars()` pour éviter les failles XSS
- Toutes les requêtes avec paramètres doivent utiliser des requêtes préparées PDO (protection contre les injections SQL)
- Aucune requête SQL en dehors de `UserRepository.php`
- Aucun HTML dans les classes PHP (`User`, `UserRepository`, `Database`)
- Le code doit être indenté et lisible

---

## Contraintes techniques

**Bonus :**
Ajouter un login admin (nécessite un changement au niveau de la base de données, la classe User, ajout de nouvelles pages...)

---

*Solicode Tanger — Formation Développement Web · PHP Orienté Objet*
