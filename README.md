> **Moved:** this course now lives in [uw-platteville-ee-coursework](https://github.com/Hazem-AF-Younis/uw-platteville-ee-coursework/tree/main/digital/ee3770-digital-logic), with my other UW–Platteville coursework. This repository is archived.

# Digital logic labs (EE 3770, UW–Platteville, Fall 2016)

My lab reports and final project from EE 3770 Digital Logic and Design at the University of Wisconsin–Platteville. The labs move from gates on a breadboard to medium-scale integration (MSI) chips and then to Quartus II on an Altera board.

| Folder | What it is |
|---|---|
| [`lab1-combinational-logic/`](lab1-combinational-logic/) | Breadboarded circuits for a set of Boolean equations with AND, OR, NAND and NOR gates, checked against truth tables with an LED output. |
| [`lab2-two-bit-comparator/`](lab2-two-bit-comparator/) | A two-bit magnitude comparator designed from a truth table and Karnaugh maps: one output for A = B and one for A < B. |
| [`lab3-comparator-msi/`](lab3-comparator-msi/) | The same comparator rebuilt from MSI parts (an 8-to-1 multiplexer, a 3-to-8 decoder and a 4-to-1 multiplexer), with the Quartus II block diagram and simulation waveform. |
| [`lab4-two-bit-adder-seven-segment/`](lab4-two-bit-adder-seven-segment/) | Adds two two-bit numbers with a 4-bit full-adder chip and shows the sum on a common-cathode seven-segment display through a BCD-to-seven-segment decoder. |
| [`final-project-table-tennis-scorekeeper/`](final-project-table-tennis-scorekeeper/) | **Table tennis scorekeeper** (team project with Ryan Reistroffer, Danielle Hughes and Nick Gorichs). On an Altera DE1 board in Quartus II, buttons and a switch raise, lower or clear each player's score; counters hold the scores, VHDL blocks drive two seven-segment displays per player, and adders and comparators declare a winner once a player has at least 11 points and leads by two. |

## Author

Hazem Younis
