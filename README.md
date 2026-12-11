# GOT IT, BYE

Vocals · Asher Lu / 陆嘉言　Guitar · Jiming Xie / 谢既明　Bass · Elias Duarte Nyström　Drums · Mateo Valdés

这里放乐队的歌，给「陆嘉言」和「Got It, Bye」两张角色卡的音乐播放器用。两张卡的播放器（还有「无限游戏」听歌里的英文组）每次打开都读这个仓库里的同一份 `playlist.json`，按里面的顺序放；改了歌单，两张卡一起变。

歌分在几个仓库里：jsDelivr 只肯给 50 MB 以内的仓库加速，超了会回 403。

- `gotitbye-music`（这里）：歌单，和前七首
- `gotitbye-music-2`：后八首（约 46 MB，已经满了）
- `gotitbye-music-3`：陆嘉言自己写的四首（不是乐队的歌，约 20 MB）；他自己的歌再加先放这里
- `gotitbye-music-4`：12 月 EP《No Year Ends at Midnight》六首和封面（约 35 MB）；歌单里这六行多一个 `album`

## jiming.json

谢既明自己写的歌（不是乐队的），只给「谢既明」角色卡的播放器用；那张卡的播放器同时也读上面的 `playlist.json`，不列陆嘉言自己的歌。mp3 放在 `gotitbye-music-3/jiming/`。`lines` 是歌词：`[秒, 法语, 中文]`，空句子表示间奏；想换封面就加一个 `cover`（写同一个仓库里的图片路径）。

## 加一首新歌

1. **先擦标签**：Suno 导出的 mp3 里写着用户名、歌曲链接和 id，只留歌名再传。
2. 找一个加上这首还不到 50 MB 的仓库，把 mp3 传进去。都满了就新建一个公开仓库 `gotitbye-music-5`，以此类推。文件名只用小写英文、数字和短横线，比如 `new-song.mp3`。
3. 在这里的 `playlist.json` 的 `songs` 里加一行：`{ "title": "New Song", "file": "new-song.mp3", "repo": "gotitbye-music-2" }`。放在这个仓库里的歌不用写 `repo`。上一行末尾记得补逗号。
4. 不用更新角色卡。想马上出现，打开 `https://purge.jsdelivr.net/gh/willwefind/gotitbye-music@main/playlist.json` 清一下缓存；不清的话大约 12 小时内出现。
