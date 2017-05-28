Welcome to the ConnectedTexturesMod wiki!

# Information

This is a re-haul of the parsing of the fancy model system we have in Chisel. We're moving away from the `.cf` and `.ctx` file formats, but you are still able to use them. However, the focus of this re-haul is to move away from `.cf` and `.ctx` file formats and put all of the CTM information into the `.mcmeta`/texture's metadata file. You still may create an override model in the model`.json` file.

There isn't much to explained, so all of the information will be on this one page for now.

## Additional Metadata structure

[See Vanilla's tag structure for Metadata files](http://minecraft.gamepedia.com/Resource_pack#Textures). We use the same metadata file and everything you do in there should be fully compatible with CTM, including animations.

We add some extra parsing to read additional data in Vanilla's tag structure. Below see the `JSON` tree.

	The root tag
	└─ ctm : Contains data for CTM to use.
	   ├─ ctm_version : Set this to 1. Just version checking.
	   ├─ type : Sets the texture type. See below for a list of texturetypes we add.
	   ├─ layer : Sets rendering layer for texture. Can be: SOLID, CUTOUT, TRANSLUCENT, CUTOUT_MIPPED.
	   ├─ textures : This is an extra textures needed by the texturetype. 
	   │  └─ An array of extra textures used. 
	   ├─ info : Additional information used by a texturetype.
	   └─ extra : ???
	      └─ light : Fullbright. Can be either an integer or tag compound. From 0 to 15 if integer.
	         │  See below for options if tag compound.
	         ├─ block : Ranged from 0 to 15. Applies artificial lighting. (Light from torches, glowstone, etc)
	         └─ sky : Ranged from 0 to 15. Applies daylighting. (Light as if sun-lit in the Day cycle)

### Example - Skeleton filled with defaults

	{
	  "ctm": {
	    "ctm_version": 1,
	    "type": "NORMAL",
	    "layer": "SOLID",
	    "textures": [],
	    "info": {},
	    "extra": {
	      "light": 0,
	    }
	  }
	}

Another default skeleton:

	{
	  "ctm": {
	    "ctm_version": 1,
	    "type": "NORMAL",
	    "layer": "SOLID",
	    "textures": [],
	    "info": {},
	    "extra": {
	      "light": {
	        "block": 0,
	        "sky": 0
	      },
	    }
	  }
	}

## Texturetypes

A texturetype is a definition of what advanced texture logic to apply to a texture. Anyone can register their own Texturetype. Below is a list of the texturetypes that we provide on the house. [Here is the directory that they are located at in CTM](https://github.com/Chisel-Team/ConnectedTexturesMod/tree/master/src/main/java/team/chisel/ctm/client/texture/type).

* `normal`: Default. Plain texture without any special logic. This is assumed if `type` is not defined in the metadata file. Doesn't use anything in the `textures` array.
* `ctm`: Connective Textures Map. Regular Connected Textures logic. Uses the first texture in the `textures` array as its CTM complement.
* `ctmh`: Horizontal-only CTM. Doesn't use anything in the `textures` array.
* `ctmv`: Vertical-only CTM. Doesn't use anything in the `textures` array.
* `r`: Randomized textures. Declare the `size` in the `info` compound to define the diameter of the texture. Doesn't use anything in the `textures` array.
* `v`: A multiblock texture. Declare the `size` in the `info` compound to define the diameter of the texture. Doesn't use anything in the `textures` array.

### Additional Chisel texturetypes

[Here's a few more texturetypes that Chisel registers](https://github.com/Chisel-Team/Chisel/tree/1.10/dev/src/main/java/team/chisel/client/render/type).

* `ar`: Stands for Alternating Random. Uses a 2x2 of textures, in a checkerboard. The checkerboard alternates between odds and evens. Numbers between 0 and 3 are decided on the spot.
* `sctm`: Simple Connective Texture Map. Uses a 2x2 of textures, in a simplistic CTM formation. Imitates the connection logic for AE Controllers.