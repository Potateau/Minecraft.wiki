
***
Extract most recent Minecraft textures from most recent installed version from  
>...\AppData\Roaming\.minecraft\versions

Location for block textures:  
>...AppData\Roaming\.minecraft\resourcepacks\Potateau\assets\minecraft\textures\block

See https://shaderlabs.org/wiki/LabPBR_Material_Standard for standards.  
Adding a new normal map:  
    Get vanilla texture from Minecraft file  
    Open with GIMP  
    Add alpha channel by Right click layer>Add Alpha Channel  
    Remove color by using Colors>Saturation  
    Use Colors>Color to Alpha  
    Create Normal Map using Filters>Map>normalmap...  
        Settings  
        Filter: 3x3  
        Minimum Z: 0  
        Scale: 1.0  
        Height source: Alpha  
        Alpha Channel: Height  
        Conversion: none  
        DU/DV map: none  
        Contrast: 0 (greyed out)  
    Save as blockfilename_n.png  