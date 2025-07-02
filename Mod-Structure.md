Aurora mods are simply folders/zip archives in the `mods` directory with a specific structure.

## Asset Replacement
The root directory of a mod contains folders for each type of asset to replace.
The current supported file types are:
* `credits` - The end game credits
* `levels` - Level listings
* `localization` - Localization strings (Localization collisions are merged, not replaced)
* `textures` - All textures, excluding cube maps

## Direct Replacement
The `direct` folder contains files to directly copy into Thumper's `cache` directory.

## Patching
Certain asset types support patching as opposed to replacing. The sample rules above apply except they go into the `patch` directory.
The following assets types support patching.
* `levels`
* `credits`
* `localization` (Implicit)

## Applying Mods
Files generally will always *replace* assets with some exceptions. Aurora will iterate over each enabled mod and apply file replacements. This may include textures, meshes, direct files, etc.

Once all mods are iterated for replacement, mods are then iterated to invoke their patches. Patches are a non destructive way to modify assets in a more specific way. Useful for situations where you cannot fully replace an asset.

Once this process is completed for all mods, aurora will proceed to build the entire `cache` directory for Thumper. This process may change hundreds of files, if not more.
