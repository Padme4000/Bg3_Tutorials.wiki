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

So first and foremost when creating a .pak to replace heads and/or textures you want to copy the merged of the head you're editing. 

Public\Shared\Content\Assets\Characters\Race You're editing\Heads\Head You're Editing

or for strong types and dragonborn

`Public\SharedDev\Content\Assets\Characters\Race You're editing\Heads\Head You're Editing`

When creating a .pak you want to copy that head merged you're editing and make the same folder structure to that file in your workspace folder. 

Then for the textures and mesh you can copy the same folder structure as the game or make a custom one. Main thing is that the merged file of the head has the patch changed to your new path

For example using one of my own mods for the structure:

My meshes and textures go here `EA_Gale_Head\Generated\Public\GalePatch6\P4_Gale`

EA_Gale_Head is what we call the workspace folder. The very first folder that has all the things we are editing in.

EA_Gale_Head\Public\GalePatch6\Content\Assets\Characters\Humans\Heads\[PAK]_HUM_M_Head_Gale\_merged.lsf

So if editing a texture I want to go all the way down to the texture bank section. If all I am editing is the textures then this is the only section I need in my modded _merged.lsf 

using this section as an example
Image
Generated/Public/Shared/Assets/Characters/_Models/Humans/HUM_M_NKD/HUM_M_Gale/Resources/HUM_M_NKD_Body_Gale_CLEA.DDS

we'd then just update this line to the path in our workspace folder so

EA_Gale_Head/Generated/Public/GalePatch6/P4_Gale/HUM_M_NKD_Body_Gale_CLEA.DDS

repeat for all the textures you are editing.

once finished either manually convert your .lsx to .lsf or let modders multitool to do the conversion for you when you pack by naming the file extension .lsf.lsx

do the same for any head mesh replacements as well

do not touch the UUID's in the <attribute id="ID" type="FixedString" value=" sections keep those as they arae if you are just replacing 
making sure to change any \ to /

Public\Shared\Content\Assets\Characters\Character Editor Presets

Public\Shared\Content\Assets\Characters\Character Editor Presets\Origin Presets

Public\Shared\Content\Assets\Characters\Character Editor Presets\Origin Presets\CharacterName

so all these have merged.lsf files that have hair/eye colour values for NPC's and Companions
best thing to check if an edit is working is make the value an extreme
My mini tool tools section has a colour converter for Hex to the games sRGB 0 - 1.0 values https://www.nexusmods.com/baldursgate3/mods/502 found here. Thinking of making it a separate exe on the page too just for ease of use.
for these values never have any , in between the numbers
Image
hair colours include eyebrow, beard, body hair and them all.

for changing a characters hair. to avoid wrong skeleton behaviours and maybe conflicting with other mods that may add NPC hairs for Tav

edit the character visuals the character appears in.

can be found in any of these:

Public\Shared\Content\[PAK]_CharacterVisuals\ _merged.lsf
Public\SharedDev\Content\[PAK]_CharacterVisuals\ _merged.lsf
Public\Gustav\Content\[PAK]_CharacterVisuals\ _merged.lsf
Public\GustavDev\Content\[PAK]_CharacterVisuals\ _merged.lsf


some characters do go by different names rather than directly their name. for example Minthara in charactervisuals goes by DrowCommander

but once you find them copy their section into your mods folder. Path can be Public/Yoursharedfolder/Content/[PAK]_CharacterVisuals/_merged.lsf even if the entry is in the Gustav section.

then find the <node id="RealMaterialOverrides" /> section of that whole section you just copied over.
Image
in this section you replace the VisualResource ID with the ID of the thing you want to change it to.
if I use modders multi tool index search to find this hair VisualResource ID I can see it is the HAIR_HUM_M_Gale so I would then find the ID of the Hair I want to replace it with and paste that over the VisualResource ID in the charactervisuals merged
Image

Make sure textures and meshes have uppercase extensions

so .DDS not .dds
.GR2 not .gr2