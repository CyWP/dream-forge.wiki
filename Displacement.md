Dream Forge uses UV data and user data to generate geometry-aware images for displacement onto a mesh.

# Input

## Model
For displacement, Displace should be selected in the top bar, and the selected model should be **stabilityai/stable-diffusion-2-depth**. For installing models, refer to [setup instructions](https://github.com/carson-katri/dream-textures/wiki/Setup).
![](assets/displacement/interface_models.png)

##  Prompt
The top dropdown includes different presets for enhancing your prompt. For displacement, you will want to use either **Displacement** or **Custom**.
Prompts, which dictate generated displacement, are entered in the subject entry. A negative prompt is optional.
![](assets/displacement/interface_prompt.png)

## Mesh
* Vertex Group: specifies the vertices which will be affected by the displacement generation. By default, all vertices are affected.
* UV Map: Specifies which UV map will be used for mapping the projection. **Auto Unwrap** and **Smart Island Project** are offered as defaults which automatically create a UV map from the selected vertex group.
* Create UV Image: Refer to [Generation Control](https://github.com/CyWP/dream-forge/wiki/Generation_Control).
* Auto Edge Smoothing: This option lets you smooth the weights of the edge vertices of the active vertex group, with the distance indicating vertex distance from the edge of the vertex group. This should generally be enabled for a more seamless and skin-like result. Distance is more linked to the density of a mesh than physical distance.
* Strength: Displacement distance modifier.
* Midlevel: Defines if the displacement goes inwards our outwards.
![](assets/displacement/interface_mesh.png)

## Control
Control dictates what type of image input will direct the image generation that  translates to displacement. There are currently 5 options:
* Auto: A UV image (refer to [Generation Control](https://github.com/CyWP/dream-forge/wiki/Generation_Control)) will be automatically created from active vertex group and UV map inputs, and used as a control image for generation.
* External: Choose an image on your computer by specifying the filepath.
* Internal: Choose an image already loaded in Blender, including images created using **Create UV Image**, which can also be edited in the texture painting editor (refer to [Generation Control](https://github.com/CyWP/dream-forge/wiki/Generation_Control)).
* Texture: Load a texture's image.
* None: no control image, will simply generate an image from the given prompt.
There is also the possibility to use controlnets, which require compatible generator models. To do so, refer to [Setup](https://github.com/carson-katri/dream-textures/wiki/Setup).
![](assets/displacement/interface_control.png)

# Displace
Once a mesh is selected, models are loaded and valid input is provided, clicking the **Displace using Dream Textures** button will start. In the modifiers panel, a renamed displacement modifier will appear, with settings corresponding to input.
![](assets/displacement/modifier.png)

# Edit
Once there is an applied generation onto the selected mesh, an edit tab will appear, which lets the user edit the displacement's strength and midlevel, as well as update the smoothing distance. The dropdown at the top lets the user choose which displacement to modify.
![](assets/displacement/interface_edit.png)
For the **Apply Viewer Node** and **Bake and Apply Material** options, refer to [Compositor](https://github.com/CyWP/dream-forge/wiki/Compositing) and [Material Baking](https://github.com/CyWP/dream-forge/wiki/Baking).

Iteration and finetuning should lead you towards results you enjoy.
![](assets/displacement/shoe.png)