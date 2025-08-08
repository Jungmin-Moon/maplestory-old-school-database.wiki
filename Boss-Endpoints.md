This is the page for bosses and what information is available when searching for bosses in the database. 

# Endpoints Boss
| URL | Return Type | Description |
| :------: | :------: | :------: |
| /boss | Iterable<Boss> | Returns a collection of every boss in the database | 
| /boss/{name:[a-zA-Z &.]*} | Optional<Boss> | Returns a boss, if it exists, that matches the exact name given |
| /boss/list/{name:[a-zA-Z &.]*} | Iterable<Boss> | Returns a collection of bosses whose name contain the substring given |
| /boss/location/{location:[a-zA-Z ]*} | Iterable<Boss> | Returns a collection of bosses whose location is the given location | 
| /boss/level/{level} | Iterable<Boss> | Returns a collection of bosses whose level is exactly equal to the given level |
| /boss/respawn/min/{timer} | Iterable<Boss> | Returns a collection of bosses whose minimum respawn timer is greater than or equal to the given value |
| /boss/respawn/max/{timer} | Iterable<Boss> | Returns a collection of bosses whose maximum respawn timer is greater than or equal to the given value |

