# Summary
SCP 3008-1 is generated in a grid of cells, each generating a jigsaw from a jigsaw pool of `scp3008:store_room`.  Various jigsaw pools generate the main structure as well as all the individual components.  Overriding the structure is highly recommended for modpack makers as the default structure pools are designed to work with vanilla without any extra furniture mods.

# Generation process
The following is an explanation of how the infinite Swedish furniture store is generated:

1. An overworld-like dimension generates underneath the store mostly made out of store lining and concrete (I used this to find the right mix of biomes).  Chunk (0,0) in this dimension is forceloaded upon world start.
2. A room spawn block is placed at 0 256 0.
3. When a room spawn ticks, it places four more room spawns, one in each of the cardinal directions.  Then it generates its room and turns into a room mark block.  Room marks prevent future room spawns from being placed where they are thus preventing an infinite cascade of rooms constantly regenerating and making their neighbors doing the same.
4. When a room spawn does place its room, it places a room base with the following commands:
```
execute if biome ~ ~ ~ scp3008:service run place jigsaw scp3008:store_room_service scp3008:store_room_base_anchor 20 ~ ~16 ~
execute if biome ~ ~ ~ scp3008:self_serve_furniture_area run place jigsaw scp3008:store_room_self_serve_furniture_area scp3008:store_room_base_anchor 20 ~ ~16 ~
execute if biome ~ ~ ~ scp3008:markethall run place jigsaw scp3008:store_room_market_hall scp3008:store_room_base_anchor 20 ~ ~16 ~
execute if biome ~ ~ ~ scp3008:showroom_outdoors run place jigsaw scp3008:store_room_showroom_outdoor scp3008:store_room_base_anchor 20 ~ ~16 ~
execute if biome ~ ~ ~ scp3008:showroom_bathroom run place jigsaw scp3008:store_room_showroom_bathroom scp3008:store_room_base_anchor 20 ~ ~16 ~
execute if biome ~ ~ ~ scp3008:showroom_kitchen run place jigsaw scp3008:store_room_showroom_kitchen scp3008:store_room_base_anchor 20 ~ ~16 ~
execute if biome ~ ~ ~ scp3008:showroom_bedroom run place jigsaw scp3008:store_room_showroom_bedroom scp3008:store_room_base_anchor 20 ~ ~16 ~
execute if biome ~ ~ ~ scp3008:showroom_dining run place jigsaw scp3008:store_room_showroom_dining scp3008:store_room_base_anchor 20 ~ ~16 ~
execute if biome ~ ~ ~ scp3008:showroom_living_room run place jigsaw scp3008:store_room_showroom_living_room scp3008:store_room_base_anchor 20 ~ ~16 ~
execute if biome ~ ~ ~ scp3008:showroom_office run place jigsaw scp3008:store_room_showroom_office scp3008:store_room_base_anchor 20 ~ ~16 ~
execute if biome ~ ~ ~ scp3008:showroom_closet run place jigsaw scp3008:store_room_showroom_closet scp3008:store_room_base_anchor 20 ~ ~16 ~
```
Each command checks the biome of the block and then places its corresponding base structure above itself anchored at a jigsaw named `scp3008:store_room_base_anchor` in the center of the floor.  These structures are mostly identical and contain the store lining under the floor, the ceiling, including the lights.  They also include a jigsaw that generates the main floor according to its biome.  This usually involves placing down a structure with more jigsaws to randomly generate the content based on biome.

Biomes correspond to different parts of the store and include eight showroom biomes, a markethall biome, self-serve furniture area, and service, which is populated with customer service desks and checkout.

# Overriding the Built-in Generation
Modpack makers can override the generation by overriding the base rooms or individual components or pools.  This can be used to, for example, create showroom exhibits featuring furniture from different furniture mods.  The following should be noted when overriding rooms:
* There should be a layer of store lining for the floor and ceiling with store lights placed in the ceiling.