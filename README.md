# vibe-coding

My apps for offline music, made with AI.

| Project | What it does |
|---|---|
| [LocalMusicPlayer](https://github.com/nagaihideyuki/LocalMusicPlayer) | Plays the music on the phone, with lyrics that move along |
| [YouTubetomp3_withlyrics](https://github.com/nagaihideyuki/YouTubetomp3_withlyrics) | Turns YouTube links into tagged MP3s with cover art and synced lyrics |

The two folders above link to these repositories, each at a fixed version. The projects themselves are developed there.

Download everything at once:

```bash
git clone --recurse-submodules https://github.com/nagaihideyuki/vibe-coding.git
```

Move both links to the newest version:

```bash
git submodule update --init --remote
```

```bash
git commit -am "Update the projects"
```

```bash
git push
```
