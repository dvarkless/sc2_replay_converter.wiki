### ReplayFilter Class Documentation
This class is used to setup and run replay filters. It can print skipped replays and filter configuration. There are several criteria that can be set up:
- `is_ladder`: Check if the game is a ladder game or not.
- `league`: Compare minimum players league of the game with the given value.
- `time_played`: Set date constrain on the games, it can take either datetime object or list of two datetime objects to set range.
- `is_1v1`: Check if the game is a 1v1 matchup or not.
- `has_race`: Check if any player in the replay has given race (z/t/p).
- `matchup`: Checks matchup of the game, works both in direct and reverse order.
- `game_len`: Skip games that are too short or too long compared to the given value.

### Valid Types for each filter:
#### is_ladder
Disable keyword = `None`
Valid types = `bool`
#### league
Disable keyword = `None`
Valid types = `list, int`
#### time_played
Disable keyword = `None`
Valid types = `datetime, {'root': list, 'contains': [datetime]}`
#### is_1v1
Disable keyword = `None`
Valid types = `bool`
#### has_race
Disable keyword = `None`
Valid types = `{'root': str, 'vals': ['z', 't', 'p']}`
#### matchup
Disable keyword = `None`
Valid types = `{
    'root': str, 
    'vals': ['ZvZ', 'ZvT', 'ZvP', 'TvT', 'TvP', 'PvP'], 
    'misc': 'Works both in direct or reverse order'
}`
#### game_len
Disable keyword = `None`
Valid types = `int, {'root': list, 'contains': [int]}`
### Methods:
- `get_valid_types(name)` - Prints info about the class' filter.
    Args:
        name (str): Filter name.
- `is_val_matches(val, v_type)` - Check if the compared value matches that of the accepted filter values.
    Args:
        val (Any): Compared value.
        v_type (dict): Filter data.
    Returns:
        is_matches (bool)
- `setup_val(name, val)` - Setup filter by name.
    Args:
        name (str): Filter name.
        val (Any): Filter value.
### Properties:
- `is_ladder` - Getter/Setter for is_ladder property.
- `league` - Getter/Setter for league property.
- `time_played` - Getter/Setter for time_played property.
- `is_1v1` - Getter/Setter for is_1v1 property.
- `has_race` - Getter/Setter for has_race property.
- `matchup` - Getter/Setter for matchup property.
- `game_len` - Getter/Setter for game_len property.
### Methods:
- `check_is_ladder(replay_dict)` - Check if the replay is a ladder game or not.  
    Args:
        replay_dict (dict): Replay data as dictionary.
- `check_league(replay_dict)` - Compare minimum players league of the game with the given value.  
    Args:
        replay_dict (dict): Replay data as dictionary.
- `check_time_played(replay_dict)` - Set date constrain on the games, it can take either datetime object or list of two datetime objects to set range.  
    Args:
        replay_dict (dict): Replay data as dictionary.  
- `check_is_1v1(replay_dict)` - Check if the game is a 1v1 matchup or not.    
    Args:
        replay_dict (dict): Replay data as dictionary.
- `check_has_race(replay_dict)` - Check if any player in the replay has given race (z/t/p).  
    Args:
        replay_dict (dict): Replay data as dictionary.  
- `check_matchup(replay_dict)` - Checks matchup of the game, works both in direct and reverse order.    
    Args:
        replay_dict (dict): Replay data as dictionary.
- `check_game_len(replay_dict)` - Skip games that are too short or too long compared to the given value.   
    Args:
        replay_dict (dict): Replay data as dictionary.
### Methods:
- `__call__(self, replay)` - Check if the replay passes all filters and return True/False.  
    Args:
        replay (Replay) - Replay object to check.