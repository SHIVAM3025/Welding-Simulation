# WeldLab - Virtual Welding Simulator

A welding simulator for students and instructors that runs in a web browser. Set up a joint, weld it, inspect it, break it, and see why it failed. There is nothing to install, and it works offline.

**[Open the simulator](https://shivam3025.github.io/Welding-Simulation/WeldLab_Simulator.html)**

## What you can do

- **Start quickly:** Run weld, Instant result and Suggest stay in a bar at the top of the Simulator, with the score of the last weld and a list for jumping to any part of the page. The **Help** button shows the first steps and a one-minute tour. An animated weld is timed by the clock (about six seconds, longer only on a very slow computer) and can be skipped. The layout adapts to laptops, projectors, tablets and phones.
- **Weld:** choose the process, materials, joint type and dimensions, then set the parameters and run the weld. You can also weld by hand with the mouse and get a score for steadiness. A workshop check warns when a setting is outside normal practice. For MIG/MAG, a line above the weld view names the metal transfer mode (short-circuiting, globular, spray or pulsed); open it to see the transfer in slow motion and your setting on a current-voltage map.
- **Read the result:** see the weld quality report, with a cause and a cure for each defect, plus the cross-section, the process window and the thermal cycles. Click anywhere on the plate to read its temperature.
- **Inspect:** rotate the joint in 3D and cut it open. Try simulated X-ray, ultrasonic, dye penetrant and magnetic particle tests.
- **Break it:** run tensile, bend and fatigue tests.
- **Study:** map the operating window for two settings at once, see how many welds stay sound when settings drift, compare every process on the same joint, and mix your own shielding gas (argon, CO2, oxygen, helium).
- **Learn:** follow a three-level course with 31 guided labs, failed-weld case files, a spot-the-defect challenge, a quiz, a timed mock test, a printable formula sheet, a welding-positions trainer, a weld symbol trainer (ISO 2553 and AWS A2.4), a filler-metal code reader, an English-Hindi glossary, and a library of ten processes that are not simulated (seam, projection, flash butt, stud, thermit, electroslag, ultrasonic, explosive and diffusion welding, brazing and soldering) with labelled sketches.
- **Set a class test:** print a question paper with an answer key from the question bank; the paper number fixes the questions, so the same paper can be printed again.
- **Practise a test:** weld qualification-style test coupons by hand and have them examined.
- **Calculate:** weld strength (machine-design methods), preheat from the steel's composition, the weld metal needed by each edge preparation (V, double-V, U, double-U), a Schaeffler chart for stainless and dissimilar joints (filler choice and dilution), the power source and arc operating point with exam-style working, MIG arc self-regulation, and workshop calculators for electrodes, gas cylinders, wire, cables, duty cycle and inch units.
- **Auto lab:** let WeldLab run welding experiments by itself, offline, and feed the best settings it finds back into the simulator.
- **Record:** print lab reports, a pWPS and progress records, and export runs to CSV. Instructors can collect progress files and set assignments.

### Processes covered

| Group | Processes |
|---|---|
| Arc | SMAW (stick), GMAW (MIG/MAG, standard and pulsed), FCAW (flux-cored, gas-shielded and self-shielded), SAW (submerged arc), GTAW (TIG), plasma arc |
| Gas and resistance | Oxy-acetylene, resistance spot |
| Solid-state | Rotary friction, friction stir |
| High-energy beam | Laser beam, electron beam |

## Use it offline

1. Click **Code > Download ZIP** at the top of this page and unzip the file.
2. Open `WeldLab_Simulator.html` in your browser.

Keep the `images` folder beside the HTML file so the photographs show. If any are missing, run `Download_Photos.bat` once on a Windows PC with internet.

Course progress and Auto lab results are saved in your browser on that computer. To move course progress to another computer, use **Save my progress to a file** in the Course tab.

## Files

| File | Purpose |
|---|---|
| `WeldLab_Simulator.html` | The complete simulator |
| `images/` | Reference photographs of real welds, defects and fractures |
| `Download_Photos.bat` | Downloads missing photographs (Windows) |

## Limits

WeldLab is a teaching model. Its results are simplified estimates, not calibrated inspection results. Do not use them to qualify a welding procedure or to approve a real weld. Follow your instructor and workshop safety rules for real welding.

## Photo credits

The photographs come from Wikimedia Commons and remain under their own licences. Each card in the simulator's **Real photos** tab links to the photo's source page, author and licence.
