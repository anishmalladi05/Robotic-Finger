# Robotic Finger

A fully 3D printed robotic finger. Pulling the cord curls the finger closed, and the springiness of the **TPU joints** opens it back up on its own. The TPU and PLA are printed **together in the same print**, so there is nothing to assemble.

I made it because it's the first step toward building a full robotic hand!

---

## How it works
- **Rigid segments (PLA):** the bones of the finger.
- **Flexible joints (TPU):** act as hinges *and* springs. Bend them and they want to straighten back out.
- **Pull cord (TPU):** a printed cord runs along the outside of the finger. Pulling it curls the finger closed; letting go lets the TPU joints spring it open.
- **Beam interlocking:** the TPU and PLA are interlocked where they meet so they don't rip apart when you pull hard. Without it, the parts just separated under force.

---

## Bill of Materials

| # | Item | Qty | Link | Price (USD) |
|---|------|-----|------|-------------|
| 1 | PLA filament (Bambu PLA Matte, or any PLA) | small amount | [Bambu Lab](https://us.store.bambulab.com/products/pla-matte) | ~$20 / spool |
| 2 | TPU filament (95A or similar) | small amount | any TPU | ~$25 / spool |
| | **Total (parts)** | | | **~$45** |
| — | Multi-material 3D printer that can print PLA + TPU in one print (tool – I used a Bambu Lab H2D) | 1 | [Bambu Lab](https://bambulab.com/en-us/h2d) | — |

*Prices are approximate. The BOM is also in [`BOM.CSV`](BOM.CSV).*

> **No multi-material printer?** You can print the PLA and TPU parts separately and glue them, but the beam-interlocked single print is a lot stronger.

---

## Files
```
CAD/
├── Robotic Finger v2.f3d          → Fusion 360 source
├── Robotic Finger v2.step         → STEP (any CAD program)
├── Robotic Finger v2 final.stl    → mesh
└── Robotic Finger v2 final.3mf    → ready-to-print Bambu Studio project (materials already assigned)
```

---

## Printing
1. Open `Robotic Finger v2 final.3mf` in Bambu Studio (materials are already assigned).
2. Make sure the joints and cord are set to **TPU** and the segments to **PLA**.
3. Print with supports where the project has them.

---

## Assembly
1. Take the print off the build plate.
2. Carefully remove the supports. Be gentle around the TPU joints.
3. Bend each joint a few times to loosen it up.
4. Pull the cord to close the finger, then let go and watch it spring back open!

---

## Images
<img width="534" height="369" alt="Screenshot 2026-08-23 at 11 14 22 AM" src="https://github.com/user-attachments/assets/c36a9127-c665-4cfd-a5a7-42ebed300ec3" />
<img width="440" height="493" alt="Screenshot 2026-08-23 at 11 14 06 AM" src="https://github.com/user-attachments/assets/6f172592-d932-4d0d-8ffa-5a325e45763d" />
<img width="708" height="530" alt="Screenshot 2026-08-23 at 11 04 02 AM" src="https://github.com/user-attachments/assets/0b1128b3-e82f-4f5b-b79b-697a1a4b9bf4" />
