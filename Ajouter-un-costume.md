Comme je vous l'ai annoncé, vous pouvez rajouter autant de costumes que vous le voulez.

Pour cela suivez ces différentes étapes:


# I. Se rendre dans le fichier approprié

Pour rajouter un chapeau vous devez vous rendre dans le dossier Costumes et ouvrir le fichier config.yml.


# II. Rajouter une template

Vous devez récupérez cette template : 

<pre><code>[ID]:
      Stat: true
      Obtenu:
        Name: "[NameGui1]"
        Lore: "[LoreGui1]"
      NonObtenu:
        Possible:  
          Name: "[NameGui2]"
          Lore: "[LoreGui2]"
        Impossible:
          Name: "[NameGui3]"
          Lore: "[LoreGui3]"
        Prix: [Number]
        Rarete: [Integer]
      Tete: 
        Stat: true 
        Item: [ItemTête] 
        Nbt: [NBTTête]'
        Name: "[NameTête]"
        Lore: "[LoreTête]"
      Chestplate:
        Stat: true
        Item: [ItemChestplate]
        Nbt: "[NBTChestplate]"
        Name: "[NameChestplate]"
        Lore: "[LoreChestplate]"
      Leggings:
        Stat: true
        Item: [ItemLeggings]
        Nbt: "[NBTLeggings]"
        Name: [NameLeggings]"
        Lore: "[LoreLeggings]"
      Boots:
        Stat: true
        Item: [ItemBoots]
        Nbt: "[ItemBoots]"
        Name: "[NameBoots]"
        Lore: "[LoreBoots]"
      Page: [IntegerPage]
      Slot: [IntegerSlot]</code></pre>

Ensuite vous devez la copier après les costumes déjà créés juste avant les messages.

# III. Modifiez la template

* Définissez le nom du template (il n'aura aucune utilité pour la suite mais il ne doit pas y avoir deux templates avec le même nom)
* Si vous voulez désactiver ce costume temporairement vous mettez stat sur false. 
* Définissez le nom (à la place de [NameGui1]) et la description (à la place de DescriptionGui1) affichés dans le GUI si le joueur a obtenu ce costume. 
* Définissez ensuite le nom (à la place de [NameGui2]) et la description (à la place de [DescriptionGui2]) affichés dans le GUI si le joueur n'a pas ce costume mais qu'il a suffisamment d'argent pour l'acheter.
* Puis, définissez le nom (à la place de [NameGui3]) et la description (à la place de [DescriptionGui3]) affichés dans le GUI si le joueur n'a pas ce costume et qu'il n'a pas suffisamment d'argent pour l'acheter.
* Définissez le prix (sert pour l'achat) à la place de [Number].
* Définissez la rareté sur 5 étoiles (sert pour les boxs) à la place de [Integer].
* Définissez l'item et les nbt de la tête (à la place de [ItemTête] et [NBTTête]) ainsi que les noms et descriptions dans l'inventaire du joueur (à la place de [NameTête] et [DescriptionTête]), ce sera l'item affiché dans le gui.
* Définissez l'item et les nbt du chestplate (à la place de [ItemChestplate] et [NBTChestplate]) ainsi que les noms et descriptions dans l'inventaire du joueur (à la place de [NameChestplate] et [DescriptionChestplate]) 
* Définissez l'item et les nbt du leggings (à la place de [ItemLeggings] et [NBTLeggings]) ainsi que les noms et descriptions dans l'inventaire du joueur (à la place de [NameLeggings] et [DescriptionLeggings]) 
* Définissez l'item et les nbt des bottes (à la place de [ItemBoots] et [NBTBoots]) ainsi que les noms et descriptions dans l'inventaire du joueur (à la place de [NameBoots] et [DescriptionBoots])

Pour terminer vous devez reload la configuration, suit en reload le skript soit avec la commande "/HubUtility config reload".


# IV. Exemple 

Pour notre exemple nous allons utiliser la tête présente [Ici](https://minecraft-heads.com/custom/heads/monsters/21488-shiny-flareon). Les nbt sont donc [pre][code]{SkullOwner:{Id:"26f865f8-0510-4551-b393-218e0ff90fb1",Properties:{textures:[{Value:"eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvODdmOWJjYmZiNGRmOWFhNDg0ZTllMzI0ZTVlNDJkYTY5MTkzOTU2ODRhMjMyMTVmMGZmZTkxMmU5MDlhNGExOCJ9fX0="}]}}}[/code][/pre]. 

Pour la couleur de l'armure nous allons utiliser {display:{color:9059855}} obtenu grâce au lien [Ici](http://minecraft.tools/fr/armor.php?color=%238a3e0f)

* Le costume coutera 500 et sera de rareté 1
* Le costume sera sur la page 1 dans le slot 10
* On veut que le nom si le joueur peut utiliser le costume sois "&6Chewbacca" et la description "&7Cliquez pour activer le costume"
* On veut aussi que le nom si le joueur peut acheter le costume soit "&4Chewbacca (achat possible)" et la description "&cCliquez pour acheter le costume"
* Le nom si le joueur n'a pas assez d'argent pour acheter le costume sera "&4Chewbacca (achat impossible)" et la description "&cVous n'avez pas assez d'argent".
* Le nom de la tête dans l'inventaire sera "&6Chewbacca Tête" et la description "&7Costume Chewbacca"
* Le nom du chestplate dans l'inventaire sera "&6Chewbacca Chestplate" et la description "&7Costume Chewbacca"
* Le nom du leggings dans l'inventaire sera "&6Chewbacca Leggings" et la description "&7Costume Chewbacca"
* Le nom des Boots dans l'inventaire sera "&6Chewbacca Boots" et la description "&7Costume Chewbacca"

On obtient donc le code : 

<pre><code>Chewbacca:
      Stat: true
      Obtenu:
        Name: "&6Chewbacca"
        Lore: "&7Cliquez pour activer le costume"
      NonObtenu:
        Possible:  
          Name: "&4Chewbacca (achat possible)"
          Lore: "&cCliquez pour acheter le costume"
        Impossible:
          Name: "&4Chewbacca (achat impossible)"
          Lore: "&cVous n'avez pas assez d'argent"
        Prix: 500
        Rarete: 1
      Tete: 
        Stat: true 
        Item: player head 
        Nbt: '{SkullOwner:{Id:"26f865f8-0510-4551-b393-218e0ff90fb1",Properties:{textures:[{Value:"eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvODdmOWJjYmZiNGRmOWFhNDg0ZTllMzI0ZTVlNDJkYTY5MTkzOTU2ODRhMjMyMTVmMGZmZTkxMmU5MDlhNGExOCJ9fX0="}]}}}'
        Name: "&6Chewbacca Tête"
        Lore: "&7Costume Chewbacca"
      Chestplate:
        Stat: true
        Item: leather chestplate
        Nbt: "{display:{color:9059855}}"
        Name: "&6Chewbacca Chestplate"
        Lore: "&7Costume Chewbacca"
      Leggings:
        Stat: true
        Item: leather leggings
        Nbt: "{display:{color:9059855}}"
        Name: "&6Chewbacca Leggings"
        Lore: "&7Costume Chewbacca"
      Boots:
        Stat: true
        Item: leather boots
        Nbt: "{display:{color:9059855}}"
        Name: "&6Chewbacca Boots"
        Lore: "&7Costume Chewbacca"
      Page: 1
      Slot: 10</code></pre>

Voili voilou ;)