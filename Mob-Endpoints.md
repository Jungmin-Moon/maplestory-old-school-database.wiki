This is the page for mobs and what information is available when searching for mobs from the database. 

# Endpoints Mobs
| URL | Return Type | Description |
| :------: | :------: | :------: |
| /mobs | Iterable<Mob> | Returns a collection of all mobs in the database|
| /mobs/{name:[a-zA-Z &.]*} | Optional<Mob> | Returns a mob, if it exists by the exact name |
| /mobs/list/{name:[a-zA-Z &.]*} | Iterable<Mob> | Returns a collection of mobs, that contain the substring |
| /mobs/location/{location:[a-zA-Z ]*} | Iterable<Mob> | Returns a collection of mobs that are in that location. The continents like Victoria Island etc |
| /mobs/level/{level} | Iterable<Mob> | Returns a collection of mobs whose level is equal to the given level |
| /mobs/exp/{exp} | Iterable<Mob> | Returns a collection of mobs who give experience points equal to the given experience value |
| /mobs/min/exp/{exp} | Iterable<Mob> | Returns a collection of mobs who give experience points greater than or equal to the given experience value |
| /mobs/min/meso/{meso} | Iterable<Mob> | Returns a collection of mobs whose minimum meso drop is greater than or equal to the given meso value |
| /mobs/max/meso/{meso} | Iterable<Mob> | Returns a collection of mobs whose maximum meso drop is greater than or equal to the given meso value |