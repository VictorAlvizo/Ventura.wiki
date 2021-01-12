The AnimationCycle class is a way to make animations using a spritesheet, mainly by getting the index needed at that time for the **SpriteSheetReader** class to use.

## AnimationCycle()
This is the default constructer for the class, it initializes just two variables and that's it.

##  AnimationCycle(const AnimationCycle& copy); 
The copy constructer for the AnimationCycle is needed as this class uses multi-threading. `std::mutex` cannot be copied thus the reason why a custom copy constructer had to be written

## ~AnimationCycle()
The deconstructer, again just resets two variables