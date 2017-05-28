* location of mp3 files for music and sounds: 
  (Asbests/Music(/CasualGameSounds))

* the AudioListener of the project is added to the prefab Origin -> CameraHolder
  (sound moves with the player)


## Background Music

* is an extra object: BackgroundMusic
* contains the AudioSource
* AudioSource does not contain an AudioClip (set in MusicPlayer c# script)
* PlayOnAwake on 
* loop off 

    MusicPlayer.cs
    * add all mp3 files to clips array that should be played as background music 
    * clip is selected randomly after the previous clip stopped playing 
      (random order)


* BackroundMusic volume fades if menu is selected 
  (functionality implemented in Update() of RadialMenu.cs)









## Sounds