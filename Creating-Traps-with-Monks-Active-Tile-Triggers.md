## Creating a Basic Spike Trap

**Prerequisites**

[Monks Active Tile Triggers](https://foundryvtt.com/packages/monks-active-tiles)

[Monks Token Sidebar](https://foundryvtt.com/packages/monks-tokenbar)

Create Trap Actor

![image](https://user-images.githubusercontent.com/20683739/154913164-b5e71a9a-772d-49d7-819e-6322cb8c5183.png)

Create Tile with Spike Trap and hide it

![image](https://user-images.githubusercontent.com/20683739/154913849-48a8adcc-4fd7-4bb5-b7c0-9cd0fcc4939e.png)

Show the Tile

![image](https://user-images.githubusercontent.com/20683739/154914125-94630d64-9ea9-494b-9761-ba06bf7d40a5.png)

Request a roll for the save

![image](https://user-images.githubusercontent.com/20683739/154914255-e2920274-40df-4c9b-8341-f72817df6295.png)

Add an attack by selecting the trap actor and the attack

![image](https://user-images.githubusercontent.com/20683739/154914479-5ce35b03-eb5c-410e-96dc-c1d28980b7bb.png)

Test and Done

## Creating a Basic Spike Trap with Sequencer for Animations

**Prerequisites**

[Monks Active Tile Triggers](https://foundryvtt.com/packages/monks-active-tiles)

[Monks Token Sidebar](https://foundryvtt.com/packages/monks-tokenbar)

[Sequencer](https://foundryvtt.com/packages/sequencer)

[Tagger](https://foundryvtt.com/packages/tagger)

Credits:

[Wasp](https://github.com/fantasycalendar) - for whom these animations wouldnt be possible without Tagger and Sequencer and for the examples he did using MidiQOL and Traps on the Sequencer Wiki.

Create or Reuse the same Trap Actor

![image](https://user-images.githubusercontent.com/20683739/154913164-b5e71a9a-772d-49d7-819e-6322cb8c5183.png)

Create a Tile for the Animation and tag it using Tagger

![image](https://user-images.githubusercontent.com/20683739/154916418-e4c9b1d6-2724-4347-85fa-dbc6e2064967.png)

Create the steps as per the basic trap for requesting the rolls

![image](https://user-images.githubusercontent.com/20683739/154914255-e2920274-40df-4c9b-8341-f72817df6295.png)

Add an additional action for running a macro that triggers the animation

![image](https://user-images.githubusercontent.com/20683739/154916884-d8290bd3-1f75-48e4-b3a8-5868b1330941.png)

Here is the macro I am using
```
const [spike] = await Tagger.getByTag('spike-trap'); // this gets the tile tagged as spike-trap in order to use as a location
new Sequence()
  .effect()
    .atLocation(spike)
    .file("modules/jaamod/AnimatedArt/Traps/SpikesTrapD.webm")
    .scaleToObject()
  .play();
```

(The spike trap animation is from [Jinkers Art Pack](https://foundryvtt.com/packages/jaamod))

![chrome_0z9Oy52LLM](https://user-images.githubusercontent.com/20683739/154918366-bbce98cc-100e-4b40-9415-e847cb51c984.gif)

## Creating Ranged Traps with Sequencer for Animations (Soon)

The following animations are by [JB2A - Jules & Ben's Animated Assets](https://foundryvtt.com/packages/JB2A_DnD5e) (patreon version available))

Create a new Tile for the source of the attack

![image](https://user-images.githubusercontent.com/20683739/154954262-abe279c4-aeb2-445a-a0be-5bab2b1b5898.png)

Create the tagged macro for the location and the ranged attack

```const [lightning] = await Tagger.getByTag('lightning');

new Sequence()
    .effect()
        .atLocation(lightning)
        .stretchTo(canvas.tokens.controlled[0])
        .file("jb2a.chain_lightning.primary.red")
    .play();
```

Create your Tile Trigger Zone (or single tile) with the triggers as per the previous sections for your needs. ensure you select the macro correctly to your ranged attack

![image](https://user-images.githubusercontent.com/20683739/154954454-b3ea5a0c-62df-4278-8185-2804cd712cf9.png)

Press save and done.

### But what about more ranged zones?

Create a separate tile for the new location the trap fires from and give it a second tag

![image](https://user-images.githubusercontent.com/20683739/154956402-a730f06d-2209-4948-b56f-03e610cd9c11.png)

Modify the macro to have a new Sequencer effect block.

```const [lightning] = await Tagger.getByTag('lightning');
const [lightning1] = await Tagger.getByTag('lightning-1');

new Sequence()
    .effect()
        .atLocation(lightning)
        .stretchTo(canvas.tokens.controlled[0])
        .file("jb2a.chain_lightning.primary.red")
 .effect()
        .atLocation(lightning1)
        .stretchTo(canvas.tokens.controlled[0])
        .file("jb2a.chain_lightning.primary.red")
    .play();
```

![chrome_4LMJ7nU8uG](https://user-images.githubusercontent.com/20683739/154954721-d0c7c519-a0fe-4b03-9a51-0ac65c3f54f8.gif)

![chrome_sCFxAFNioG](https://user-images.githubusercontent.com/20683739/154956581-fbc2c359-241f-4dbc-a275-4ea74fdb1ff6.gif)

