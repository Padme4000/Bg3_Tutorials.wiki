So one of the main places where NPC's have their hair, skin, eyes and colours all defined is in the CharacterVisuals

Location of CharacterVisuals in the game files.

Public\Shared\Content\[PAK]_CharacterVisuals\ _merged.lsf
Public\SharedDev\Content\[PAK]_CharacterVisuals\ _merged.lsf
Public\Gustav\Content\[PAK]_CharacterVisuals\ _merged.lsf
Public\GustavDev\Content\[PAK]_CharacterVisuals\ _merged.lsf

Characters will be split across these files and some like Companions across multiple. 

So first what we want to do if it isn't already is convert those files to .lsx so we can open them with our editing program.

Either by using Decompress with Modders Multi-Tool when setting that up, as it now deletes the original file when converting to save space. As you really don't need both the original .lsf and the converted .lsf.lsx when using those files to create your mods.

Why .lsf.lsx? It's the format Modders Multi-tool uses so when you convert your mod into a .pak via the tool it auto converts that.lsf.lsx into .lsf for the game to read. But having it as .lsf.lsx when editing means we can read it in our chosen program.

