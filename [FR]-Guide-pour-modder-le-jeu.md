Burg'War est un jeu massivement porté sur le modding, envie donc de *tweaker* (modifier les réglages) de quelques entités ? D'ajouter une nouvelle arme, ou encore de faire votre propre mode de jeu ? Vous êtes à la bonne place !

# Comment fonctionne le jeu ?

Le jeu est programmé principalement sur deux couches :
- Un **noyau** (core), en C++.  
Le rôle du noyau est de s'occuper de toutes la partie "fixe" du jeu, comme la façon dont des joueurs sont synchronisés sur un serveur, le téléchargement des ressources manquantes lors de la connexion à un serveur, la manière dont il faut afficher du texte, des images à l'écran, etc.
Bref, beaucoup de choses indispensables pour jouer. C'est du code compilé (traduit en langage machine) avant distribution du jeu et stocké dans les .dll/.exe accompagnant le jeu.

- Le **gameplay**, en [Lua](https://www.lua.org/).  
Le rôle de la couche gameplay est d'apporter du contenu au jeu (entités, armes, modes de jeu, etc.) en utilisant des fonctionnalités exposées par le noyau. Toutes les entités (burger, monde, passages secrets, grappin) du jeu en font partie. Contrairement au noyau, ce code n'est pas traduit en langage machine avant le lancement d'une partie en jeu.  
Cette subtilité vous permet de la modifier pour qu'elle soit prise en compte dans vos parties, et si vous hébergez un serveur multijoueur, cela fonctionnera même chez les joueurs le rejoignant sans la moindre action de leur part !

# Où trouver le code gameplay et comment le modifier

# Tester ses modifications