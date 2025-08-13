## Page d'accueil :<br><br>

<p ><atarget="_blank"><img src="wp-content/home page.png" width="1000" alt="Laravel Logo"></a></p>
      NOTRE HISTOIRE :<br><br>
<p ><atarget="_blank"><img src="wp-content/home page 2.png" width="1000" alt="Laravel Logo"></a></p>
      MENU : <br><br>
<p ><atarget="_blank"><img src="wp-content/home page 3.png" width="1000" alt="Laravel Logo"></a></p>
      GALERIE : <br><br>
<p ><atarget="_blank"><img src="wp-content/home page 4.png" width="1000" alt="Laravel Logo"></a></p>
      HORAIRES : <br><br>
<p ><atarget="_blank"><img src="wp-content/home page 5.png" width="1000" alt="Laravel Logo"></a></p>
      CONTACT : <br><br>
<p ><atarget="_blank"><img src="wp-content/home page 6.png" width="1000" alt="Laravel Logo"></a></p>
<br><br>

## VOIR LE MENU ET COMMANDER :<br><br>

<p ><atarget="_blank"><img src="wp-content/ordering page.png" width="1000" alt="Laravel Logo"></a></p><br>
<p ><atarget="_blank"><img src="wp-content/panee.png" width="1000" alt="Laravel Logo"></a></p><br>
<p ><atarget="_blank"><img src="wp-content/comande.png" width="1000" alt="Laravel Logo"></a></p><br>
<p ><atarget="_blank"><img src="wp-content/att accesptation.png" width="1000" alt="Laravel Logo"></a></p><br>
       INTERFACE DE L’APPLICATION POUR ACCEPTER OU REFUSER UNE COMMANDE : <br><br>
<p ><atarget="_blank"><img src="wp-content/apk order.png" width="1000" alt="Laravel Logo"></a></p><br>
<p ><atarget="_blank"><img src="wp-content/comande accpti.png" width="1000" alt="Laravel Logo"></a></p><br>
<br><br>

## RÉSERVATION DE TABLE :<br><br>

<p ><atarget="_blank"><img src="wp-content/resrvation de table.png" width="1000" alt="Laravel Logo"></a></p><br>
<p ><atarget="_blank"><img src="wp-content/rserv tablae 2.png" width="1000" alt="Laravel Logo"></a></p><br>
<p ><atarget="_blank"><img src="wp-content/att de accptation.png" width="1000" alt="Laravel Logo"></a></p><br>
       INTERFACE DE L’APPLICATION POUR ACCEPTER OU REFUSER UNE RÉSERVATION : <br><br>
<p ><atarget="_blank"><img src="wp-content/apk reserv table.png" width="1000" alt="Laravel Logo"></a></p><br>
<p ><atarget="_blank"><img src="wp-content/resrvation accptoiii.png" width="1000" alt="Laravel Logo"></a></p><br>

<br><br>

<!DOCTYPE html>
<html lang="en">
<head>
	<meta name="viewport" content="width=device-width" />
	<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
	<title>WordPress &#8250; ReadMe</title>
	<link rel="stylesheet" href="wp-admin/css/install.css?ver=20100228" type="text/css" />
</head>
<body>
<h1 id="logo">
	<a href="https://wordpress.org/"><img alt="WordPress" src="wp-admin/images/wordpress-logo.png" /></a>
</h1>
<p style="text-align: center">Plateforme sémantique de publication personnelle</p>

<h2>Installation : la fameuse installation en 5 minutes</h2>
<ol>
	<li>Décompressez le paquet dans un répertoire vide et uploadez tout.</li>
	<li>Ouvrez <span class="file"><a href="wp-admin/install.php">wp-admin/install.php</a></span> dans votre navigateur. Cela vous guidera pour créer un fichier <code>wp-config.php</code> avec vos informations de connexion à la base de données.
		<ol>
			<li>Si cela ne fonctionne pas, pas de panique : tous les hébergeurs ne le supportent pas. Ouvrez <code>wp-config-sample.php</code> avec un éditeur de texte et renseignez vos informations de connexion.</li>
			<li>Enregistrez-le sous <code>wp-config.php</code> et uploadez-le.</li>
			<li>Rechargez <span class="file"><a href="wp-admin/install.php">wp-admin/install.php</a></span> dans votre navigateur.</li>
		</ol>
	</li>
	<li>Une fois le fichier de configuration prêt, l’installateur créera les tables nécessaires. En cas d’erreur, vérifiez votre <code>wp-config.php</code> puis réessayez. Si cela échoue encore, rendez-vous sur les <a href="https://wordpress.org/support/forums/">forums de support WordPress</a> avec un maximum d’informations.</li>
	<li><strong>Si vous n’avez pas saisi de mot de passe, notez celui généré pour vous.</strong> Si vous n’avez pas choisi de nom d’utilisateur, il sera <code>admin</code>.</li>
	<li>L’installateur vous redirigera vers la <a href="wp-login.php">page de connexion</a>. Connectez-vous avec les identifiants choisis. Si un mot de passe vous a été attribué, cliquez sur « Profil » pour le modifier.</li>
</ol>

<h2>Mises à jour</h2>
<h3>Via le module de mise à jour automatique</h3>
<ol>
	<li>Ouvrez <span class="file"><a href="wp-admin/update-core.php">wp-admin/update-core.php</a></span> dans votre navigateur et suivez les instructions.</li>
	<li>Voilà, c’est terminé !</li>
</ol>

<h3>Mise à jour manuelle</h3>
<ol>
	<li>Avant toute mise à jour, sauvegardez vos fichiers modifiés (par ex. <code>index.php</code>).</li>
	<li>Supprimez les anciens fichiers WordPress, en conservant vos personnalisations.</li>
	<li>Uploadez les nouveaux fichiers.</li>
	<li>Accédez à <span class="file"><a href="wp-admin/upgrade.php">/wp-admin/upgrade.php</a>.</span></li>
</ol>

<h2>Migration depuis d’autres systèmes</h2>
<p>WordPress peut <a href="https://wordpress.org/support/article/importing-content/">importer depuis plusieurs plateformes</a>. Installez d’abord WordPress comme ci-dessus, puis utilisez <a href="wp-admin/import.php">nos outils d’importation</a>.</p>

<h2>Configuration requise</h2>
<ul>
	<li><a href="https://secure.php.net/">PHP</a> version <strong>5.6.20</strong> ou supérieure.</li>
	<li><a href="https://www.mysql.com/">MySQL</a> version <strong>5.0</strong> ou supérieure.</li>
</ul>

<h3>Recommandations</h3>
<ul>
	<li><a href="https://secure.php.net/">PHP</a> version <strong>7.4</strong> ou supérieure.</li>
	<li><a href="https://www.mysql.com/">MySQL</a> version <strong>5.7</strong> ou supérieure OU <a href="https://mariadb.org/">MariaDB</a> version <strong>10.3</strong> ou supérieure.</li>
	<li>Le module Apache <a href="https://httpd.apache.org/docs/2.2/mod/mod_rewrite.html">mod_rewrite</a>.</li>
	<li>Support <a href="https://wordpress.org/news/2016/12/moving-toward-ssl/">HTTPS</a>.</li>
	<li>Un lien vers <a href="https://wordpress.org/">wordpress.org</a> sur votre site.</li>
</ul>


<p>WordPress est la suite officielle de <a href="http://cafelog.com/">b2/cafélog</a>. Initié par Michel V., poursuivi par les <a href="https://wordpress.org/about/">développeurs WordPress</a>. Pour soutenir le projet, <a href="https://wordpress.org/donate/">faites un don</a>.</p>

<h2>Licence</h2>
<p>WordPress est un logiciel libre, distribué sous la <abbr>GPL</abbr> v2 ou toute version ultérieure. Voir <a href="license.txt">license.txt</a>.</p>

</body>
</html>
