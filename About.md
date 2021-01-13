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

