## Introduction

Bienvenue dans ce guide pour concevoir votre première entité sur Burg'War.

Nous allons partir du principe que vous avez lu le [Guide pour modder le jeu]([FR]-Guide-pour-modder-le-jeu) et vous invitons à le lire avant de continuer si ce n'est pas déjà fait.

## Qu'est-ce qu'une entité ?

Dans Burg'War, tous les objets avec lesquels vous avez l'occasion d’interagir, une boite physique, le monde immobile sous vos pieds, et même le hamburger du joueur lui-même sont des entités !

Les entités représentent donc tous les éléments avec lesquels vous pouvez interagir (ou non) dans le jeu.  

*Note: il existe une autre catégorie pour les armes des joueurs, qui ne sont pas des entités classiques, celles-ci sont détaillées dans le [Guide pour concevoir une arme]([FR]-Guide-pour-concevoir-une-arme).*  
*Il est possible que dans une version future la distinction entre entité et arme soit retirée.*

## Comment créer une entité ?

Pour créer une entité, il suffit de rajouter un fichier portant son nom dans le dossier `entities` du jeu ou d'un mode de jeu, selon le moment où vous souhaitez qu'elle soit référencée dans le jeu. Par exemple si vous voulez que votre entité soit disponible peu importe le mode de jeu, vous pouvez la rajouter dans le dossier `scripts/entities`, si vous souhaitez qu'elle n'existe que lorsqu'un mode de jeu particulier est joué vous pouvez la créer dans le dossier `<modedejeu>/entities`.

*Note: actuellement le jeu ne supporte pas encore les mods à proprement parler, nous vous recommandons de créer vos entités dans le dossier entities du jeu en attendant.*

Le nom que vous donnez à votre script définira le nom interne de votre entité, par exemple le fichier `entities/test.lua` donnera l'entité `entity_test`.

À noter qu'il est également possible de créer un dossier pour séparer les fichiers de votre entité, par exemple : `entities/test` contenant les fichiers `shared.lua`, `sv_init.lua` et `cl_init.lua`.  
Ces fichiers seront chargés (si présents) en fonction de si vous vous situez du côté serveur ou du côté client.

Si vous ne faites qu'un seul fichier, celui-ci sera chargé par le client et le serveur (que vous pourrez différencier avec les globales `CLIENT` et `SERVER`), ou uniquement le serveur si votre entité n'a pas d'existence sur le client.

## Le script d'une entité

Un script classique pour une entité ressemble à celui-ci : 
```lua
RegisterClientScript()

local entity = ScriptedEntity({
	IsNetworked = true
})

entity:On("Init", function (self)
end)
```

Nous utilisons la fonction spéciale `ScriptedEntity` pour créer (et récupérer) la table représentant notre classe d'entité, celle-ci va être partagée par toutes les instances de notre entité.  
À cette fonction nous passons une table contenant des paramètres immuables qui définiront notre entité, ici en particulier nous utilisons `IsNetworked` pour indiquer que cette entité doit être répliquée entre le serveur et le client. Cela signifie que si nous créons une instance de notre entité côté serveur, elle sera également créée du côté de tous les clients susceptibles de la voir.

*Note: la réplication ne fonctionne que dans le sens du serveur au client, si vous créez votre entité du côté client celle-ci n'existera que pour ce client en particulier.*

Il est donc important que le script de notre entité soit accessible au client, ce qui se fait avec la fonction [RegisterClientScript](RegisterClientScript).

*Note: bien que plus rares, certaines entités peuvent n'exister que côté serveur, auquel cas la réplication et l'enregistrement du script pour le client ne sont pas nécessaires/souhaitables*.

## Testons notre entité

Pour tester notre entité, nous pourrions l'instancier dans le jeu avec la fonction [match.CreateEntity](match.CreateEntity) depuis par exemple le mode de jeu (ou même une autre entité), mais nous allons plutôt passer par l'éditeur de map pour plus de simplicité.

Lancez l'éditeur de map de Burg'War et ouvrez la map `entity_map` que vous trouverez dans le dossiers `maps` du jeu.

![Ouvrons la map dans l'éditeur de map de BurgWar](https://burgwar.digitalpulsesoftware.net/entity_test1.png)

Pour créer notre entité, il nous suffit maintenant de cliquer sur le symbole de l'ampoule dans la barre d'outils, et de sélectionner `entity_test` (si vous avez appelé votre fichier `test.lua`) dans la liste.

![Créons notre entité](https://burgwar.digitalpulsesoftware.net/entity_test2.png).

Cliquez sur "OK" pour créer notre entité et voilà !

![Notre entité est créée](https://burgwar.digitalpulsesoftware.net/entity_test3.png).

Félicitations, vous venez d'instancier votre première entité, même si celle-ci ne consiste pour l'instant qu'en un point invisible, que vous pouvez déplacer sur la map.

## Rendons notre entité plus intéressante

Retournons sur le script de notre entité (vous pouvez garder l'éditeur de map ouvert, nous y reviendrons).

Une fois que nous avons récupérés la table de notre entité, nous pouvons connecter les [événements](Element-events) qui nous intéressent, dont le plus important : [Init](Element-events---Init).

Cet événement est déclenché lorsque notre entité est instanciée, que ce soit côté serveur ou client, et reçoit par paramètre la table d'instance de notre entité. **Celle-ci lui est propre** et deux instances d'une même entité auront donc chacune leur propre table d'instance.  
Cette table est néanmoins liée à notre table d'entité, et nous avons accès à ses valeurs / fonctions, par exemple : 
```lua
RegisterClientScript()

local entity = ScriptedEntity({
	IsNetworked = true
})

entity.Var = 42 -- Cette valeur est partagée entre toutes les instances de notre entité

entity:On("Init", function (self)
    print(self.Var) -- Affiche 42
    self.Var = math.random(1,100) -- Nous redéfinissons Var pour notre instance d'entité avec une valeur aléatoire
    print(self.Var) -- Affiche une valeur différente pour chaque instance d'entité
end)
```

Pour ceux qui seraient familier avec le langage Lua, le mécanisme employé ici est la [metatable](https://stackoverflow.com/questions/37653693/how-to-understand-metatable-in-lua).  
Ce qui se passe donc lors du premier print est que comme `self.Var` n'existe pas (`nil`), le jeu va aller chercher s'il n'existe pas une variable `Var` dans la table d'entité, la trouve et retourne sa valeur.  
Lorsque nous effectuons l'affectation de `self.Var`, nous n'overridons pas la valeur `Var` de la table d'entité, nous définissons juste la variable `Var` dans notre table d'instance.  
Lors du second print, `self.Var` existe et sa valeur est donc renvoyée à la place de celle `Var` dans notre table d'entité (qui vaut toujours 42).

Il est important pour la suite de faire la différence entre la table de votre entité (commune à toutes les instances d'entité) et la table d'instance, qui lui est propre. Cela vous servira pour enregistrer des valeurs propres à vos instances d'entités (ou communes à toutes vos entités).

Pour rendre notre entité plus intéressante, nous allons donc lui demander d'afficher un sprite, avec la fonction [AddSprite](Element：AddSprite).  
Néanmoins comme cette fonction n'existe que côté client, nous devons nous assurer que nous ne l'appelons que côté client en vérifiant `CLIENT`.

```lua
entity:On("Init", function (self)
    if (CLIENT) then
        self:AddSprite({
            TexturePath = "box.png"
        })
    end
end)
```

Rajoutez également la ligne
```lua
RegisterClientAssets("box.png")
```

au-dessus de votre script, ceci fera en sorte que les clients qui n'ont pas le fichier le téléchargent en se connectant au serveur et leur permettra d'afficher le sprite.

Retournons maintenant sur l'éditeur de map, pour que celui-ci prenne en compte nos modifications nous devons lui demander de mettre à jour les scripts, rien de plus simple, dans la barre de menu au-dessus cliquez sur "Editor" et puis "Reload scripts", ceci aura pour l'effet de recharger tous les scripts d'entités et de les actualiser dans l'éditeur.

![Tadaa!](https://burgwar.digitalpulsesoftware.net/entity_test4.png).

Je vous suggère de déplacer notre entité pour qu'elle soit au-dessus du sol et à côté du joueur pour la suite.

Notre entité a l'air de plutôt bien fonctionner, mais si nous cliquons sur le bouton "Play" (ou que nous compilons notre map et la chargeons dans le jeu) nous nous rendons compte de deux choses : notre entité ne dispose pas de collisions et ne tombe pas sur le sol !

![Pas de collisions](https://burgwar.digitalpulsesoftware.net/entity_test5.png).

La raison est simple : notre entité ne fait rien de plus que ce qu'on lui a demandé, et nous lui avons simplement demandé d'afficher un sprite à sa position.  
Demandons-lui maintenant de rajouter des collisions, ceci peut se faire avec la fonction [SetColliders](Entity：SetColliders) : 

`self:SetColliders(Rect(-Vec2(128, 128), Vec2(128, 128)))`

**Attention**, dans Burg'War les collisions sont simulées à la fois côté serveur et côté client (pour la prédiction), ce qui signifie que la fonction doit être appelée avec les mêmes paramètres côté serveur et côté client pour avoir des résultats corrects !  

Nous appelons donc cette fonction avant le test nous disant si nous nous trouvons côté client : 
```lua
entity:On("Init", function (self)
    self:SetColliders(Rect(-Vec2(128, 128), Vec2(128, 128)))
    if (CLIENT) then
        self:AddSprite({
            TexturePath = "box.png"
        })
    end
end)
```

Sauvegardez et cliquez sur le bouton play de l'éditeur : notre boite est maintenant un obstacle pour le joueur !

Néanmoins, celle-ci est immobile et n'est pas soumise à la physique (c'est ce qu'on appelle un *Kinematic Body* dans le milieu des moteurs physique).  

Pour que celle-ci soit simulée physiquement, nous devons l'initialiser en tant que `Rigid Body`, avec la fonction [InitRigidBody](Entity：InitRigidBody), celle-ci prend en paramètre la masse que nous souhaitons attribuer à notre objet : 
```lua
    self:InitRigidBody(1) -- nous définissons notre entité comme un rigid body de masse 1
```

Cliquez sur play, et remarquez que la boite tombe maintenant au sol, et vous pouvez même la pousser très facilement dans le vide !

![De la physique !](https://burgwar.digitalpulsesoftware.net/entity_test6.png).

La raison pour laquelle vous pouvez pousser la caisse aussi facilement dans le vide est parce que le joueur possède une masse beaucoup plus importante qu'elle (de `50` par défaut), essayez d'augmenter la masse du rigid body pour voir la différence !

## Une affaire de propriétés

// TODO