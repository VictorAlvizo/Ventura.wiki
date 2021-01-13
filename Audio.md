Audio class is what adds sounds to your game and thus very important.

## Audio(bool deathAllowed)
The constructer for the audio class takes in a boolean that should always be left as true unless adding the audio object as a component. If you're using the Audio class normally and don't leave it as true it will cause a memory leak as irrklang's (The audio library used) sound engine is never freed. If you're adding the audio object as a component and leave it as a true you won't hear anything coming from that audio source and the component class needs to copy the object resulting in the sound engine getting freed so no sound engine will be available. So in essence, Use Audio() as the constructer unless adding it as a component, then do Audio(false)

## ~Audio()
Frees up the sound engine if it's death is allowed

## void AddSound(const std::string& referenceName, const std::string& soundFileName, bool loop, float volumePercentage)
1. Name of the audio source
2. File path to the audio file
3. Should the audio loop
4. What volume (Range: 0.0 - 1.0) should the audio be on

Call this method when adding a sound, if the reference name already exists it will be overwritten. The audio must be within the valid range or else it will be set automatically to 1.0.

Example:
`AddSound("Grunt", "Audio/GruntNoise.wav", false, 0.3f)`
Adding a grunt sound that does not loop with it's volume at 30%

## void PlaySound(const std::string& soundName)
1. Reference name of the sound you want to play

Method must be called to play a sound. If the sound does not exist it will prompt an error indicating so. If the sound given to play is already playing it will restart from the beginning, not doing so would give you the same audio playing at the same time.

Example:
`PlaySound("Grunt")` Plays the grunt sound

## void Mute(const std::string& soundName)
1. Reference name of the sound you want to mute

Something important to take note of here, if you just all Mute() with nothing passed in, all the sounds from this sound engine **will be muted**. Same thing will happen if you call Mute(""), passing "" mutes everything. If you give it a valid sound source it will stop the sound. If the source can not be found it will prompt an error message.

Example:
`Mute()` Mutes everything from the audio class
`Mute("BackgroundMusic")` Mutes the audio source named background music

## Sound& getSound(const std::string& soundName)
1. Name of the sound source you want returned

Returns the actual sound struct. The Sound struct has some important variables such as: the volume, loop control, name given to the audio source by the Irrklang library (usually the file path), and most importantly the ISoundSource pointer which gives you greater access to the Irrklang library. Read up on their documentation if you want to take that further.

Example:
`Sound gruntSound = audioObject.getSound("Grunt");` //Return the sound struct for the grunt sound

## bool isPlaying(const std::string& soundName)
1. Name of the sound source you want checked

Will return true if the sound is currently playing, false if it's not. Will prompt an error if the sound source could not be found

`if(audioObject.isPlaying("Grunt") == true) { //code }` Run a line of code if the sound is currently playing
