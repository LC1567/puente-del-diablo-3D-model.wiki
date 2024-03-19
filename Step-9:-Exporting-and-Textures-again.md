# Step 9: Exporting and Textures again

Still left is the task of exporting and uploading the 3d model so that it can be viewed and explored online. For that sketchfab seems like a good solution, but requires file types like obj or fbx. 
I tried exporting to fbx and then opened that file in cinema4d and arrgh. No textures. 

![grafik](https://github.com/LC1567/puente-del-diablo-3D-model/assets/161329490/46b02c99-5a44-4633-a188-fdd0d5006def)

I experimented for hours. First mistake was that the object tags were missing in the 3d object, so I fixed those and added a polygon selection and activated materials in the viewport settings. Ok. In viewport it seems to work.

![grafik](https://github.com/LC1567/puente-del-diablo-3D-model/assets/161329490/72fb4c26-80e6-48cd-bda8-6fdf21fc33ad)

Export again, still no textures. Export in obj. still no textures.
Do more online research -> ahh maybe I need to **_bake _**texture? 
Ok tried that. C4d does **something for 5 Minutes with no status bar or anything**, I thought it crashed. 
Then it spits this thing out:

![grafik](https://github.com/LC1567/puente-del-diablo-3D-model/assets/161329490/fcc6bbda-a0c6-41c0-9d44-389a0e5dcdfb)

No idea what this is nor if I actually need this. Anyways, export again. No texture. 
I have wasted hours at this point and couldn’t even find a comprehensible guide how to do textures correctly. What I did, was that I simply chose a standard material from c4d and drag-dropped it onto the object. Where the hell did I go wrong?
According to this video you need to use UV mapping? 
https://www.youtube.com/watch?v=FqzGrHi7nN4
ok found the UVedit mode. This is what I see:

![grafik](https://github.com/LC1567/puente-del-diablo-3D-model/assets/161329490/499c1bea-b712-483b-8e3d-53fb6a9b90d3)

I have no idea what this is, how to use it and it looks completely different from the video. This is getting worse with every step I try. In the UV Manager in the bottom there are dozens of options and just trying them out doesn’t make it any clearer. 
Then I found this video:
https://www.youtube.com/watch?v=hbY0WUwqXt4
apparently obj exports are notoriously problematic in C4d and the main issue are missing file paths in the .mtl file… great. In the video they start editing the mtl and adding the texture paths. But my texture is a material that was already in cinema4d, so it was never in the tex folder to begin with. How do I copy a Material/texture (what even is the difference??) from the program library to a custom folder?
Whatever. 

I will try the video’s approach. 


Import random limestone texture I found online (attribution required):
https://www.freepik.com/free-photo/rough-beige-stucco-surface_1038543.htm#query=limestone%20texture&position=14&from_view=keyword&track=ais&uuid=47219718-606b-40f8-bd21-dc1336c4c699

it’s not as orangy like in the photos, but the newer blocks that seem to stem from restoration efforts look rather sandy anyways and at this point I’d take anything that bloody works. So I copied it to the tex folder.
Export again. This time obj with “consolidate textures” and sure enough 2 files appeared. 1st obj, 2nd mtl. And just like in the video, the mtl did not include file paths. But for testing I opened the obj as is in c4d and lord be praised, it comes textured. Then I uploaded both obj and mtl together in sketchfab and somehow it just works right away.

![grafik](https://github.com/LC1567/puente-del-diablo-3D-model/assets/161329490/3b4a3aaa-5d56-4ad3-a82f-09821c52b56b)

This was the most nerve wrecking part of the project. And suddenly it just worked. 
Here is the link: 
https://skfb.ly/oSqrY
looks great! Except…

![grafik](https://github.com/LC1567/puente-del-diablo-3D-model/assets/161329490/39672535-d3ee-4409-9f77-f7b94d500403)
## HOLES!!! 
In cinema4d those weren’t there. Where do they come from?

![grafik](https://github.com/LC1567/puente-del-diablo-3D-model/assets/161329490/c8b9f3d3-9f91-4c10-8531-755043ac3454)

In my obj file in c4d there is clearly no hole…. Solution attempt: delete this specific surface everywhere and re-bridge the missing polygon. Spoiler: it didn’t fix it. I guess I have to recreate the cube… and that’s why I did. I created the cube new and repeated the baking and exporting steps. 

# Here is the final product:
https://skfb.ly/oSqIK