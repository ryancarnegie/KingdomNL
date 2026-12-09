# KingdomNL

A 2D side-scrolling prototype in Unity, inspired by the look and feel of *Kingdom: New Lands*: a knight on horseback riding through a layered pixel-art forest, with the scene reflected in water below.

<img width="1064" alt="KingdomNL gameplay: knight on horseback in a parallax pixel-art forest with water reflection" src="https://github.com/user-attachments/assets/68673510-a68a-4f0f-9ec0-5bf4d7499f7d" />

## Features

- **Parallax scrolling:** each background layer moves at its own speed relative to the camera, so the forest has depth.
- **Custom water reflection shader:** a hand-written HLSL shader for URP 2D that mirrors the scene around the waterline, adds animated ripples, and fades into a deep-water tint the further down it goes.
- **Animated player:** idle, walk and gallop animations from a sprite sheet, with the knight flipping to face the direction of travel.
- **Smooth camera:** follows the player horizontally with adjustable lag.
- **Pixel-perfect rendering** through Unity's Pixel Perfect Camera.

## Controls

| Key | Action |
|---|---|
| `A` / `←` | Move left |
| `D` / `→` | Move right |
| `Shift` | Gallop (run) |

## How it works

| Script | What it does |
|---|---|
| `PlayerMove.cs` | Reads the keyboard through Unity's new Input System and moves the player at walk or run speed. |
| `Parallax.cs` | Offsets a background layer by a fraction of the camera's movement: `0` moves with the ground, `1` stays fixed to the camera. |
| `CameraFollow.cs` | Eases the camera toward the player's x position every frame. |
| `WaterLine.cs` | Works out where the top of the water sprite sits on screen and passes it to the shader, so the reflection lines up at any camera position. |
| `WaterReflection.shader` | Samples URP's camera sorting-layer texture, flips it around the waterline, distorts it with time-based sine ripples, then tints and fades it with depth. |

## Development

The project was built step by step. These shots show it at each stage:

**Starting scene**

<img width="1064" alt="Starting scene" src="https://github.com/user-attachments/assets/f3d371bd-1bd0-4796-a368-90de8f2c4e26" />

**Parallax background**

<img width="769" alt="Parallax background layers" src="https://github.com/user-attachments/assets/a649d7f4-d07f-42cb-a59a-b8b1272e528e" />

**Water reflection added**

<img width="679" alt="Water reflection shader" src="https://github.com/user-attachments/assets/bcee769a-9a1a-4fbc-ae66-1bcbc60de7e7" />

**Animated knight sprite added**

<img width="683" alt="Animated knight on horseback" src="https://github.com/user-attachments/assets/68673510-a68a-4f0f-9ec0-5bf4d7499f7d" />

## Running it

1. Install **Unity 6** (built with `6000.6.5f1`) through Unity Hub.
2. Clone the repo and open the folder in Unity Hub (**Add → Add project from disk**).
3. Open `Assets/Scenes/SampleScene.unity` and press **Play**.

## Roadmap

- Coins and a purse, the core *Kingdom* mechanic
- Building and upgrading structures with coins
- Day/night cycle

## Tech

Unity 6 · C# · Universal Render Pipeline (2D) · HLSL · Unity Input System

## Credits

- **Forest background:** *Free Pixel Art Forest* by [Eder Muniz](https://edermunizz.itch.io/)
- **Haunted Forest background:** *Haunted Forest Parallaxing Background* by ARTIST NAME (add link)
- **Knight and horse sprites:** *Knight and Horse* by ARTIST NAME (add link)

All code is my own. This is a learning project inspired by *Kingdom: New Lands* and is not affiliated with its developers.

