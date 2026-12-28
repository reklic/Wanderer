# Wanderer

**A fantasy action RPG in development for iPhone** · Unity 6 · C# · URP

![An armored traveler on the path through the meadow](images/meadow.jpg)

I want the player to know what the knight is carrying just by looking at his silhouette. Draw a sword and the scabbard stays on the belt. Lift the shield and you can see the hook on the pack. Switch to the greatsword and the whole stance changes.

## From Meshy to Unity

I used [Meshy](https://www.meshy.ai/) to create the base character and separate equipment pieces, including the swords, shield, cowl and cape.

![The base character in Meshy beside textured and untextured equipment models](images/meshy-workflow.webp)

Once I brought the rigged character into Unity, the challenge was getting the equipment to move with the body. A run that looked natural in a shirt pushed the forearms through the shoulder plates in heavy armor. I adjusted the elbow bend during the stride and checked it from both sides.

| Dawnward armor | Shield on the pack | Greatsword scabbard |
| --- | --- | --- |
| ![Front view of the layered armor](images/dawnward.jpg) | ![The shield and cape at the crossing](images/crossing.jpg) | ![Side view of the greatsword harness](images/scabbard.jpg) |

## Two ways to fight

Holding guard with the shield keeps the knight facing the target while he circles it. The greatsword takes both hands and has a longer, wider swing.

| One-handed cut | Shield guard | Heavy strike |
| --- | --- | --- |
| ![Sword cut](images/slash.jpg) | ![Blocking](images/guard.jpg) | ![Greatsword swing](images/greatsword.jpg) |

The combat studies above show the original training ground. The current practice ring sits beyond the stone arch.

![The new practice arena north of the crossing](images/arena.jpg)

## Development notes

Meshy helped me create 3D assets, Mixamo supplied base animations, and I used ChatGPT to help write and iterate on C# gameplay and animation code. The gameplay screenshots were captured in the Unity Editor.

**Next up** — Test combat timing against a moving opponent and profile the game on iPhone.

This repository contains the public showcase only. The Unity project, game code and source models remain private.
