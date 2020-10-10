# Adding your Custom Animation

**Step 1:**
Add GifTheSpireLib to your dependencies in your droject and your Pom file, as well as ModTheSpire.json(modID, groupID and artifact ID are all GifTheSpireLib). Make sure to import the class GifAnimation.

**Step 2:**
Create a sprite sheet of your animation in form of a png-File.
You can use: https://ezgif.com/gif-to-sprite to easily convert GIFs into Sprite Sheets.

**Step 3:**
Add a ```public static GifAnimation /*Your Name Goes Here*/ = new GifAnimation(String path to sprite sheet, int columns of your spritesheet, int rows of your spritesheet, float x coordinate, float y coordinate, float size multiplier X, float size multiplier Y, (optional) number of empty frames)``` to your main mod file.

**Step 4:**
Implement The PostInitializeSubscriber into your main mod file.

**Step 5:**
Call the ```.create()``` method on your animation in the ```receivePostInitialize()``` Method.

**Step 6:**
After calling the ```.create()``` method you can choose where you want to add the animation:

  - Call ```.addAsBackgroundAnimation()``` to add the animation as custom background. It will automatically scale and align itself.

  - Call ```.addAsCardAnimation("CardIDHere")``` to add the animation to a card. It will automatically scale and align itself.

  - Call ```.addAsEventAnimation(YourEventHere.class.getName())``` to add the animation to an event. It will automatically align itself to the center of 
    the event image and scale by the given multipliers. (The picture box of an event is 600 * 600 pixels).

  - Call ```.addAsForeGroundAnimation()``` to add the animation in front of everything. It will appear at the given coordinates and scale by the given 
    multipliers.

  - Call ```.addAsCharacterAnimation(YourCharacterHere.class.getName())``` to replace the character animation with the given animation. It will 
    automatically align itself and scale by the given Multipliers. IMPORTANT: If you are using this to overwrite a modded character, it will only work if 
    the character uses a spine animation!

  - Call ```.addAsMonsterAnimation("MonsterID")``` to replace or add the animation to a monster it will automatically align itself and scale by the given 
    multipliers. 

# Hiding and Showing the Animation

- The boolean ```ishidden``` will change the visibility of an animation. 

# Changing the Frameduration

- Using the method ```setAnimationspeed(float frame duration)``` you can change the frame duration of your animation.

# Turning Looping on/off

- Using the method ```setLoop(boolean looping)``` you can change between playing the animation once or looping it (by default looping is enabled). 

- Using the method ```playOnce()``` on an animation, will play the animation once, except for cards.
  ->  Use the method ```playOnceForSpecificCard(abstractCard c)``` for card animations instead.

# PostAnimationEnd Subscriber

- This mod adds adds a new subscriber. If you want to use it add ```GifTheSpireLib.subscribe(this)``` in your initialize method first.

- Implement the interface PostAnimationEnd. After the last frame of an animation is played, it will recieve the animation. 