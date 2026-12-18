This is a guide that documents templates, original textures, and guides/pro-tips for reskinning various parts of Puck. This is mostly intended to help people who are going to use TRL to reskin their game, but has a few tips for advanced stuff using UABEA.

# Sticks
[Puck stick textures](https://github.com/ckhawks/PuckAssets/tree/main/sticks)
## Attacker Stick
2048W x 2048H pixels

![stick_attacker_uv](https://github.com/user-attachments/assets/77d00a00-7b61-4d65-9e1b-a7cdae5874d5)

## Goalie Stick
2048W x 2048H pixels

![stick_goalie_uv](https://github.com/user-attachments/assets/2cb3f950-a24f-4e9f-880e-4ff804c7da70)

### Advanced
If you want to do holographic stuff, you would have to use UABEA still; this cannot be done in TRL yet.
***

# Jerseys
## Torso

![torso_uv](https://github.com/user-attachments/assets/edd473e3-194b-4323-bb26-1d57951b21dd)

Torso jersey template and sample texture by literallyruben

![jersey_torso_whalers_8](https://github.com/user-attachments/assets/b7542460-7bbf-490f-b1ca-0cf311c393cc)
![jersey_torso_whalers_4](https://github.com/user-attachments/assets/fe9177d2-e8fd-4d42-8d71-2c089d699a89)


## Groin

![groin_uv](https://github.com/user-attachments/assets/80837e07-b6a0-4d53-b889-96b5719f15fb)
Groin texture by YODEADGUY

![Bruins-Home-groin](https://github.com/user-attachments/assets/bf901311-6693-4a99-ae61-401653efdffc)


***
## Helmet and Goalie Neck Shield
<img width="1024" height="1024" alt="helmet_uv" src="https://github.com/user-attachments/assets/b076d840-0ffa-4e27-89bc-eb29fe224a35" />
<img width="1024" height="1024" alt="shield_uv" src="https://github.com/user-attachments/assets/8d925f5c-b858-47b3-926c-ef715acafbad" />
The neck shield UV map is terrible. It also has some spots in the bottom left corner of the texture.


***
# Pucks
512W x 512H pixels

[Puck original textures](https://github.com/ckhawks/PuckAssets/tree/main/puck)

![puck_uv](https://github.com/user-attachments/assets/6ca92554-4a1e-4a99-998b-18430126fc36)

***
# Ice
8192W x 4096H pixels

![hockey_rink](https://github.com/user-attachments/assets/1347e1ac-5b41-4e96-a2cc-59a90473b211)

***
# Stick Tape
As of Puck B1676, the game winds stick tape around the stick in code, so tape reskins work differently. The old per-part tape reskins (`tape_attacker_blade`, `tape_attacker_shaft`, `tape_goalie_blade`, `tape_goalie_shaft`) are no longer supported, and TRL skips them when it loads your packs.

A tape reskin now uses the `tape` type. It is one square image, printed on the tape like a pattern on a roll:
- One image = one tape width (8.6 cm). It repeats along the whole length of the tape.
- The left and right edges meet, so make the image tile left to right.
- The top and bottom edges are the edges of the tape.
- On the spiral, each lap covers the top 35% of the lap before it. Keep important art in the bottom 65%; the top only shows on the end wraps and the last lap.
- Square PNG, 512W x 512H up to 2048W x 2048H pixels. Colours show as drawn.

One `tape` reskin can be picked for any tape slot in TRL: skater or goalie, blade or shaft, either team. TRL keeps the stick's normal tape shape (the spiral, the knob and the end wraps) and only changes what is printed on it. Players need to own at least one tape in Puck to use TRL tapes.

![tape_template](https://raw.githubusercontent.com/wiki/ckhawks/ToastersReskinLoader/tape_template.png)


***
# Leg Pads
1024W x 1024H pixels
<img width="1024" height="1024" alt="leg_pad_uv" src="https://github.com/user-attachments/assets/109b831f-2b3b-4936-a6d8-d61ead853e35" />
