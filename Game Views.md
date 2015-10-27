# Overview

The game is composed of two main screens:

1. MapScreen

	- An overhead view of a terrain, represented by a rectangular grid of terrain tiles.
	- Each game tile is represented by a 3x3 grid of smaller tiles. This subdivision of tiles makes it easier to create terrain borders and to compute pathfinding for units.
	- Game tiles can vary in height, however the possible height values for a tile are discrete, and height transition tiles must be placed between two tiles of differing heights. Think of how Pokemon handles height changes in their map.
	- Units displayed on the map ARE NOT bound to the tile, and unit positions are not discrete. Think "Starcraft", not "Chess".
	- Has a HUD which shows currently selected unit, pending actions, available actions, etc.
	- TODO: Insert MapScreen image example here.

2. BattleScreen

	- Similar to the MapScreen, an overview of a battlefield represented by a rectangular grid of terrain tiles.
	- The battlefield is based on the terrain that the battle was started on in the MapScreen.
	- Units displayed on the map ARE bound to the tile. Unit positions are discrete, and two units cannot occupy the same tile.
	- Has a HUD which indicates the current turn of the battle, the available actions to the user, the status of their units, etc.
	- TODO: Insert BattleScreen

# TerrainLayer

The MapScreen and BattleScreen have a similar need, which is that they need to be able to render a map of the terrain to act as the stage for the interactions between units. A class that can be used for both screens, therefore, is desirable. This class is called the TerrainLayer.

TerrainLayer is an extension of the libGDX TiledMapTileLayer, and as such it can be added to a regular TiledMap to be rendered using a TiledMapRenderer.

The TerrainLayer has the following properties:

- `mapWidth` and `mapHeight` : the number of `GameTile`s the map extends in the y and x directions, respectively.
- `tileWidth` and `tileHeight` : the width and height in pixels of an individual tile.
- `width` and `height`: The width and height of the TerrainLayer in pixels, equal to `mapWidth * tileWidth * 3` and `mapHeight * tileHeight * 3` respectively.
- `tilesets`: A collection of tilesets, containing all the possible tiles that can be drawn to the layer.

The TerrainLayer is comprised of a collection of GameTiles. Each GameTile contains a 3x3 subdivision of tiles. The GameTile is responsible for managing these subordinate tiles (henceforth referred to as "SubTiles"), by using information about its neighbors and its parent TerrainLayer. A GameTile has the following properties:

- `Z` : A discrete (int) value representing the plateu height of the tile.
- `TerrainType` : The type of Terrain the GameTile is displaying. This will be used for computing the textures for the SubTiles, and neighboring GameTiles will use this for computing the textures of their SubTiles to create clean boundaries.

SubTiles are an extension of TiledMapTileLayer.Cell. The SubTiles have properties that are maintained by the parent GameTile. The properties for the SubTiles are:
	
- `Walkable` : Indicates whether a unit can occupy the SubTile.
- `Texture` : The image to display in the SubTile. Related to TerrainType of the parent GameTile and the neighboring GameTile

## Tile Borders and Transitions

As mentioned above, every GameTile is divided into a 3x3 grid of SubTiles. Part of the point of this is to make it easy to create clean transitions between neighboring GameTiles of differing TerrainType. These transitions will require a "blending" of the two terrain textures. Below is an example map containing multiple TerrainTypes transitioning from one to another.

TODO: Add example map.

As you can see, we can boil down all the different ways the two TerrainTypes can transition into each other into 12 transition types (14, if you include the solid "no-transition" tiles). We can use this fact as the basis for how we will render terrains together. However, there will be a few constraints that we will need to impose for this simple transition system to work:

1. There can be no more than 2 TerrainTypes bordering a single SubTile. Otherwise, the amount of transition tiles we will need to create will grow significantly to account for all the possibilities.

2. In order for two SubTiles with differing TerrainTypes to be allowed to border one another, their transition tiles must be described in full (all 12 tiles defined).

A set of tile textures representing the possible transitions between two TerrainTypes will henceforth be known as a TwelvePatch (a spin on the commonly known design construct NinePatch, which is a built-in type in libGDX).

TODO: Add an example of a 12-patch image.

An unfortunate consequence of these map constraints is that it couples generation of map data to the way the map is rendered. In an ideal world, the map generator would be able to make the map as realistic as possible, and the burden would be on the renderer to make the given generated map work. However, these constraints are necessary to avoid over-complicating the map rendering scheme.

TwelvePatches will be saved in the system using TextureAtlas. TextureAtlas is a built-in utility in libGDX for "unpacking" textures from an image. Another file type, as yet to be designed, will map the labels in the TextureAtlas to the transition type.

A TerrainTileSet will be the container data type for a collection of Tile textures and TwelvePatch transitions. The TerrainLayer will request a tile type with a certain modifier, based on the neighbors of the SubTile it is creating, from the TerrainTileSet, and the TerrainTileSet will return the appropriate Texture for the TerrainType or TerrainType transition.

## Map Generation

The goal of the map generator is to be able to make maps that are interesting, balanced, and unique automatically and with as little static resources as possible. A high-level view of the process would be:

1. Start with a "template" for a map. The template promises that the map include certain features, such as a river dividing two teams or central "mosh pit" battleground.

2. Randomizing the map by varying the details of the terrain and altering the locations of notable physical features. For example, making the bank of a river uneven, varying it's width, giving it bends and turns, and altering where it starts/ends.

3. "Cleaning" the terrain by altering any regions with TerrainTypes that don't match, or balancing any areas that would give an unfair advantage to one party. At this point it might just be easier to regenerate the map if there are many problems with it. If this step can be removed, it would be very good, but it would mean increasing the complexity in step 2.

4. Adding physical features and obstacles, such as trees, rocks, etc.

As of writing, the current system is to start with a randomly seeded map with no discernable features, and then use the Diamond-Square algorithm to make it look more like terrain. The Diamond-Square algorithm is intended as a way of generating maps with varying height values. To achieve the terrains that we want, we generate a height map using the Diamond Square algorithm, and then "flatten" the values into discrete values. These discrete values can then be mapped back to a TerrainType. This technique is a strong starting point, but the variability in the resultant map is very high and often the end map is not suitable for an actual game.

## Pathing

TODO: Add content on pathing. Research algorithm "A-star". Use a map of all the SubTiles as the pathing map, since they contain the Walkable properties.


