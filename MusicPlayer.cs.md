### Variables

`private static Dictionary<string, MusicPlayer> _musicPlayers`

`public AudioSource startInterruptSound`

`public AudioSource musicLoopSound`

`public AudioSource endInterruptSound`

`private Coroutine _currentCoroutine`

***

`private void Awake()`

This sets `_musicPlayers[name]` to `this`, where name is the name of the object.

`public static MusicPlayer GetMusicPlayer(string name)`

This gets the `MusicPlayer` with the name specified

`public static MusicPlayer StartRandomMusic()`

This starts a random music player, which is determined by `Random.Range()`, then returns the player

`public static void StopAllMusic()`

This stops all music

`public void StartMusic()`

This checks if `_currentCoroutine` is not null, stops the coroutine if it isn't, then starts a new coroutine of type `StartMusicCoroutine()`

`public void StopMusic()`

This checks if `_currentCoroutine` is not null, stops the coroutine if it isn't, then starts a new coroutine of type `EndMusicCoroutine()`

`private IEnumerator StartMusicCoroutine()`

This checks if `musicLoopSound` is not playing and is not null, then it interrupts the music, and plays `startInterruptSound`, it then plays the loop sound

`private IEnumerator EndMusicCoroutine()`

This checks if a sound is playing, stops the loop sound, then plays endInterruptSound. This then returns the music back to normal