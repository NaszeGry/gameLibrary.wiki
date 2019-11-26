* `class Sound`  
Sound(std::string filename, float volume, bool loop)  
filename - path to audio file  
volume - volume  
bool loop - should be playing in a loop  

***
`void setVolume(float volume)` - sets volume  
`void play()` - starts playing  
`void stop()` - stops playing  
`sf::Sound* getSound()` - returns pointer to the sf::Sound variable  
`sf::SoundBuffer* getBuffer()` - returns pointer to the sf::SoundBuffer variable  
