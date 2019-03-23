# Adding your Custom Animation

Step 1:
Add GifTheSpireLib to your Dependencies in your Project and your Pom File, as well as ModTheSpire.json(modID, GroupID and Artifact ID are all GifTheSpireLib). Make sure to import the Class GifAnimation.

Step 2:
Create A Sprite Sheet of your Animation in Form of a png-File.
You can use: https://ezgif.com/gif-to-sprite to easily convert GIFs into Sprite Sheets.

Step 3:
Add a ```public static GifAnimation /*Your Name Goes Here*/ = new GifAnimation(String Path to Sprite Sheet, int Columns of your Spritesheet, int Rows of your Spritesheet, float x coordinate, float y coordinate, float Size Multiplier X, float Size Multiplier Y)``` to your main Mod File.

Step 4:
Implement The PostInitializeSubscriber into your Main Mod file.

Step 5:
Call the ```.create()``` Method on your Animation in the ```receivePostInitialize()``` Method.

Step 6:
After calling the ```.create()``` Method you can choose where you want to add the Animation:

- Call ```.addAsBackgroundAnimation()``` to add the Animation as custom Background. It will automatically scale and align itself.

- Call ```.addAsCardAnimation("CardIDHere")``` to add the Animation to a Card. It will automatically scale and align itself.

- Call ```.addAsEventAnimation(YourEventHere.class.getName())``` to add the Animation to an Event. It will automatically align itself and scale by the given Multipliers. (If you want it to fill the entire Picture box of the Event, make sure that the Animations Size and the Size Multipliers scale it into a 600 by 600 Square e.g. if the Size of a Frame of the Animation is 200x300 Pixels set the Size Multiplier X to 3.0F and the Size Multiplier Y to 2.0F).

- Call ```.addAsForeGroundAnimation()``` to add the Animation in Front of everything. It will appear at the given Coordinates and scale by the given Multipliers.

- Call ```.addAsCharacterAnimation(YourCharacterHere.class.getName())``` to replace the Character Animation with the given Animation it will automatically align itself and scale by the given Multipliers. IMPORTANT: If you are using this to overwrite a modded Character, it will only work if the Character uses a Spine Animation!

# Hiding and Showing the Animation

Using the public Boolean ```.ishidden``` on the Animation will hide and show the Animation. Use it to, for example, to show a custom Background whenever you play a certain Card or change the Card Art depending on the Mode your custom Character is in etc. etc.

# Changing the Frameduration

Using the Method ```setAnimationspeed(float SecondsPerFrame)``` You can change the frame duration of your animation.