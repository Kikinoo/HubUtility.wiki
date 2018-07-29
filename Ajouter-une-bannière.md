Comme je vous l'ai annoncé, vous pouvez rajouter autant de bannières que vous le voulez.

Pour cela suivez ces différentes étapes:


# I. Se rendre dans le fichier approprié

Pour rajouter une bannière vous devez vous rendre dans le dossier Banners et ouvrir le fichier config.yml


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
    Item: [item]
    Nbt: '[Nbt de la banner]'
    Page: [integer]
    Slot: [integer]</code></pre>

Ensuite vous devez la copier après les bannières déjà créé juste avant les messages.


# III. Modifiez la template

* Définissez le nom du template (il n'aura aucune utilité pour la suite mais il ne doit pas y avoir deux templates avec le même nom)
* Si vous voulez désactiver cette bannière temporairement vous mettez stat sur false. 
* Définissez le nom (remplacez nom1) et la description (remplacez description1) si le joueur a obtenu cette bannière. 
* Définissez ensuite le nom (remplacez nom2) et la description (remplacez description2) si le joueur n'a pas cette bannière mais qu'il a suffisamment d'argent pour l'acheter.
* Puis, définissez le nom (remplacez nom3) et la description (remplacez description3) si le joueur n'a pas cette bannière et qu'il n'a pas suffisamment d'argent pour l'acheter.
* Définissez le prix (sert pour l'achat).
* Définissez la rareté sur 5 étoiles (sert pour les boxs).
* Rentrer l'item de base (la bannière de base sans motif par exemple white banner)
* Mettez les nbt de la bannières (pour les obtenir voir en-dessous).
* Définissez dans quelle page se trouvera la bannière ainsi que le slot dans cette page.

Pour terminer vous devez reload la configuration, suit en reload le skript soit avec la commande "/HubUtility config reload"

# IV. Exemple 

Pour notre exemple nous allons utiliser la bannière présente [Ici](http://minecraft.tools/fr/banner.php?color_id_0=0&shape_id_1=22&color_id_1=1&shape_id_2=32&color_id_2=0&shape_id_3=10&color_id_3=0&shape_id_4=12&color_id_4=0&shape_id_5=1&color_id_5=1&shape_id_6=26&color_id_6=1#crafting). Les nbt sont donc [pre][code]{BlockEntityTag:{Patterns:[{Color:1,Pattern:"mr"},{Color:0,Pattern:"flo"},{Color:0,Pattern:"ls"},{Color:0,Pattern:"rs"},{Color:1,Pattern:"mc"},{Color:1,Pattern:"bo"}]}}[/code][/pre] et la base est une bannière noire.

* La bannière coutera 500 et sera de rareté 1
* La bannière sera sur la page 1 dans le slot 10
* On veut que le nom si le joueur peut utiliser la bannière est "&6Red and Black" et la description "&7Cliquez pour activer la bannière"
* On veut aussi que le nom si le joueur peut acheter la bannière est "&4Red and Black (achat possible)" et la description "&cCliquez pour acheter la bannière"
* Pour finir on veut que le nom si le joueur n'a pas assez d'argent pour acheter la bannière soit "&4Red and Black (achat impossible)" et la description "&cVous n'avez pas assez d'argent"

On obtient donc le code : 

<pre><code>RedAndBlack:
    Stat: true
    Obtenu:
        Name: "&6Red and Black"
        Lore: "&7Cliquez pour activer la bannière"
    NonObtenu:
        Possible:  
            Name: "&4Red and Black (achat possible)"
            Lore: "&cCliquez pour acheter la bannière"
        Impossible:
            Name: "&4Red and Black (achat impossible)"
            Lore: "&cVous n'avez pas assez d'argent"
        Prix: 500
        Rarete: 1
    Item: black banner
    Nbt: '{BlockEntityTag:{Patterns:[{Color:1,Pattern:"mr"},{Color:0,Pattern:"flo"},{Color:0,Pattern:"ls"},{Color:0,Pattern:"rs"},{Color:1,Pattern:"mc"},{Color:1,Pattern:"bo"}]}}'
    Page: 1
    Slot: 10</code></pre>

Voili voilou 