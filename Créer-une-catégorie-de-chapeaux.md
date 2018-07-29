Comme je vous l'ai annoncé, vous pouvez rajouter jusqu'à 53 catégorie de chapeaux.

Pour cela suivez ces différentes étapes:

# I. Se rendre dans le fichier approprié

Pour rajouter une catégorie de chapeaux vous devez vous rendre dans le dossier chapeaux et ouvrir le fichier Config.yml

# II. Rajouter une template

Vous devez récupérer cette template : 

<pre><code>[Nom]:
    Stat: true
    Item: {item]
    Name: "[NameGui]"
    Lore: "[DescriptionGui]"
    Slot: [integer]</code></pre>

Ensuite vous devez la copié à la fin du fichier après les catégories de bases.


# III. Modifier la template

* Définissez le nom de la catégorie, en fait ce sera le nom du fichier yml (à la place de [Nom])
* Définissez l'item qui sera affiché dans le GUI (à la place de [item]
* Choisissez un nom et une description de l'item (à la place de [NameGui] et [DescriptionGui])
* Pour finir définissez le slot dans lequel sera affiché l'item (à la place de [Integer])

Pour terminer vous devez reload la configuration, suit en reload le skript soit avec la commande "/HubUtility config reload"

# IV. Exemple

Pour notre exemple nous allons créer une catégorie nommé pokémon.
On veut que l'item qui le représente soit un diamond, qu'il est pour nom "&ePokémon" et pour description "&7Cliquez pour activer les chapeaux Pokémons" et qu'il se place au slot 0 du joueur (c'est à dire le premier slot).

On récupère la template que l'on complète pour obtenir : 
<pre><code>Pokemon:
    Stat: true
    Item: Diamond
    Name: "&ePokémon"
    Lore: "&7Cliquez pour activer les chapeaux Pokémons"
    Slot: 0</code></pre> 

Et voilà :)    
