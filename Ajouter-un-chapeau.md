Comme je vous l'ai annoncé, vous pouvez rajouter autant de chapeaux que vous le voulez.

Pour cela suivez ces différentes étapes:


# I. Se rendre dans le fichier approprié

Pour rajouter une bannière vous devez vous rendre dans le dossier Chapeaux et ouvrir le fichier correspondant à la catégorie dans lequel vous voulez le placer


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

Ensuite vous devez la copier après les bannières déjà créé juste avant les messages.


# III. Modifiez la template

* Définissez le nom du template (il n'aura aucune utilité pour la suite mais il ne doit pas y avoir deux templates avec le même nom)
* Si vous voulez désactiver ce chapeaux temporairement vous mettez stat sur false. 
* Définissez le nom (remplacez nom1) et la description (remplacez description1) si le joueur a obtenu ce chapeau. 
* Définissez ensuite le nom (remplacez nom2) et la description (remplacez description2) si le joueur n'a pas ce chapeau mais qu'il a suffisamment d'argent pour l'acheter.
* Puis, définissez le nom (remplacez nom3) et la description (remplacez description3) si le joueur n'a pas ce chapeau et qu'il n'a pas suffisamment d'argent pour l'acheter.
* Définissez le prix (sert pour l'achat).
* Définissez la rareté sur 5 étoiles (sert pour les boxs).
* Mettez les nbt de la tête (pour les obtenir voir en-dessous).
* Définissez dans quelle page se trouvera le chapeau ainsi que le slot dans cette page.

Pour terminer vous devez reload la configuration, suit en reload le skript soit avec la commande "/HubUtility config reload"

# IV. Exemple 

Pour notre exemple nous allons utiliser la tête présente [Ici](https://minecraft-heads.com/custom/heads/monsters/21488-shiny-flareon). Les nbt sont donc [pre][code]{SkullOwner:{Id:"26f865f8-0510-4551-b393-218e0ff90fb1",Properties:{textures:[{Value:"eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvODdmOWJjYmZiNGRmOWFhNDg0ZTllMzI0ZTVlNDJkYTY5MTkzOTU2ODRhMjMyMTVmMGZmZTkxMmU5MDlhNGExOCJ9fX0="}]}}}[/code][/pre].

* Le chapeau coutera 500 et sera de rareté 1
* Le chapeau sera sur la page 1 dans le slot 10
* On veut que le nom si le joueur peut utiliser le chapeau est "&6Evoli" et la description "&7Cliquez pour activer le chapeau"
* On veut aussi que le nom si le joueur peut acheter le chapeau est "&4Evoli (achat possible)" et la description "&cCliquez pour acheter le chapeau"
* Pour finir on veut que le nom si le joueur n'a pas assez d'argent pour acheter le chapeau soit "&4Evoli (achat impossible)" et la description "&cVous n'avez pas assez d'argent"

On obtient donc le code : 

<pre><code>Evoli:
    Stat: true
    Obtenu:
        Name: "&6Evoli"
        Lore: "&7Cliquez pour activer le chapeau"
    NonObtenu:
        Possible:  
            Name: "&4Evoli (achat possible)"
            Lore: "&cCliquez pour acheter le chapeau"
        Impossible:
            Name: "&4Evoli (achat impossible)"
            Lore: "&cVous n'avez pas assez d'argent"
        Prix: 500
        Rarete: 1
    Nbt: '{SkullOwner:{Id:"26f865f8-0510-4551-b393-218e0ff90fb1",Properties:{textures:[{Value:"eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvODdmOWJjYmZiNGRmOWFhNDg0ZTllMzI0ZTVlNDJkYTY5MTkzOTU2ODRhMjMyMTVmMGZmZTkxMmU5MDlhNGExOCJ9fX0="}]}}}'
    Page: 1
    Slot: 10</code></pre>

Voili voilou 