### ReplayProcess class
This is the main class of the module. It contains all the methods to process replays and upload data into the DBs.
#### Constructor arguments
- `secrets_path`: str - path to the secrets file with database credentials
- `db_config`: str - path to the config file for the database connection
- `game_data_path`: str - path to the game_info.csv file, which contains information about units and their types
- `max_tick`: int - maximum tick value in the build order DB
- `ticks_per_pos`: int - number of ticks between two positions on a map
- `jupyter`: bool | None - if True, then progress bar will be shown even when not running from jupyter notebook. If False, it won't show up in Jupyter Notebooks. If None (default), then the value is determined automatically based on whether this module was imported by IPython or not
#### Methods:
- `init_dbs()` - creates all necessary DBs
- `_upload_game_info(replay, replay_path)` - upload data into the game_info DB
- `_upload_map_info(replay)` - upload data into the map_info DB
- `_upload_player_info(replay)` - upload data into the player_info DB
- `delete_game(game_id)` - deletes game from the game_info table. Useful then the upload was interrupted.
- `_upload_build_order(replay, game_id, bar=None)` - upload data into the build_order DB
- `_upload_info(db, to_upload_dict)` - upload the parsed data into the DB
- `game_id_if_exists(players_hash, timestamp_played)` - returns game id if the replay object already exists.   
Args: players_hash: str - hash of players' nicknames; timestamp_player: datetime.timestamp - date played Returns: game_id: int | None - return id if it exists
- `process_replays(self, replay_dir, filt=None)` - load replay from the filesystem into the DB. Parse data from `.SC2Replay` object into the DB rows. Shows progress bar  
Args: replay_dir: str - path to the directory with replays; filt: ReplayFilter | None - filter instance