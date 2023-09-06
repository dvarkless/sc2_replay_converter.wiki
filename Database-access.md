# DB Class
## Introduction
The `DB` class is the base class for accessing Postgres database. A single class represents access to a single table and to access another table you should recreate the class instance. The class uses [psycopg2](https://pypi.org/project/psycopg2/) library underneath, so it's recommended to read its documentation for more information about how to use this class.
## Configuration
To use this class you need to provide a configuration file in yaml format with database credentials and other parameters. The config file should have the following structure:
```yaml
db_host: <database host>
db_name: <database name>
db_user: <username>
db_password: <password>
```

To initialize the `DB` class you need to provide a path to your config file and optionally specify return type for psycopg2 cursor. The following code shows how to create an instance of this class:
```python
from db import DB
db = DB("path/to/config.yaml", "dict") # or just DB("path/to/config.yaml")
```
## Methods
The `DB` class provides the following methods for accessing and manipulating data in a database table:
- `drop()` - drops the current table;
- `get_columns()` - returns columns of the current table as a list of tuples;
- `create_table(query=None)` - creates a new table with specified name, if no query is provided it will use the one from config file. The method also sets up cursor and connection to database;
- `exists()` - checks whether the current table exists in the database or not;
- `_exec_query_one(self, query, kwargs)` - executes a single SQL query with parameters and returns only first row of results as a dictionary if db_return_type is 'dict' otherwise it will return a tuple. The method also logs queries to console;
- `_exec_query_many(self, query, kwargs)` - executes an SQL query with parameters and returns all rows of results as a list of dictionaries or tuples depending on the db_return_type parameter value;
- `_exec_insert(self, query, kwargs)` - inserts data into table using specified query. The method also logs queries to console;
- `_exec_update(self, query, kwargs)` - updates data in a table using specified query. The method also logs queries to console;
- `put()` - not implemented yet;
- `get()` - returns all rows of the current table as a list of dictionaries or tuples depending on the db_return_type parameter value.

# GameInfo
This class is used to interact with the game_info table.
## Methods
- `get_id_if_exists(players_hash, timestamp_player)` - returns game id if the replay object already exists
    Args:
        players_hash: str - hash of players' nicknames
        timestamp_player: datetime.timestamp - date played
    Returns:
        game_id: int | None - return id if it exists
- `get_players_info(game_id)` - Return info about players (see "select_player" sql query)
    Args:
        game_id: int - game id
    Returns:
        out: tuple - players info (len = 7)
- `put(timestamp_played, date_processed, players_hash, end_time, player_1_id, player_1_race, player_1_winner, player_1_league, player_2_id, player_2_race, player_2_winner, player_2_league, map_hash, matchup, is_ladder, replay_path)` - put data to the db
    Args:
        timestamp_played: datetime.timestamp - date played
        date_processed: str - date processed
        players_hash: str - hash of players' nicknames
        end_time: int - game duration in seconds
        player_1_id: int - id of the first player
        player_1_race: str - race of the first player (e.g. 'Zerg')
        player_1_winner: bool - is the first player a winner?
        player_1_league: str - league of the first player
        player_2_id: int - id of the second player
        player_2_race: str - race of the second player (e.g. 'Zerg')
        player_2_winner: bool - is the second player a winner?
        player_2_league: str - league of the second player
        map_hash: str - hash of the map name
        matchup: str - matchup (e.g. 'ZvP')
        is_ladder: bool - is it a ladder game?
        replay_path: str - path to the replay file
    Returns:
        game_id: int - id of the inserted row
- `update_path(game_id, replay_path)` - Change column `file_path` at the current id
    Args:
        game_id: int - game id
        replay_path: str - path to the replay
- `delete_id(game_id)` - Delete row with given id
    Args:
        game_id: int - game id

### PlayerInfo(DB) class
This class grants access to the player_info table.
#### Constructor
- `PlayerInfo(secrets_path: str, db_config_path: str)` - Initializes a new instance of this class with the given secrets path and database configuration file path.
### Methods
- `put(player_id: int, nickname: str, race: str, league_int: int, is_win: bool) -> None` - Inserts or updates player information in the table.
    + Parameters:
        * `player_id`: The id of the player to be inserted/updated.
        * `nickname`: The nickname of the player to be inserted/updated.
        * `race`: The race of the player to be inserted/updated.
        * `league_int`: The league of the player to be inserted/updated.
        * `is_win`: Whether or not the game was won by this player.
### MapInfo(DB) class
This class grants access to the map_info table.
#### Constructor
- `MapInfo(secrets_path: str, db_config_path: str)` - Initializes a new instance of this class with the given secrets path and database configuration file path.
### Methods
- `put(map_hash: str, map_name: str, matchup_type: str, game_date) -> None` - Inserts or updates map information in the table.
    + Parameters:
        * `map_hash`: The hash of the map to be inserted/updated.
        * `map_name`: The name of the map to be inserted/updated.
        * `matchup_type`: The matchup type of the game to be inserted/updated.
        * `game_date`: The date of the game to be inserted/updated.
### BuildOrder(DB) class
This class grants access to the build_order table.
#### Constructor
- `BuildOrder(secrets_path: str, db_config_path: str)` - Initializes a new instance of this class with the given secrets path and database configuration file path.
### Methods
- `put(**col_data) -> None` - Inserts build order data into the table.
    + Parameters:
        * `game_id`: The id of the game to be inserted/updated.
        * `tick`: The tick at which the build order was recorded.
        * `player_race`: The race of the player who recorded the build order.
        * `build_order`: A list containing the units in the build order.
- `get() -> List[dict]` - Gets all data from the table.
    + Returns:
        * A list of dictionaries, where each dictionary contains information about a single game's build order.
- `get_by_keys(game_id, tick) -> dict` - Gets build order by the primary key.
    + Parameters:
        * `game_id`: The id of the game to be retrieved.
        * `tick`: The tick at which the build order was recorded.
    + Returns:
        * A dictionary containing information about a single game's build order.
### MatchupDB(DB) class
This class grants access to the matchup tables.
#### Constructor
- `MatchupDB(table_name, secrets_path: str, db_config_path: str)` - Initializes a new instance of this class with the given table name and database configuration file path.
### Methods
- `change_table(table_name: str) -> None` - Changes the current table to the one specified by the given name.
    + Parameters:
        * `table_name`: The new table's name.
- `construct_create_query(player_entities: dict, enemy_entities: dict, out_entities: dict) -> str` - Constructs a query to create the current table with the given entities.
    + Parameters:
        * `player_entities`: A dictionary containing information about player's objects.
        * `enemy_entities`: A dictionary containing information about enemy's objects.
        * `out_entities`: A dictionary containing information about output objects.
    + Returns:
        * The constructed query as a string.
- `construct_insert_query(player_entities: dict, enemy_entities: dict, out_entities: dict) -> str` - Constructs a query to insert data into the current table with the given entities.
    + Parameters:
        * `player_entities`: A dictionary containing information about player's objects.
        * `enemy_entities`: A dictionary containing information about enemy's objects.
        * `out_entities`: A dictionary containing information about output objects.
    + Returns:
        * The constructed query as a string.
- `create_table(player_entities: dict, enemy_entities: dict, out_entities: dict) -> None` - Creates the current table with the given entities.
    + Parameters:
        * `player_entities`: A dictionary containing information about player's objects.
        * `enemy_entities`: A dictionary containing information about enemy's objects.
        * `out_entities`: A dictionary containing information about output objects.
- `put(game_id, tick, player_entities: dict, enemy_entities: dict, out_entities: dict) -> None` - Inserts data into the current table with the given entities and primary key values.
    + Parameters:
        * `game_id`: The game's id.
        * `tick`: The tick of the matchup.
        * `player_entities`: A dictionary containing information about player's objects.
        * `enemy_entities`: A dictionary containing information about enemy's objects.
        * `out_entities`: A dictionary containing information about output objects.
- `get_id(game_id) -> list` - Gets all the data in the current game with the given id.
    + Parameters:
        * `game_id`: The game's id.
    + Returns:
        * A list of dictionaries containing the data from the table.
- `get_by_key(game_id, tick) -> dict` - Gets all the data in the current game with the given primary key values.
    + Parameters:
        * `game_id`: The game's id.
        * `tick`: The tick of the matchup.
    + Returns:
        * A dictionary containing the data from the table.
- `get() -> list` - Gets all the data in the current table.
    + Returns:
        * A list of dictionaries containing the data from the table.
### Properties
- `name`: The name of the current table.
- `table_created`: Whether or not the table has been created yet.
---