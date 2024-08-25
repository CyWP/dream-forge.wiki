Controling or "guiding" displacement generations is done with the help of control images, which are generated in various ways. Technically, any image can be used, and its nature will be reflected in the resulting generation.

## UV Images

*Note: Even if they seem present, UV images from previous sessions need to be generated anew unlesws they were manually saved.*

UV images are the most important aspect  of generation control as they ensure a certain flow between generations and user-defined displacement surfaces.

Selected surfaces in orange translate to the UV image below.
![](assets/gencontrol/bottom.png) ![](assets/gencontrol/top.png)
![](assets/gencontrol/uvimg_raw.png)  

UV images can be generated manually using the **Create UV Image** button in the N-Panel's Mesh section, or are otherwise automatically generated when the source for Control is set to **Auto**.

The result will follow a similar flow to its control image, which tends to translate to good flow with the mesh itself:
![](assets/gencontrol/uvimg_gen.png) ![](assets/gencontrol/shoe.png)

## Editing UV Images

UV images, once generated, are saved as internal Blender images and can be saved on a computer to be edited in another software, or can be directly edited in the **Texture Paint** workspace. This permits greater control over flow of genweration.