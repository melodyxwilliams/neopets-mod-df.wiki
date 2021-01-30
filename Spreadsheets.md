Spreadsheets are crucial to the design of this mod. Currently there are two in use:
* [lands biomes and civs](https://docs.google.com/spreadsheets/d/1F9LO6NXXRO-B2hHkrDdEhLFYXGnLGLg5XBctHLKTv6A/edit?usp=sharing)
* [generic-species Info Charts](https://docs.google.com/spreadsheets/d/1X18dRUgrgwkKD9_zs0XEWD1paSFxZ4SvYER3N1rw7xs/edit?usp=sharing)

Please note that these sheets are design documents and may not accurately represent the current state of the raws. 

***

## lands biomes and civs
Contains data that crosses the three topics with each other. Lands are broken down into some suitable biomes, civs are made from the lands, the resulting civs cross with the biomes. "Lands" refers to the actual lands of Neopia, and isn't all-encompassing. Meanwhile "Civs" are the actual entities that are making it into the mod. The stuff on biomes was just to help interpret Neopian lore with the mechanics of DF. 

### lands*biomes
Breaks Neopian lands into relevant biomes. 

### lands*civs
Where lands are interpreted as entities. We can infer where the civs will be based on their associated lands' entries in "lands*biomes", hence why there is no "civs*biomes", because it's already implied. A "civs*biomes" sheet may come later, but it doesn't feel necessary at this time.

### civ ethics
Another sheet that will be used to generate raws from a CSV file, this time for ethics. 

### values
will do something similar to what I did with the ethics.

### entity pop stats
This was where I decided how some of the entities are going to work. You can see that some civilizations will have many more sites, and the amount of pop per site varies between civs. I needed to get this out of the way early to frame an outline for how the civs will behave.



***



## generic-species Info Charts
This was my original spreadsheet, first used to devise sizes. Now it has many sheets each containing lots of information. All information is relative to the "base," "generic," and, "wild" (used interchangeably) form of each Neopet. That is, the data here is going to reflect what all variants will start from, but is only specific to the creatures in "creature_neopet_generic.txt"
### Sizes
I took the average height for Neopets and cubed it for the max size. Then I halved and quartered it for baby/child sizes. 
### Biomes
An early take on what Neopets should appear where. _Does not take into account civ biomes._
### Gaits
Extracted gait information, sheet made after-the-fact, intended to be used when testing creature gaits.
### Physical Attributes, Mental Attributes and Personality Facets
Design document for attributes and personality facets (propensities). In order to sort these I've devised a basic system, explained in the "personalities.txt" file. In short though, L and R refers to where we're moving the median of the bell curve, and the number of letters determines how far in that direction. These are not multipliers, as in LL is **NOT** twice as far left. It simply means another arbitrary unit left. 
### Other Tokens
This is a placeholder sheet for things that don't fit in with the existing sheets, that I'd like to keep track of. This sheet is mostly accurate of the current raws and does not represent the finished design. As an example, grazers. Some are marked as such, many aren't, and they likely won't remain that way but at this moment the ones that are marked have the [GRAZER] token. Last year I was making decisions based on thought and interpretation, without any design to guide the thought/interpretation. That's why this sheet is an assortment of random crap. It almost represents things to deal with later.