## Plan
_Assets intend to be added to the Unity file after being uploaded to GitHub. The highest priority of merging and updating the project is to ensure that the sprint objectives are achieved within the engine and that everyone receives access to those updates._

_Messages may be sent out as necessary requesting specific assets that may have been past due or are soon to be expected. If necessary, the appropriate team mates will be reached out to in order to better ensure that their assets behave as they intended to within the main project._

## Execution
_Various assets are collected through GitHub. GitHub will be checked Tuesdays, Thursdays, and Saturdays for incoming assets. Discord notifications that indicate when those assets have been completed are immensely appreciated and encouraged._

The following branches are reviewed regular and incorporated as soon as humanly possible:
* [Modeling](https://github.com/VRR-Production/TidyTrainers/tree/Modeling)
* [Programming](https://github.com/VRR-Production/TidyTrainers/tree/Programming)
* [UIDesign](https://github.com/VRR-Production/TidyTrainers/tree/UIDesign)
* [SoundFX](https://github.com/VRR-Production/TidyTrainers/tree/SoundFX)

_Engine-ready assets include models (fbx), textures (tga), sprites (png), prefabs (scripts and related content), audio (.mp3, .wav). The very first step after they've been downloaded from GitHub is to ensure they're organized in their appropriate locations in the project asset hierarchy. From there, each asset is handled differently according to their kind:_

### Models
_For models, this involves placing them in their appropriate location in the world space. It requires an understanding of how the user is intended to interact with the assets and where objects belong within the referenced environment._

### Textures
_For textures, this involves setting up materials in Unity and applying them to their appropriate models. First, Targa files are assigned to their appropriate designated variables -- albedo, normal, ambient occlusion, metallic. Second, they're applied to the necessary parts of their models._

### Sprites
_For sprites, this involves either (1) receiving individual or collections of sprites and applying them to their designated content, or (2) receiving prefabs with pre-set interface content and their sprites. It'll depend on the particular content for a given asset._

### Sound
_For sound, this involves either (1) receiving individual or collections of sounds and applying them to their designated content, or (2) receiving prefabs with pre-set audio behaviors and their sounds. It'll depend on the particular content for a given asset._

## Results & Sprint Deliverables
_The merged content will then be recorded in some fashion (.jpg, .gif, .mp4, etc) and shared through Discord Tuesdays and Saturdays. A deliverable package will be available at the end of every 2-week sprint. A parent folder will include the following:_
* a folder entitled TidyTrainers_PostProd_build##
* a folder entitled GameProduction_TidyTrainers_Data (required for .exe)
* a folder entitled Mono (required for .exe)
* an executable file called GameProduction_TidyTrainers.exe
* an executable file called UnityCrashHandler64.exe
* a dynamic link library file called UnityPlayer.dll (required for .exe)
* a folder entitled Screenshots (with 5+ images)
* a folder entitled Footage (with 1+ videos)

The Unity Project will be delivered separately.

## BUGS 
_Assets may occasionally conflict or misbehave with other assets they didn't account for or expect. Active issues are noted on the following page:_
> [Programming: Known Bugs & Fixes](https://github.com/VRR-Production/TidyTrainers/wiki/Programming:-Known-Bugs-&-Fixes)