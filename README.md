# Robotic Finger

A fully 3D printed robotic finger and the first step toward a full robotic hand. Pulling the cord curls the finger closed, and the TPU joints spring it back open when you let go. The PLA segments and TPU joints come off the printer as one part, so there is nothing to assemble.

## Demo

[Watch the demo video](Finger-Demo.mp4)

## How it works

- **Segments (PLA):** the rigid "bones" of the finger.
- **Joints (TPU):** act as both hinges and springs, so the finger returns to straight on its own.
- **Pull cord (TPU):** printed along the outside of the finger. I first tried running a cord through the inside, but an external cord was easier to work with.
- **Beam interlocking:** the TPU and PLA are interlocked where they meet. Without it, the two materials pulled apart under load.

## Bill of Materials

| Item | Qty | Source | Price (USD) |
|------|-----|--------|-------------|
| PLA filament (Bambu PLA Matte) | small amount | [Bambu Lab](https://us.store.bambulab.com/products/pla-matte) | ~$20 / spool |
| TPU filament (Bambu TPU 95A HF) | small amount | [Bambu Lab](https://us.store.bambulab.com/products/tpu-95a-hf) | $41.99 / spool |
| **Total** | | | **~$62** |

Tool used: a printer that can print PLA and TPU in the same job. I used a Bambu Lab H2D ([link](https://bambulab.com/en-us/h2d)). With a single-material printer you could print the parts separately and glue them, but the interlocked single print is much stronger. The BOM is also in [`BOM.CSV`](BOM.CSV).

## Files

- `CAD/Robotic Finger v2.f3d` - Fusion 360 source
- `CAD/Robotic Finger v2.step` - STEP
- `CAD/Robotic Finger v2 final.stl` - mesh
- `CAD/Robotic Finger v2 final.3mf` - Bambu Studio project with materials already assigned

## Printing and assembly

1. Open `Robotic Finger v2 final.3mf` in Bambu Studio. The joints and cord are set to TPU and the segments to PLA.
2. Print with the supports included in the project.
3. Remove the supports carefully, especially around the TPU joints.
4. Flex each joint a few times to loosen it, then pull the cord to test it.

## Images

<img width="534" height="369" alt="Robotic finger" src="https://github.com/user-attachments/assets/c36a9127-c665-4cfd-a5a7-42ebed300ec3" />
<img width="440" height="493" alt="Robotic finger" src="https://github.com/user-attachments/assets/6f172592-d932-4d0d-8ffa-5a325e45763d" />
<img width="708" height="530" alt="Robotic finger" src="https://github.com/user-attachments/assets/0b1128b3-e82f-4f5b-b79b-697a1a4b9bf4" />
