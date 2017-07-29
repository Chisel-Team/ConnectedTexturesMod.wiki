Welcome to the ConnectedTexturesMod wiki!

# Information

ConnectedTexturesMod (CTM) is an overhaul of Chisel's fancy model system. It moves away from the `.cf` and `.ctx` file formats, however that API will remain functional in Chisel for the time being. The focus of this mod is to allow all of the rendering information to be put into the texture metadata (`.mcmeta`) file. However, more advanced things require edits to the actual model `.json` file.

There isn't much to explain, so all of the information will be on this one page for now.

## Additional Metadata structure

[See Vanilla's tag structure for Metadata files](http://minecraft.gamepedia.com/Resource_pack#Textures). We use the same metadata file and everything you do in there should be fully compatible with CTM, including animations.

We add some extra parsing to read additional data in Vanilla's tag structure. Below see the `JSON` tree.

	The root tag
	└─ ctm : Contains data for CTM to use.
	   ├─ ctm_version : Set this to 1. Just version checking.
	   ├─ proxy : A texture to use instead of this one. Used for resourcepacks/mods that want to use an entirely different texture when CTM is present. 
	   │	      If this is defined, nothing else (aside from ctm_version) can be defined.
	   ├─ type : Sets the render type. See below for a list of possible render types.
	   ├─ layer : Sets rendering layer for texture. Can be: SOLID, CUTOUT, CUTOUT_MIPPED, or TRANSLUCENT.
	   ├─ textures : This is for extra textures needed by the render type. 
	   │  └─ An array of extra textures used.
	   └─ extra : Used for any additional information the render, or specific render type, may require.
	      └─ light : Fullbright. Can be either an integer or tag compound. From 0 to 15 if integer.
	         │  See below for options if tag compound.
	         ├─ block : Ranged from 0 to 15. Applies artificial lighting. (Light from torches, glowstone, etc)
	         └─ sky : Ranged from 0 to 15. Applies daylighting. (Light as if sun-lit in the Day cycle)

### Example file - filled with defaults

	{
	  "ctm": {
	    "ctm_version": 1,
	    "type": "NORMAL",
	    "layer": "SOLID",
	    "textures": [],
	    "extra": {
	      "light": 0,
	    }
	  }
	}

Another example file:

	{
	  "ctm": {
	    "ctm_version": 1,
	    "type": "NORMAL",
	    "layer": "SOLID",
	    "textures": [],
	    "extra": {
	      "light": {
	        "block": 0,
	        "sky": 0
	      },
	    }
	  }
	}

## Render Types

A render type is a definition of what advanced texture logic to apply to a texture. Mods can register their own render types. Below is a list of the render types CTM provides by default. [Here is the directory that they are located at in CTM](https://github.com/Chisel-Team/ConnectedTexturesMod/blob/1.12/dev/src/main/java/team/chisel/ctm/client/texture/type).

* `NORMAL`: Default. Plain texture without any special logic. This is assumed if `type` is not defined in the metadata file. Doesn't use anything in the `textures` array.
* `CTM`: Connective Textures Map. Regular Connected Textures logic. Uses the first texture in the `textures` array as its CTM complement.
* `CTMH`: Horizontal-only CTM. Doesn't use anything in the `textures` array.
* `CTMV`: Vertical-only CTM. Doesn't use anything in the `textures` array.
* `R`: Randomized textures. Declare the `size` in the `extra` compound to define the diameter of the texture. Doesn't use anything in the `textures` array.
* `V`: A multiblock texture. Declare the `size` in the `extra` compound to define the diameter of the texture. Doesn't use anything in the `textures` array.
* `EDGES`: A special case of CTM, to be used when a block "changes" based on its surroundings. Requries two extra textures in the `textures` array; a 2x2 of textures forming a CTM map, and one extra texture for a fully obscured face (1x1 array of textures).
* `EDGES_FULL`: For the same use as `EDGES`, however it uses a full block texture for each variant. This can be used for more gradual transition, but is a bit more limited in the number of combinations that can be displayed. Requires one extra texture in the `textures` array.

### Additional Chisel Render Types

[Here's a few more texture types that Chisel registers](https://github.com/Chisel-Team/Chisel/tree/1.10/dev/src/main/java/team/chisel/client/render/type).

* `AR`: Stands for Alternating Random. Uses a 2x2 of textures, in a checkerboard. The checkerboard alternates between odds and evens. Numbers between 0 and 3 are decided on the spot.
* `SCTM`: Simple Connective Texture Map. Uses a 2x2 of textures, in a simplistic CTM formation. Imitates the connection logic for AE Controllers.