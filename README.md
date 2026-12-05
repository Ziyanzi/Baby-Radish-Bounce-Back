# Radish Bounce Back

A game made for the Hack Club × AMD **Harvest** game jam, built in GDevelop.

The hero is a baby radish who climbs a tree, branch by branch, toward the tree house at the top. When it lands on the tree-house porch it is home for a moment, then the porch creaks and snaps, and the radish falls all the way down. It bounces back and climbs again on a new pattern of branches, a little harder each time. Bouncing back is the whole idea.

## Play

- `radish-bounce-back-web.zip` is the playable HTML5 build. Unzip it and open `index.html` (at the zip root) through a local web server, or play it on [itch.io](https://zizi203.itch.io/radish-bounce-back).
- `radish-bounce-back-source.zip` is the GDevelop project. Unzip it and open `game.json` in GDevelop (desktop or web editor); the `assets` folder must stay next to it.

## Controls

- A / D, or the on-screen buttons on a touch screen, to move. The radish bounces by itself.
- P or Esc to pause (Resume, How to play, Menu).
- M, or the leaf icon, to mute.
- Click PLAY, or press Space or Enter, to start. On the game-over panel, RESTART or Space / Enter to try again, MENU to return to the title.

## What's in the climb

- Branches spread right across the screen (wide phones see the whole width): trunk branches, floating logs and branches reaching in from the side trees. You have to jump across, but there is always a reachable way up.
- One climb to the tree house is about 5000 points.
- Flowers help you bounce higher; a sprout restores a life (or gives +30 if you already have 3); tulips give +50.
- Worms are hungry and will eat you. Caterpillars hurt even more. Watch out for thorns: a thorny patch on a branch costs a life (the rest of that branch is safe).
- Cracked branches crumble under you, then grow back. Moving branches slide side to side.
- Every 500 points is a new level: the wood changes colour (Fresh, Sapwood, Older, Heartwood, Mossy, Lichen, Dusk, Storm, Night, Ember), the music gets faster and louder, there are more worms, caterpillars, thorns and cracked branches, and you get one lost life back.
- Stages with short stoic lines: Garden Soil, Old Trunk, Leafy Canopy, Night Branches, The Last Stretch, Tree House.
- At the tree house: Home!, then the snap and a credited philosopher quote on the way down. The next climb starts calm again and your score carries on.
- Medals: bronze from 1000, silver from 2500, gold from 5000, and a home mark for each bounce-back.

## Credits

See `CREDITS.txt` for the full list. In short:

- Baby radish: Pixel Frog, "Pixel Adventure 2" (CC0)
- Tiles, forest, trunk, tree house, thorns, worms, caterpillars, plants: Kenney (kenney.nl), CC0
- Sound effects: Juhani Junkala (CC0); the nibble is a short pitched slice of the same pack
- Music: "Baby Steps: Home" by iamoneabe (CC0), "Flowerbed Fields" by Zane Little (CC0), "Green Hills" by Igor Gundarev (CC0), plus Kenney jingles (CC0)
- Quotes on the big-fall banner: Albert Camus, Oliver Goldsmith, Friedrich Nietzsche, Seneca, Epictetus (see CREDITS.txt)
- Engine: GDevelop

The changes made after the jam are listed in `CHANGELOG.txt`.
