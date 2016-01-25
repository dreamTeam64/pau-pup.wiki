# Cahier des charges de l'espace perso

## contraintes

* Page d'inscription (avec un code qu'on se partage pour pas qu'il y est des gens qui s'inscrivent autre que nous ^^)
* l'accès doit se faire par une page de connexion login/mdp
* Sauvegarde de l'username via une case "remember me".
* les mdp ne doivent pas pouvoir être intercepté clairement par une attaque du milieu
* les sessions doivent ne doivent pas être active plus de 15 min après la déconnexion du client
* le page doit avertir le client par une bannière pop up discrète et visible que le serveur stock des cookies sur son pc
* le formulaire doit être géré en javascript

## Contenu de l'espace

* Voir les résultats de la page Contact sous forme d'un tableau
* Un bouton de notification
* Personnalisation du profil de l'utilisateur (changement de Nom, mot de passe, image de profil)
* Gestion de la base de données graphique (suppression,ajout,modification ...)
## test
### navigateurs

* La page doit fonctionner sur (Chrome,Edge,Firefox,Opera)

### MySQL

* les requêtes doivent être sécurisé
* hachage des code MD5

![databases](http://paupup.ddns.net/Images/bdd1.png)
![databases](http://paupup.ddns.net/Images/bdd2.png)