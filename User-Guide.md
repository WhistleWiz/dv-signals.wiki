This is a short guide to understanding the signaling rules for the default look of the signals provided by this mod.

# The Basics

Signals allow you to drive trains more safely, as they can warn you about the state of the track ahead of your train, preventing collisions and other types of accidents. Main signals control mainlines, while shunting signals control tracks within stations. Other types of signals may be present near relevant track points, like buffer stops.

This system is based on the Yugoslav system, itself based on the German one, as such it matches the location of DV. It doesn't have *all* features of the system however, as that would require manual signal placement for more complex rules, and gameifies some bits to make it easier to use in multiplayer (like the presence of semaphores on all junctions outside stations).

### Reserving Signals

The mod adds a new menu to the comms radio that allows reserving signals. Just point the laser at one, choose the duration, and the signal will be reserved, which means any other signal pointing towards these tracks will show a "Stop" aspect. Switches will also be aligned for you, preventing switch trailing.

### Mod Settings

* Custom Pack: choose signals from another mod instead of the default look.
* Enable Special Matching Path: enables the optional matching path aspects in signals. Disabling this will not show reds when a switch is set against you. It is not guaranteed this is implemented by other signal packs.
* Exit Signals on Storage Tracks: disable this to have shunting signals rather than exit signals on storage tracks of stations.

# Reading Signals

## Main Signals

Main signals are made of a black rectangle with rounded top and bottom. They're marked with a red and white stripped pole. These come in 3 variations, depending on where they are and what they can show:

* 3 lights (green, red, and yellow)
* 4 lights (yellow, red, green, and yellow)
* 5 lights (yellow, red, green, and 2x yellow)

| Aspect | Meaning |
| :----: | :-----: |
| <img width="48" alt="UI_M3_closed" src="https://github.com/user-attachments/assets/1160600d-251c-459d-bc60-95c7770639c0" /> <img width="48" alt="UI_M4_closed" src="https://github.com/user-attachments/assets/a1ed6220-8771-46cc-8279-0ad405d241c2" /> <img width="48" alt="UI_M5_closed" src="https://github.com/user-attachments/assets/d25fe196-3ef5-44c4-8f39-b17924ce5f73" /> | Stop. |
| <img width="48" alt="UI_M3_next_stop" src="https://github.com/user-attachments/assets/e42aef49-f2db-4bd1-8fd3-8a4a38e89ab4" /> <img width="48" alt="UI_M4_next_stop" src="https://github.com/user-attachments/assets/6a5fa4da-6ff9-4d28-a6bd-605a5ea07ecb" /> <img width="48" alt="UI_M5_next_stop" src="https://github.com/user-attachments/assets/dd683fe1-176e-4b04-91c0-9d7260101827" /> | Clear, expect stop. |
| <img width="48" alt="UI_M3_clear" src="https://github.com/user-attachments/assets/9057e5b4-27e2-4b8e-acf0-52958269aa0d" /> <img width="48" alt="UI_M4_clear" src="https://github.com/user-attachments/assets/40f95a68-22ed-4ae9-9382-31cd2daa5906" /> <img width="48" alt="UI_M5_clear" src="https://github.com/user-attachments/assets/fddab439-1720-4fef-b077-6729c13200d5" /> | Clear, expect clear. |
| <img width="48" alt="UI_M3_next_restricted" src="https://github.com/user-attachments/assets/9ad64f47-7ec8-480e-8911-3896a62db8a7" /> <img width="48" alt="UI_M4_next_restricted" src="https://github.com/user-attachments/assets/4ee47546-754a-411f-8645-ed6160a04fc9" /> <img width="48" alt="UI_M5_next_restricted" src="https://github.com/user-attachments/assets/28ac45a5-4734-4dc3-ae97-a240b7d770ea" /> | Clear, expect restricted speed. |
| <img width="48" alt="UI_M4_restricted_next_stop" src="https://github.com/user-attachments/assets/a84054fb-a620-43fc-ad0f-c266fcec00df" /> <img width="48" alt="UI_M5_restricted_next_stop" src="https://github.com/user-attachments/assets/9a7f77a1-7fe9-4f2e-856b-f73ab6fd60c6" /> | Restricted speed, expect stop. |
| <img width="48" alt="UI_M4_restricted" src="https://github.com/user-attachments/assets/c431975f-c1b8-4262-ac57-38bf43af7076" /> <img width="48" alt="UI_M5_restricted" src="https://github.com/user-attachments/assets/86ce4612-a865-409b-8c7a-6c542eecad2b" /> | Restricted speed, expect clear. |
| <img width="48" alt="UI_M4_restricted_next_restricted" src="https://github.com/user-attachments/assets/533be7f3-5317-4c8e-b6ab-2999164f7a47" /> <img width="48" alt="UI_M5_restricted_next_restricted" src="https://github.com/user-attachments/assets/93228f68-7a71-4fe7-8809-b816cf90a727" /> | Restricted speed, expect restricted speed. |
| <img width="48" alt="UI_M5_enter_restricted" src="https://github.com/user-attachments/assets/2d87289f-92c0-484a-a673-236ff58fc135" /> | Entry allowed into station, track may be obstructed, do not exceed 20km/h. |

### What is Restricted Speed?

This means at least 1 switch in your current path is set to its diverging branch. This usually means the lower speed branch, but may not always be the case.

### What is that final aspect?

The restricted entry aspect (red above flashing yellow) is shown only when the track into a station is occupied, and a reservation is made to allow entry. It is only ever shown by an entry signal. If the track is free, another, less restrictive aspect will be shown as usual.

>[!TIP]
> In case you are confused, remember:
> * A signal has 3 states: stop, clear, and restricted speed. This is shown in the top lights.
> * A signal can show which of the 3 states the next signal shows. This is shown in the bottom lights.

### Additional Indicators

| Indicator | Meaning |
| :-------: | :-----: |
| <img width="64" alt="UI_Distant_Board" src="https://github.com/user-attachments/assets/cd22bfbc-d946-4572-9252-89aa5403a927" /> | Signal acts as the distant signal for the next signal. Also present in all Distant Signals. |
| <img width="64" alt="UI_Distant_Short" src="https://github.com/user-attachments/assets/ec1e88c4-0238-4bac-a454-b23e8afc0cfb" /> | Distance to next signal is shorter than usual, exercise caution. |
| <img width="64" alt="UI_Cube_depart" src="https://github.com/user-attachments/assets/3c7d289e-9cfb-4a9a-bb4c-8f9099e0aa90" /> | Departure allowed. |
| <img width="64" alt="UI_Cube_TT_Yard" src="https://github.com/user-attachments/assets/310d3755-9804-4cc0-94b7-bb590f53812d" /> | Tracks set to [LETTER] yard. |
| <img width="64" alt="UI_Plate_TT_Name" src="https://github.com/user-attachments/assets/9a8f36d5-cffe-4bac-9214-a4dd69510933" /> | Signal name. |

## Distant Signals

Distant signals do not control any track by themselves, they can only show what the next signal is showing. They are made of a black rectangle with a rounded bottom, and flat top. They have a green and a yellow lamp. They're marked with a black and white stripped pole.

Repeater signals are similar, but they are placed much closer to the main signal they repeat, in places of poor visibility. They look like the regular distant signals, but with an extra white lamp below the others.

| Distant | Repeater | Meaning |
| :-----: | :------: | :-----: |
| <img width="48" alt="UI_D2_next_stop" src="https://github.com/user-attachments/assets/373ec272-29a8-4f92-9273-256fadb4cfce" /> | <img width="48" alt="UI_R3_next_stop" src="https://github.com/user-attachments/assets/ebfd4c01-8fa2-485a-b269-79fc335d0084" /> | Expect stop. |
| <img width="48" alt="UI_D2_clear" src="https://github.com/user-attachments/assets/967de867-d99d-4ae8-a176-d12ba77b4872" /> | <img width="48" alt="UI_R3_clear" src="https://github.com/user-attachments/assets/4a1eb2cd-0d59-455e-996a-ac10cc1c5ef7" /> | Expect clear. |
| <img width="48" alt="UI_D2_next_restricted" src="https://github.com/user-attachments/assets/7ffbbbc4-2f94-4662-975c-347d4338e955" /> | <img width="48" alt="UI_R3_next_restricted" src="https://github.com/user-attachments/assets/246f27dc-6c5e-4975-b383-53f680cf8aca" /> | Expect restricted speed. |

## Shunting Signals

These are usually dwarf signals, protecting switches inside stations. They have a red and a white lamp. At major tracks, you may see a larger shunting signal, with a blue stripped pole. Instead of a red and a white lamp, they have a blue and a white lamp.

Behaving in much the same way, but requiring normal trains to respect them, are the Spacing Signals. These are a made of a black rectangle with cut corners, and have 2 red lamps horizontal to eachother, and 2 white lamps diagonal to eachother.

| Shunting | Spacing | Meaning |
| :------: | :-----: | :-----: |
| <img width="48" alt="UI_S_stop" src="https://github.com/user-attachments/assets/24012463-1caf-40e4-b925-ea11b7ac1fc4" /> <img width="48" alt="UI_SB_stop" src="https://github.com/user-attachments/assets/389dffb0-c78f-472c-b523-919cd0fdf982" /> | <img width="80" alt="UI_SP_stop" src="https://github.com/user-attachments/assets/47b39171-7743-48bf-a66e-7591063130d4" /> | Stop. |
| <img width="48" alt="UI_S_clear" src="https://github.com/user-attachments/assets/d6cc6b58-d9ec-4872-b04b-ff4b82c2271b" /> <img width="48" alt="UI_SB_clear" src="https://github.com/user-attachments/assets/30d31324-cfc1-4714-80c8-9eed41d1d891" /> | <img width="80" alt="UI_SP_clear" src="https://github.com/user-attachments/assets/e7b33c22-3948-4926-9b0c-174acb6aaf7b" /> | Clear. |

## Old Signals

Certain areas of DV have not upgraded to the new colour light signals, which means you will find semaphores on them. Their aspects have the same meanings as the regular signals.

| Main Signal | Meaning |
| :---------: | :-----: |
| <img width="96" alt="UI_SM1_stop" src="https://github.com/user-attachments/assets/72522337-0645-46c9-9e3b-bbdbac79a6c2" /> | Stop. |
| <img width="96" alt="UI_SM1_clear" src="https://github.com/user-attachments/assets/41e15ae4-7fc3-419e-8a93-d14f777b584c" /> | Clear. |
| <img width="96" alt="UI_SM2_restricted" src="https://github.com/user-attachments/assets/24af9a4e-8a4d-48cd-ba64-0c0307d62499" /> | Restricted speed. |

| Distant Signal | Meaning |
| :------------: | :-----: |
| <img width="96" alt="UI_SD_next_stop" src="https://github.com/user-attachments/assets/94fe3ba7-dcd1-4a9b-9857-b2880c5ab92a" /> | Expect stop. |

| Shunting Signal | Meaning |
| :-------------: | :-----: |
| <img width="96" alt="UI_SS_stop" src="https://github.com/user-attachments/assets/a010131e-3724-450e-8a3f-cd98362ceb15" /> | Stop. |

## Misc Signals

There's a few other signals present in the world.

| Signal | Meaning |
| :----: | :-----: |
| <img width="80" alt="UI_BF_stop" src="https://github.com/user-attachments/assets/a1db20d2-dc04-48a2-a01d-df6241e51480" /> | Buffer stop. |
| <img width="24" alt="UI_ShuntEnd" src="https://github.com/user-attachments/assets/dd022768-d744-4cc6-a4e9-594fdc96c8f2" /> | Shunting movement limit. |
| <img width="80" alt="UI_T_stop" src="https://github.com/user-attachments/assets/d2d5a39a-1af0-414e-830c-0568f8eee157" /> | Stop, turntable disconnected. |
| <img width="80" alt="UI_T_clear" src="https://github.com/user-attachments/assets/53012c6a-6b68-4559-8d07-b9349834a392" /> | Turntable connected. |

# Signal Names

Signals are named with a simple convention, depending on what are.
* Block signals use a unique number.
* Entry signals use a letter, starting from A.
* Exit signals use a letter and a number, starting from the last entry signal, depending on which exits they can path to. All exit signals that can exit through the same track have the same letter, with increasing numbers. If a signal can path to multiple exits, the letter is increased once again.
  * If a station has entry signals A and B, the first exit signal is C#.
* Distant signals are named Ps`[SIGNAL]`, with `[SIGNAL]` being the main signal that controls them.
* Repeater signals are named Pp`[SIGNAL]`.
* Shunting signals, similar to block signals, just use a unique number.
* Spacing signals are named according to the track number, and a unique letter.

# Phone Reservation

Before station entry signals, you can find an phone box marked with a **T** character, next to the tracks.

<img width="192" alt="phone" src="https://github.com/user-attachments/assets/d8d065b5-54a0-48e6-a421-3628e989d664" />

When you interact with it, you can reserve the entry signal for 60 seconds. If the reservation is a success, it will ring once. If the reservation fails, it will ring thrice. When interacting with the phone box and a reservation for the signal already exists, it will be cleared, and the phone will ring twice. Reserving through these is the same as reserving with the comms radio.