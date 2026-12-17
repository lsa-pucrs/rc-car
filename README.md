# Tarmo5 — 3D Printed RC Car

By [Marco Antônio De Carli Rodegheri](https://github.com/MarcoRodegheri) | LSA - Autonomous Systems Laboratory (Laboratório de Sistemas Autônomos) at PUCRS

![Assembled Tarmo5](images/Tarmo5.jpeg) 

This project unifies and improves the **3D Printed RC Car Tarmo5**, originally designed by **Engineering Nonsense**: a fully 3D printed RC car capable of exceeding 60 km/h, designed to be printed in PLA and TPU.

I gathered improvements that other creators had made for the Tarmo5, such as reinforced parts, combined them into a single project, and added some improvements of my own.

## Table of Contents

- [About the project](#about-the-project)
- [Redesigned parts](#redesigned-parts)
- [Assembly tips](#assembly-tips)
- [How to use - LSA](#how-to-use---lsa)
- [Future ideas](#future-ideas)
- [Credits and other creators' projects](#credits-and-other-creators-projects)
- [Personal notes](#personal-notes)
- [Acknowledgments](#acknowledgments)

---

## About the project

This build is based on the [Engineering Nonsense project](https://www.printables.com/model/348623-3d-printed-rc-car-tarmo5/files), and the assembly follows his [video tutorial series](https://www.youtube.com/watch?v=cUGfVkaP9bc&list=PLaiGNg1YBwrozUtk9eJII2MJNWrulZJaS). The author also provides a [spreadsheet listing the required mechanical and electronic components](https://docs.google.com/spreadsheets/d/1FiaM-m8IiTzrS4ObYQ_3iOpfYhyfHyuPomcQWNm2htU/edit?gid=0#gid=0).

To make the assembly easier, I created a spreadsheet that brings together and organizes every part the project needs: printed, mechanical and electronic. It is meant to serve as your guide throughout the build. I also put together a folder containing every 3D printed part, so you don't have to download files from several different creators.

Since the tutorial is split into parts, the spreadsheet and the 3D parts folder follow the same structure: each part contains everything needed for that stage of the build.

### Spreadsheet

The spreadsheet is organized into the following columns:

| Column | Description |
|---|---|
| **Tutorial Part** | The part of the assembly tutorial the item belongs to. **P18** has no tutorial, since the body shell is not part of the original design and is entirely optional (other creators' projects are a good reference). |
| **#** | The item's number within its part. |
| **Parts** | Name of the part or component. Some 3D parts have unusual names because I kept the names used by their original creators, which makes them easier to find if you need to look them up. |
| **Type** | Part type: 3D printed, mechanical or electronic. |
| **3D part** | Whether the part is *original* (designed by the creator), *reinforced* (improved by another creator) or *redesigned* (modified by me). |
| **Missing** | Mark the parts that still need to be printed or purchased. |
| **Done** | Mark the parts that have already been printed or purchased. |
| **QTY** | Quantity required. A single number (e.g. `2`) means the part is only used in that stage. Two numbers (e.g. `2 / 4`) mean: quantity used in that stage / total quantity required for the whole project. |
| **Ideal material** | Whether the printed part should be made in TPU or PLA. |
| **Link** | Where to buy the mechanical and electronic components (same links provided by the original creator). |

### Folder

The folder is organized by tutorial part and contains every `.stl` file needed for each stage and for the complete project. Files are numbered and named to match the spreadsheet.

### Tutorial

- [Tarmo5 assembly playlist — Engineering Nonsense (YouTube)](https://www.youtube.com/watch?v=cUGfVkaP9bc&list=PLaiGNg1YBwrozUtk9eJII2MJNWrulZJaS)

---

## Redesigned parts

I redesigned some parts to adapt them to the materials we had available, and to make them work more reliably.

- **FRONT WHEEL SPACER TIGHT FIT - C10:** tightened the fit, since the original spacers didn't hold firmly and left the parts loose.
- **PINION GEAR - C08:** now mounts directly onto the motor, transferring torque straight from it. With the original design, the printed gear often slipped on the motor shaft and the car wouldn't move.
- **FRONT AXLE EXTENDED - C09:** the wheels we used were too small, so the front bearing hub rubbed against the wheel and kept it from turning. Extending the front axle solved the problem.
- **END CHASSIS - B06:** added clearance around the threaded rods, since the original dimensions didn't leave enough room to tighten the nuts properly.
- **Skull** (`Front_skull_mount_v3_M4`, `M4_screw_cap`, `Skull_front`, `Skull_front_LSA_PUCRS`, `LSA_PUCRS_logo`, `Skull_back`, `Skull_back_LSA_PUCRS`, `Top_connector` and `Side_connector`): I redesigned every part of the body shell to make it smaller. The parts are the same, only scaled to the new dimensions (a purely aesthetic change). I also made a version of the body featuring the LSA logo for the lab.

---

## Assembly tips

- Improvising with what you have works well — a bit of creativity goes a long way.
- Use a drill to open up space where needed, or to widen holes if you are using larger screws.
- Use threaded metal inserts if you need smaller screws.
- For parts that need to be held very firmly in the plastic, heat the nuts or screws so they slightly melt the plastic as you press them in. This works really well.
- I added extra nuts in several places to secure screws and parts, since some of them kept falling off or coming loose.
- Use a **metal-gear servo**. I broke two servos with plastic gears, and steering is noticeably better with metal ones.
- If your tires aren't pre-glued to the wheels, glue them with super glue. The motor had so much power that the tires were slipping off the rims. Also drill a small vent hole in each wheel with a needle or something similarly thin.

---

## How to use - LSA

1. Take the lab's **FrSky** transmitter (the box labeled "RC Car") and select the **RC car** profile. It will connect to the car automatically.
   - The **left** stick controls steering and the **right** stick controls throttle. This is reversed from the usual layout, because the throttle getting stuck at full power caused some accidents.
2. Install a battery (I used a **3S 11.1V 5200mAh LiPo**), connect the power cable and turn the car on using the switch on the side.
3. Have fun :)

---

## Future ideas

- Print the body shell (only the skull itself is still missing). Print both halves, then glue them together along with the connectors on the inside.
- Mount a camera on the car for virtual tours. A Raspberry Pi was suggested for this, and there is extra room inside the body shell to mount components.
- Fine-tune the steering alignment. I cut the **steering link** (which connects the servo to the wheel) in half and joined the two halves with a threaded rod, because I couldn't get the car to track perfectly straight: it always pulls slightly to one side. To adjust it, loosen the wheel screw and rotate the steering link. This lengthens or shortens the link, straightening the wheel — similar to adjusting the toe on a real car. That said, it isn't really a problem; the car drives very well as it is.

---

## Credits and other creators' projects

This project would not have been possible without the work of these creators. Every part that I did not redesign comes from one of the following:

- [3D Printed RC Car Tarmo5 — Engineering Nonsense](https://www.printables.com/model/348623-3d-printed-rc-car-tarmo5/files)
- [Tarmo5 Mods — Reinforce all the frequently breaking parts](https://www.printables.com/model/424220-tarmo5-mods-reinforce-all-the-frequently-breaking-/files)
- [Tarmo5 Skull Body Reinforced (without or with FPV cam)](https://www.printables.com/model/459407-tarmo5-skull-body-reinforced-without-or-with-fpv-c/files)
- [Tarmo5 Skull Body Mount](https://www.printables.com/model/387800-tarmo5-skull-body-mount/files)
- [Tarmo5 Cover Body Skull and Wing](https://www.printables.com/model/477310-tarmo5-cover-body-skull-and-wing/files)
- [Tarmo5 Ultra Beefed Up Torque Dampers](https://www.printables.com/model/965272-tarmo5-ultra-beefed-up-torque-dampers/files)

---

## Personal notes

I wasn't able to print the body shell, since ABS was the only filament we had and the prints kept failing.

Most of the car was printed in PETG, with a few parts in PLA and ABS.

This was my first project at the LSA. I started with no experience in 3D printing or anything related, and learned a great deal along the way. It may look like a simple project, but getting it to work 100% — and fixing every problem that came up — is much harder than it seems. My task was to bring the car back to life, as it was broken and no longer working: I had to reprint 38 parts (75% of the car) and could only salvage 13 (25%), in addition to the improvements and additions described above.

The car is a lot of fun to drive once it's finished! I only got to drive it inside the lab, so I couldn't measure its top speed — it should reach around 64 km/h.

---

## Acknowledgments

I would like to thank **Professor Anderson Roberto Pinheiro Domingues, PhD,** for the opportunity to work at the LSA on this project and to grow along the way. Through this project I truly discovered which field of computing I'm passionate about. Professor, you have been very important to me. Thank you!

I would also like to thank the LSA team, who were with me throughout the project and helped me develop it.
