# Format Info

Important file types:

- .mesh - Stores the model and armature. Used as Surface Mesh for hair strands
- .mdf2 - (Material Definition File) Contains materials that the hair strands file uses.
- .strands - Stores the hair strands.
- .sbd - Contains rigging and UV map data.

# Importing Hair Strands in blender
When you import hair strands, you should load Surface/Scalp mesh for it which is stored in same folder where you found hair strands. In case of beard, it might be just face mesh itself.

Once you imported mesh in blender, you can import your hair strands. This step is required for modifying hair strands, if you don't do that, addon wont be able to find surface mesh automatically and you will have to setup everything manually.

# Exporting Hair Strands in game

First of all you have to make sure that you have imported strands in blender using this addon. It creates a collection (with purple color) which contain bounding box and some width info for hair strands. Everything can be changed in collection custom properties.

When you creating your custom hair strands, make sure you using "CURVES" type. If you dont, you can always use convert function in blender.
![4](https://github.com/user-attachments/assets/ac900a2e-4bbe-4eeb-861e-aef8e784101d)

## Export properties
![5](https://github.com/user-attachments/assets/1bb908e9-69f3-46b7-b202-3b4e9b7cb550)

In export menu you will be able:
- Enable/Disable Hair Physics.
- Enable Random UV Map.
- Enable Auto Width
- Pick same hair strands for LODs if required.
- Change Width Settings
- Invert roots

### Invert roots
This flag was added in case if you making hair strands not from scratch. This will be helpful if your roots got inverted.

### Random UV Map
This flag was added in case if you creating new hair strands and it doesnt have UV map, use it if you aren't familiar with geometry nodes.
### Auto Width
By default hair strands doesnt have width settings (but they get imported). It was made for those who isnt familiar with geometry nodes and want to get one click width for hair.
### Hair Physics
This flag will create hair movement, it will react on wind and everything, but it wont work with long hair.
### Width Settings
There are 3 values: average, min and max. 
You can change them to get some interesting results in game like this:

![6](https://github.com/user-attachments/assets/a33a0701-b079-4407-9e98-82dd00d7ffbb)


# Random Hair Color
If you want to get some interesting results like this, you should use different .mdf2 files for hair strands. Enable random UV map if required.

![7](https://github.com/user-attachments/assets/fbdff013-f05d-4271-9850-15a250ac4aea)

