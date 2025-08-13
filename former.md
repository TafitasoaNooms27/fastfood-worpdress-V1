# Présentation du projet

## Page d’accueil

- **Notre histoire**  
  ![Notre histoire](wp-content/home%20page%202.png)

- **Menu**  
  ![Menu](wp-content/home%20page%203.png)

- **Galerie**  
  ![Galerie](wp-content/home%20page%204.png)

- **Horaires**  
  ![Horaires](wp-content/home%20page%205.png)

- **Contact**  
  ![Contact](wp-content/home%20page%206.png)

---

## Voir le menu et commander

- **Page de commande**  
  ![Commande](wp-content/ordering%20page.png)

- **Panier**  
  ![Panier](wp-content/panee.png)

- **Validation de commande**  
  ![Validation de commande](wp-content/comande.png)

- **Attente d’acceptation**  
  ![Attente](wp-content/att%20accesptation.png)

- **Interface application – Accepter ou refuser une commande**  
  ![Interface commande](wp-content/apk%20order.png)  
  ![Commande acceptée](wp-content/comande%20accpti.png)

---

## Réservation de table

- **Formulaire de réservation**  
  ![Réservation table](wp-content/resrvation%20de%20table.png)

- **Confirmation de réservation**  
  ![Confirmation](wp-content/rserv%20tablae%202.png)

- **Attente d’acceptation**  
  ![Attente réservation](wp-content/att%20de%20accptation.png)

- **Interface application – Accepter ou refuser une réservation**  
  ![Interface réservation](wp-content/apk%20reserv%20table.png)  
  ![Réservation acceptée](wp-content/resrvation%20accptoiii.png)

---

# Guide WordPress
## Installation : La célèbre installation en 5 minutes

1. Décompressez le paquet dans un dossier vide et transférez tous les fichiers sur votre serveur.
2. Ouvrez `wp-admin/install.php` dans votre navigateur et suivez les instructions pour créer un fichier `wp-config.php` avec vos informations de base de données.  
   - Si cela ne fonctionne pas, éditez `wp-config-sample.php` avec un éditeur de texte, renseignez vos paramètres, enregistrez-le sous `wp-config.php` et transférez-le.
3. L’installeur créera les tables nécessaires. En cas d’erreur, vérifiez `wp-config.php` et réessayez.
4. Notez le mot de passe généré si vous n’en avez pas défini, et connectez-vous via `wp-login.php`.

---

## Mise à jour

### Automatique
1. Ouvrez `wp-admin/update-core.php` dans votre navigateur et suivez les instructions.

### Manuelle
1. Sauvegardez vos fichiers modifiés.
2. Supprimez les anciens fichiers WordPress (sauf ceux modifiés).
3. Téléversez les nouveaux fichiers.
4. Ouvrez `/wp-admin/upgrade.php` dans votre navigateur.

---

## Migration depuis d’autres systèmes

WordPress peut importer du contenu à partir de nombreux systèmes.  
Installez et configurez WordPress, puis utilisez les outils d’importation via `wp-admin/import.php`.

---

## Configuration requise

- PHP **5.6.20** ou supérieur
- MySQL **5.0** ou supérieur

### Recommandations

- PHP **7.4** ou supérieur
- MySQL **5.7** ou MariaDB **10.3** ou supérieur
- Module Apache `mod_rewrite`
- Support HTTPS
- Lien vers [wordpress.org](https://wordpress.org)

---