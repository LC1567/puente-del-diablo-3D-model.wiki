# Modelling the Center Gallery

![grafik](https://github.com/LC1567/puente-del-diablo-3D-model/assets/161329490/5ed1915e-629e-4973-8049-134f022f8f8d)

I call the blue part center gallery and the lower part is the bottom gallery. The pillar created in the last step was adjusted in width.
Thanks to that an the remarks in the text, I understand the alternation of the ashlar layers. If one layer, seen frontally has only two blocks, the next one above will have three. Same on the sides. This prevents continuous vertical gaps. On the photos we can easily see, that albeit the layer height is uniform, the block width is pretty random. So I just used the tool ‘plane cut’ to slice the surface polygons of the boxes randomly, by hand. This menu can be be opened by a right clicke. There I also found the function ‘inner extrude’. This slices surfaces inside and creates a look similar to a painting frame, or inversely, a bossage. With multiple surfaces selected simultaneously, this was very efficiently done (screenshot below). The dimensions were pure guesses but still look quite convincing. I varied the offset of the bossage top surface from cube to cube so they don’t look too similar, just like in real life.

![grafik](https://github.com/LC1567/puente-del-diablo-3D-model/assets/161329490/1c1ed9b0-e6ee-440b-85ff-8fddc5169ded)

![grafik](https://github.com/LC1567/puente-del-diablo-3D-model/assets/161329490/26ba45b2-04e4-4907-9874-34410bee484a)

For the arches I decided to create two cyclinders with the correct number of segments (40 for the whole circle, 10 for each quarter) and an estimated radius by laying it over the plan (or at least I thought that was the correct number.)
With a Bool object, the inner cylinder subtracted from the outer cylinder and created a tube. This tube only needed to be cut and the surfaces adjusted to better meet the blocks as they appear on the plans and in photos. At this point I should have paid more attention to the available literature, because that number is not correct, at least of the top gallery.

![grafik](https://github.com/LC1567/puente-del-diablo-3D-model/assets/161329490/ca93241b-06e3-4b59-b6b8-cbf619e3d414)

