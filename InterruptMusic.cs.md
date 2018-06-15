### Variables
`public static InterruptMusic Instance { get; private set; }`

`private static FieldInfo _volumeLevelGameplayField`

`private Dictionary<int, float> _oldVolumesGameplay`

`private static FieldInfo _volumeLevelOtherField`

`private Dictionary<int, float> _oldVolumesOther`

***

`static InterruptMusic()`

This fetches the values of the volume through reflection when the object is created

`private void Awake()`

This sets the instance to `this`

`public void SetMusicInterrupt(bool enableInterrupt)`

This function uses reflection to get both the `GameplayMusicController` and any other `MusicController` and sets the volume of it to 0, if enableInterrupt is true, or it resets the volume to what it originally was if enableInterrupt is false