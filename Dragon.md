The Dragon recipe contains a detailed mesh model of a dragon, which was produced at [Stanford University](http://graphics.stanford.edu/data/3Dscanrep/) and made available at [MrBlueSummers.com](http://www.mrbluesummers.com/3572/downloads/stanford-dragon-model).

[[http://rendertoolbox3.github.io/RenderToolbox3/ExampleScenes/Dragon/Dragon%20%28PBRT%29.png]]

_Above, PBRT rendered the scene._

[[http://rendertoolbox3.github.io/RenderToolbox3/ExampleScenes/Dragon/Dragon%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the scene._

#### Description
The parent scene contains the dragon model placed in a cube-shaped box with a floor, ceiling, and 2 walls.  Two area lights illuminate the dragon from the left and right of the camera.

The dragon is manipulated to use a beige-looking reflectance.  The floor, ceiling, and walls are manipulated to use gray-looking reflectances.  The area lights are manipulated to use the CIE D65 "daylight" spectrum.

#### Rendering
The executive script `MakeDragon.m` produced the images above.  It is located at here:
```
(path-to-RenderToolbox3)/ExampleScenes/Dragon/MakeDragon.m
```

#### Color Checker Variant
DragonColorChecker is a variant of the Dragon recipe.  It produces a family of 24 renderer-native scene files and renderings, one with each of the [Color Checker](http://en.wikipedia.org/wiki/ColorChecker) colors applied to dragon's diffuse reflectance.  See [[DragonColorChecker Example Scene]].

The executive script `MakeDragonColorChecker.m` produced the variant images below.

[[http://rendertoolbox3.github.io/RenderToolbox3/ExampleScenes/Dragon/DragonColorChecker%20%28PBRT%29.png]]

_Above, PBRT rendered the scene._

[[http://rendertoolbox3.github.io/RenderToolbox3/ExampleScenes/Dragon/DragonColorChecker%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the scene._

#### Materials Variant
DragonMaterials is a variant of the Dragon recipe.  It produces a family of four renderer-native scene files and renderings, each with a different material for the dragon.  The materials are beige matte, blue plastic, silver metal, and clear glass.  Note that PBRT and Mitsuba materials are not all equivalent.  For example, "plastic" materials can have different specular highlights, and "glass" materials behave so differently that they must be rendered with different integrators, producing very different outputs.

The executive script `MakeDragonMaterials.m` produces the variant images below.

[[http://rendertoolbox3.github.io/RenderToolbox3/ExampleScenes/Dragon/DragonMaterials%20%28PBRT%29.png]]

_Above, PBRT rendered the scene._

[[http://rendertoolbox3.github.io/RenderToolbox3/ExampleScenes/Dragon/DragonMaterials%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the scene._

#### Graded Variant
DragonGraded is a variant of the Dragon recipe.  It renders family of six renderer-native scene files and renderings, each with a slightly different reflectance spectrum.  The reflectances are graded linearly between two blue-looking Color Checker spectra.

The executive script `MakeDragonGraded.m` produces the variant images below.

[[http://rendertoolbox3.github.io/RenderToolbox3/ExampleScenes/Dragon/DragonGraded/DragonGraded-1%20%28Mitsuba%29.png]]
[[http://rendertoolbox3.github.io/RenderToolbox3/ExampleScenes/Dragon/DragonGraded/DragonGraded-2%20%28Mitsuba%29.png]]
[[http://rendertoolbox3.github.io/RenderToolbox3/ExampleScenes/Dragon/DragonGraded/DragonGraded-3%20%28Mitsuba%29.png]]
[[http://rendertoolbox3.github.io/RenderToolbox3/ExampleScenes/Dragon/DragonGraded/DragonGraded-4%20%28Mitsuba%29.png]]
[[http://rendertoolbox3.github.io/RenderToolbox3/ExampleScenes/Dragon/DragonGraded/DragonGraded-5%20%28Mitsuba%29.png]]
[[http://rendertoolbox3.github.io/RenderToolbox3/ExampleScenes/Dragon/DragonGraded/DragonGraded-6%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered a graded series._