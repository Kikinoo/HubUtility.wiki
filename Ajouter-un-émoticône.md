Comme je vous l'ai annoncé, vous pouvez rajouter autant d'émoticône que vous le voulez.

Pour cela suivez ces différentes étapes:


# I. Se rendre dans le fichier approprié

Pour rajouter un chapeau vous devez vous rendre dans le dossier Emotes et ouvrir le fichier config.yml.


# II. Rajouter une template

Vous devez récupérez cette template : 

<pre><code>[Nom]:
    Stat: true
    Obtenu:
        Name: "Nom1"
        Lore: "Description1"
    NonObtenu:
        Possible:  
            Name: "Nom2"
            Lore: "Description2"
        Impossible:
            Name: "Nom3"
            Lore: "Description3"
        Prix: [number]
        Rarete: [integer]
    Nbt: '[Nbt de la tête]'
    Page: [integer]
    Slot: [integer]</code></pre>

Ensuite vous devez la copier après les émoticônes déjà créés juste avant les messages.


# III. Modifiez la template

* Définissez le nom du template (il n'aura aucune utilité pour la suite mais il ne doit pas y avoir deux templates avec le même nom)
* Si vous voulez désactiver cet émoticône temporairement vous mettez stat sur false. 
* Définissez le nom (remplacez nom1) et la description (remplacez description1) si le joueur a obtenu cet émotic$one. 
* Définissez ensuite le nom (remplacez nom2) et la description (remplacez description2) si le joueur n'a pas cet émoticône mais qu'il a suffisamment d'argent pour l'acheter.
* Puis, définissez le nom (remplacez nom3) et la description (remplacez description3) si le joueur n'a pas cet émoticône et qu'il n'a pas suffisamment d'argent pour l'acheter.
* Définissez le prix (sert pour l'achat).
* Définissez la rareté sur 5 étoiles (sert pour les boxs).
* Mettez les nbt de la tête (pour les obtenir voir en-dessous).
* Définissez dans quelle page se trouvera cet émoticône ainsi que le slot dans cette page.

Pour terminer vous devez reload la configuration, suit en reload le skript soit avec la commande "/HubUtility config reload"

# IV. Exemple 

Pour notre exemple nous allons utiliser la tête présente [Ici](https://minecraft-heads.com/custom/miscellaneous/15937-emoticon-red-angry). Les nbt sont donc [pre][code]{SkullOwner:{Id:"a5b19a29-5bf8-4b14-b0b4-3c245b925928",Properties:{textures:[{Value:"eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNGZiOTdiMTdjNjM5NTM5MjY1OGYzMjcxOGFhNDZiZWZhMWMzMWQzNTcyNjUxYzMwZjdkMmJmM2I5M2Y2ZWFkOSJ9fX0="}]}}}[/code][/pre].

* Cet émoticône coutera 500 et sera de rareté 1
* Cet émoticône sera sur la page 1 dans le slot 10
* On veut que le nom si le joueur peut utiliser cet émoticône est "&6Furieux" et la description "&7Cliquez pour activer cet émoticône"
* On veut aussi que le nom si le joueur peut acheter cet émoticône est "&4Furieux (achat possible)" et la description "&cCliquez pour acheter cet émoticône"
* Pour finir on veut que le nom si le joueur n'a pas assez d'argent pour acheter cet émoticône soit "&4Furieux (achat impossible)" et la description "&cVous n'avez pas assez d'argent"

On obtient donc le code : 

<pre><code>Furieux:
    Stat: true
    Obtenu:
        Name: "&6Furieux"
        Lore: "&7Cliquez pour activer cet émoticône"
    NonObtenu:
        Possible:  
            Name: "&4Furieux (achat possible)"
            Lore: "&cCliquez pour acheter cet émoticône"
        Impossible:
            Name: "&4Furieux (achat impossible)"
            Lore: "&cVous n'avez pas assez d'argent"
        Prix: 500
        Rarete: 1
    Nbt: '{SkullOwner:{Id:"a5b19a29-5bf8-4b14-b0b4-3c245b925928",Properties:{textures:[{Value:"eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNGZiOTdiMTdjNjM5NTM5MjY1OGYzMjcxOGFhNDZiZWZhMWMzMWQzNTcyNjUxYzMwZjdkMmJmM2I5M2Y2ZWFkOSJ9fX0="}]}}}'
    Page: 1
    Slot: 10</code></pre>

Voili voilou 