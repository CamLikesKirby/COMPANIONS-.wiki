This page will tackle all the vaules in the json

### The Normals

baseCharacter: What the game will normally use if a song doesn't require a variant, literally just name it the json file name. 

nameTagPath: The image used in the selector, usually located in images/charSelect

songVariationName: The end signature from the vocals

<img width="152" height="74" alt="image" src="https://github.com/user-attachments/assets/de8aca39-c44b-4d9a-a5d4-e7e017fd341e" />

freeplayId: The name of the json in data/players

specificPlayerName: fill this if the player json isn't named the same as the baseCharacter vaule

baseGameAndModFile: Makes it so that it checks the main player json or the mod player json to see if the mod is active or not

skipDance: Makes the companion skip the dance, for mods that handle the dancing themselves. Enable this is the idle animation seems jittery.

modFolder: (I actually don't know if this needed but if the companion doesn't show up, put the mod folder name of the mod here)

playerFileReplacement: Tries to detect the directory here instead

playableVerifiactionCheck: (Ok this one could get removed since it does nothing looking at the existing json and code)

isFNF2: Prevents the companion from disappearing when they have a main player that has a similar name to them.

compatibleSongs: String Array, the songs that are not in this script will be grayed out. (Though its only visual)

hideWhenPlayer: String Array, If one of the characters in the array the companion will not show up. (doesn't really work properly yet)

### Time for the variants array!

songsInOrder: The songs for the variants below

variantsInOrder: The variants for the songs above

Make sure these are in order with eachother

### Icons!

normal: the icon the character will normally use
hasPixel: Can be used as a bool to dictate if the companion also has a icon called (normal)-pixel for pixel stages. You can also use it has a string if the pixel icon has a more unique name.

(icons) songsInOrder: The songs for the icon variants below

uniqueIconsInOrder: The icon variants for the songs above

Make sure these are in order with eachother

### Offsets

The normal X and Y is the base that your companion you will be using, while the others add/subtract from the base X/Y

You can guess what they do based off their names so we can go to the last values

stagesInOrder: The stages for the X and Y values below.

xys: Float Array, the Xs and Ys for the stages above.


### End

That's It

Now you should have your character working perfectly!

<img width="182" height="73" alt="image" src="https://github.com/user-attachments/assets/b95ca98a-6529-43fb-8f1c-cad0969c9890" />

<img width="351" height="217" alt="image" src="https://github.com/user-attachments/assets/eec5f783-cee9-4066-a93e-38b439cb8b2a" />

