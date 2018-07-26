Comme je vous l'ai annoncé, vous pouvez modifier le contour d'un GUI c'est à dire le remplissage de toute les cases vides dans le GUI. 

Pour cela suivez ces différentes étapes:  

# I) Se rendre dans le fichier yml approprié  
Pour modifier le contour d'un gui vous devez vous rendre dans le fichier yml approprié. Par exemple, si vous voulez modifier le contour du GUI des particules de type ailes vous devez vous rendre dans le dossier Particules et ouvrir le fichier Wings.yml.

Une fois dans le fichier adéquat vous retrouverez en haut le patern de configuration suivant :


<pre><code>Gui:   
    General:  
        Nom: "&3Particules"  
        Fond:   
            Style:  
                Ligne1: "@@-@@@-@@"  
                Ligne2: "@---@---@"  
                Ligne3: "@@-@@@-@@"  
                Ligne4: "@@-@@@-@@"  
                Ligne5: "@---@---@"  
                Ligne6: "@@-@@@-@@"  
        Remplissage:  
            Item1:  
                Symbole: "@"  
                Item: red stained glass pane  
                Name: "&6Choisissez vos particules."  
                Lore: "&7Choisissez vos particules."  
            Item2:  
                Symbole: "-"  
                Item: white stained glass pane  
                Name: "&6Choisissez vos particules."  
                Lore: "&7Choisissez vos particules."</code></pre>

        

# II) Rajouter un item

La deuxième action a faire est de rajouter un item dans le gui pour cela recopier le patern suivant:  

<pre><code>[Nom]:  
    Symbole: ""  
    Item: Item  
    Name: "Nom de l'item"  
    Lore: "Lore de l'item"</code></pre>

* Remplacez [Nom] par un ID (il n'a pas d'importance vous pouvez tout mettre du moment qu'il n'a pas été mis avant).
* Dans symbole mettez ce que vous voulez (par exemple "#" ou "^") et rappelez-vous en.
* Remplacez "nom de l'item" par le nom qui sera affiché dans le gui.
* Remplacez "Lore de l'item" par la description qui sera affiché dans le gui. 

Ensuite vous devez modifier  le style de chaque ligne en rajoutant vos symboles qui seront remplacé par les items configurés dans l'étape précédente dans le code: 

<pre><code>Style:  
                Ligne1: "@@-@@@-@@"  
                Ligne2: "@---@---@"  
                Ligne3: "@@-@@@-@@"  
                Ligne4: "@@-@@@-@@"  
                Ligne5: "@---@---@"  
                Ligne6: "@@-@@@-@@"</code></pre>

# III) Confirmer cette configuration

Pour confirmer votre configuration vous devez effectuer la commande "/sk reload HubUtility" ou la commande "/HubUtility config reload" 

# IV) Exemple

Dans cet exemple nous allons modifier le contour avec 3 items que nous allons alterné.

Donc tout d'abord nous rajoutons un item avec le code: 

<pre><code>[Nom]:  
    Symbole: "*"  
    Item: green stained glass pane 
    Name: "&6Particules"  
    Lore: "&7Choisissez vos particules"</code></pre>

Il aura donc pour symbole "*", pour item une vitre verte, pour nom "&6Particules" et pour description "&7Choisissez vos particules".

Maintenant nous modifions le style en utilisant l'item précédent:

<pre><code>Style:  
                Ligne1: "@*-@*-@*-"  
                Ligne2: "*-@*-@*-@"  
                Ligne3: "-@*-@*-@*"  
                Ligne4: "@*-@*-@*-"  
                Ligne5: "*-@*-@*-@"  
                Ligne6: "-@*-@*-@*"</code></pre>

Et voilà vous obtenez un GUI tout beau tout neuf.