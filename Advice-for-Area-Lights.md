It can be cumbersome to render area lights using Blender, Collada, and RenderToolbox3.  For example, if you create an area light in Blender, export your scene to Collada, and render it using RenderToolbox3, the area light will show up as a point light.

But you _can_ render arbitrary area lights using RenderToolbox3.  This page gives some advice about how.

### The Problem
There are few reasons why it's hard to work with area lights:
 - As of Collada 1.5, Collada does not have native support for area lights (see [Collada 1.5 schema](http://www.khronos.org/files/collada_schema_1_5).  Also see [Collada 1.4 schema reference card](http://www.khronos.org/files/collada_reference_card_1_4.pdf), which is similar and easier to read).  
 - As of Blender 2.6, area lights can only have square or rectangular planar shapes (see [Blender docs](http://wiki.blender.org/index.php/Doc:2.6/Manual/Lighting/Lamps/Area)).  But renderers like PBRT and Mitsuba can render area lights with arbitrary 3D shapes.
 - As of Blender 2.6, Blender's Collada exporter down-converts area lights to point lights, and stores the area-light-related data inside custom `<extra>` elements.

RenderToolbox3 does't support `<extra>` elements because this would introduce a dependency on Blender, as opposed to the Collada standard itself. Also, even if RenderToolbox3 did support Blender's `<extra>` elements, it could not control whether a particular renderer, like Mitsuba, supports `<extra>` elements.

In short, Blender and Collada don't support area lights in a way that's general, or that can take full advantage of renderers like PBRT and Mitsuba.

### One Solution
Once solution is to model area lights as a regular mesh objects.  Mesh objects survive the Collada export process, and contain all the shape, position, and orientation data needed for area lights.  Then in the RenderToolbox3 mappings file, you can _bless_ chosen mesh objects as area lights, specify their illuminant spectra, and let PBRT or Mitsuba render them in full area light splendor.

The [[Dragon]] example scene provides an example of this solution.  The Dragon parent scene specifies a square mesh object called `LightX` and a disk mesh object called `LightY`, as shown in this Blender screenshot:

[[http://rendertoolbox3.github.io/RenderToolbox3/ExampleScenes/Dragon/Dragon-area-light.png]]

Mesh objects in Blender are made of two parts: the mesh object itself, and an underlying mesh _data_ object.  These can have different names.  In the screenshot above, they have been renamed by the user to have the same name.  For example, the selected mesh object `LightY` has an underlying mesh data object also named `LightY`.  Renaming objects like this makes it easier to match up a mesh object with its underlying mesh data object after you export your scene from Blender.

In the mappings file, when blessing a mesh object as an area light, you must use the name of the underlying mesh data object, plus the suffix `-mesh`.  This suffix comes from Blender's Collada export process.  So to bless the mesh object `LightY`, you would take the name of the underlying mesh data object, also `LightY`, and add the suffix to get `LightY-mesh`.

In `DragonMappings.txt`, `LightX` and `LightY` are both blessed as area lights and given illuminant spectra:
```
Generic {
    % make area lights with daylight spectrum
    LightX-mesh:light:area
    LightX-mesh:intensity.spectrum = D65.spd
    LightY-mesh:light:area
    LightY-mesh:intensity.spectrum = D65.spd
}
```

Finally, these generic mappings are converted to renderer-native mappings for Mitsuba or PBRT.  This conversion is performed in the ApplyMappings and ImportCollada function of each renderer. 

The final results is a dragon with nice, soft area lighting:

[[http://rendertoolbox3.github.io/RenderToolbox3/ExampleScenes/Dragon/Dragon%20%28Mitsuba%29.png]]

**Note**: in this example, both area lights are planar.  But they could have been arbitrary 3D meshes because PBRT and Mitsuba can treat any shape as an area light.

### A Possible Alternative
An alternative approach could have been to model area lights in Blender, let them get exported to Collada as point lights, then bless them with geometry in the mappings file.  This would be similar to the solution above.  The above solution turns out to be easier for a couple of reasons:
 - Modeling a mesh gives you full control over object shape, position and orientation, and guarantees that this information will be preserved in the Collada export.  Modeling an area light would constrain an object to a planar shape.  Also, there's no guarantee that an area light will retain its orientation after Blender down-converts it to a point light (a point has no orientation).
 - It only takes two lines in the mappings file to bless a mesh as an area light and specify its illuminant spectrum.  Indeed, for multi-spectral rendering, it's likely that you would want to specify multi-spectral illumination for your light anyway.  So the blessing only adds one additional line.
In contrast, it might take many lines, or a completely new mechanism, to bless a point light with arbitrary geometry.