
## Using:
You can use the project by going on [https://arnav-spotify.freewebhostmost.com/](https://arnav-spotify.freewebhostmost.com/)

## Fork
Make sure you have git installed on your computer !!
```bash
git clone https://github.com/arnavnagpurkar/Spotify-Clone.git
```

## Change the playlists in the app
To change the playlists and add songs according to your choice, or too add more playlists follow the steps given below:
1. Fork the repo
2. In the `songs` folder create folders for making playlists, JavaScript will automatically detect your folder as playlist.
3. Add an `info.json` and `cover.jpg` in the playlist you made so that it will be loaded on the web app.
4. Edit `info.json`
    ```json
    {
        "title": "Playlist title here",
        "description": "Playlist Description here"
    }
    ```