## Ingredients
Are created when a Pickupable script is applied to a game object. Ingredients can be picked up, placed and added into the cauldron. 

### Picking up/Dropping
Interactable object's will have colliders around them so when they collide with the player they will be add to a list of interactable objects for the player. When the the interaction key (currently E) is pressed the list is searched and the closest object that's in front of the player will be picked up. Pressing the interaction key again will then release the picked up object.

### Recipes and recipe book
A recipe is an array of 3 ingredients that can be made by dragging the 3 desired ingredients into the inspector. Similarly each recipe can be add to the recipe book by dragging the recipe into the inspector and adding it to the array.

### Cauldron
When an ingredient is dropped into the cauldron it will delete the game object and add it to the array for the recipe in progress and the amount of ingredients in the cauldron will be counted. When the counter gets to 3
* ingredients will be compared with all the recipes in the array recipe book
* The inside of the cauldron will change colour
* Distributer will be emptied and loaded with applicable attributes
* Recipe in progress will be cleared and counter reduced to 0
* Respawn the ingredients



