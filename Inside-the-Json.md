This page will tackle all the vaules in the json

### The Normals

baseCharacter: What the game will normally use if a song doesn't require a variant, literally just name it the json file name. 
 
aliases (Array): Add character names for the mod to detect

nameTagPath: The image used in the selector, usually located in images/charSelect

songVariationName: The end signature from the vocals

reSize (automatically true): If the companion should resize to the main player. 

<img width="152" height="74" alt="image" src="https://github.com/user-attachments/assets/de8aca39-c44b-4d9a-a5d4-e7e017fd341e" />

freeplayId: The name of the json in data/players

skipDance: Makes the companion skip the dance, for mods that handle the dancing themselves. Enable this if the idle animation seems jittery.

playerFileReplacement: Tries to detect the directory here instead

defaultVocalVolume (Float): How loud the companions vocals will be

noteStyle: The notestyle ONLY the companion will have.

### Icons!

normal: the icon the character will normally use

hasPixel: Can be used as a bool to dictate if the companion also has a icon called (normal)-pixel for pixel stages. You can also use it has a string if the pixel icon has a more unique name.

FlipX: If the icon should be flipped or not (automatically true)

FlipPixelX: If the pixel icon should be flipped or not (automatically true)

muti(Float): In Pixel Stages, the muti will be multiplied with the icon. Set this to 1 if the pixel icon suddenly becomes big.

(icons) songsInOrder: The songs for the icon variants below

uniqueIconsInOrder: The icon variants for the songs above

Make sure these are in order with eachother

### Offsets

The normal X and Y is the base that your companion you will be using, while the others add/subtract from the base X/Y

You can guess what they do based off their names.

### End

That's It

Now you should have your character working perfectly!

<img width="182" height="73" alt="image" src="https://github.com/user-attachments/assets/b95ca98a-6529-43fb-8f1c-cad0969c9890" />

<img width="351" height="217" alt="image" src="https://github.com/user-attachments/assets/eec5f783-cee9-4066-a93e-38b439cb8b2a" />

