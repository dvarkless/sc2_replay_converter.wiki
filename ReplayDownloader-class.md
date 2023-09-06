### ReplayDownloader class
This is the main class of the script that handles downloading replays from websites. It has several methods to configure and start the download process.
#### Constructor
The constructor takes 4 arguments:
* `destination_path` - path where downloaded files will be saved, if it doesn't exist, it will be created;
* `config_path` - path of scrapper config data;
* `max_count` - number of files to download (default is 10e5);
* `jupyter` - fix progress bar for jupyter notebooks.
#### Methods:
* `start_download(website_name, game_matchup=None, game_min_length=0, game_max_length=3600, league=None
is_ladder=None)` - starts the extraction process;
    * `website_name` - website name to extract from (see config file for available options);
    * `game_matchup` - look for only this game mode (1v1) (default is None);
    * `game_min_length` - in seconds, minimum length of the replay (default is 0);
    * `game_max_length` - in seconds, maximum length of the replay (default is 3600);
    * `league` - minimum players league filter if available (default is None);
    * `is_ladder` - get only ladder games if available (default is None).
* `change_destination(new_destination)` - change file downloading destination. Ignores if the dir already exists;
    * `new_destination` - path to the new directory.
#### Example usage:
```python
downloader = ReplayDownloader("./replays", "./configs/downloader_config.yml")
downloader.start_download(website_name="sc2rep", game_matchup=None, game_min_length=0, 
game_max_length=3600, league=None, is_ladder=None)
```
---
### get_config function
This function reads the config file and returns a dictionary with all the data.
#### Arguments:
* `path` - path to the config file;
#### Example usage:
```python
downloader = ReplayDownloader("./replays", "./configs/downloader_config.yml")
print(get_config("./configs/downloader_config.yml"))
```
---
### download_files function
This is an asynchronous function that downloads files from the list of tuples (game name, url). It also checks if the file already exists and skips it in this case.
#### Arguments:
* `file_list` - list of tuples with game names and urls;
* `destination` - path to save downloaded files;
* `website_name` - website name for logging purposes;
* `page` - page number for logging purposes;
#### Example usage:
```python
downloader = ReplayDownloader("./replays", "./configs/downloader_config.yml")
file_list = [('game1', 'url'), ('game2', 'url')]
asyncio.run(download_files(file_list, './replays', 'sc2rep', 1))
```