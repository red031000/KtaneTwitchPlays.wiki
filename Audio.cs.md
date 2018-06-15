`public static void PlaySound(KMSoundOverride.SoundEffect effectOverride, Transform transform)`

This function plays a sound effect of type `KMSoundOverride.SoundEffect` at the transform `transform`, it first ensures that the sound effect exists

`public static void PlaySound(string effect, Transform transform)`

This function plays a sound effect by a string at the transform `transform`, it first ensures that the string is not null or empty, then plays it