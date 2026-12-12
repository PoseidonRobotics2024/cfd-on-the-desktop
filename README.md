# CFD on the Desktop: A Practical Guide for Small Robotics Teams

**A free audiobook and companion PDF about running computational fluid dynamics (CFD) on one desktop computer.**

[![Cover: CFD on the Desktop](assets/cover.jpg)](https://poseidonrobotics2024.github.io/cfd-on-the-desktop/)

**[Listen and download on the book's web page](https://poseidonrobotics2024.github.io/cfd-on-the-desktop/)** · [PDF (1.7 MB, 57 pages)](book/CFD_on_the_Desktop_v2.pdf) · [Release v2.0 (full M4B, MP3 parts, chapter zip)](https://github.com/PoseidonRobotics2024/cfd-on-the-desktop/releases/tag/v2.0)

## What it is

Can a single Linux desktop, running free and open-source software with an AI assistant doing much of the setup work, stand in for the expensive commercial CFD packages that large companies use? If it can, where does it fall short, and what do you have to do before you can trust the answers?

This book works through that question using a real public benchmark, the Potsdam Propeller Test Case (SVA Potsdam, SMP'11 workshop), run on one Ryzen desktop with OpenFOAM. The benchmark runs are simulation results compared with the published experiment, not a tank test. The book reports them with their caveats, including the parts that did not go well. It covers CFD fundamentals, how solvers and turbulence models work, how to set up propeller and thruster simulations, where errors come from, how OpenFOAM, Ansys Fluent/CFX, STAR-CCM+ and other approaches compare, costs, and a practical getting-started guide.

It is an educational overview, not a validation report or a buying guide. Validate your own cases against measurements or trusted reference data before relying on any result.

## Who it is for

Engineers at small robotics and hardware companies who do not have a full-time CFD analyst, and who want to understand CFD well enough to decide whether to buy a commercial license, whether to trust a number an AI assistant gives them, and how to set up a workflow that will not burn them. The narration avoids reading equations aloud, so it works in the car or the shop. The PDF adds the tables, figures, checklist and a full list of sources with links.

## Listen and download

Total narration: about 2 h 10 min.

| # | Chapter | Length | Links |
|---|---|---|---|
| 1 | Introduction: Why This Book, and Who It Is For | 5:56 | [Listen](https://poseidonrobotics2024.github.io/cfd-on-the-desktop/#chapter-1) · [MP3](chapters/01_Chapter_One.mp3) |
| 2 | What CFD Is | 10:59 | [Listen](https://poseidonrobotics2024.github.io/cfd-on-the-desktop/#chapter-2) · [MP3](chapters/02_Chapter_Two.mp3) |
| 3 | How Solvers Work | 16:05 | [Listen](https://poseidonrobotics2024.github.io/cfd-on-the-desktop/#chapter-3) · [MP3](chapters/03_Chapter_Three.mp3) |
| 4 | Setting Up Propeller and Thruster Simulations | 14:21 | [Listen](https://poseidonrobotics2024.github.io/cfd-on-the-desktop/#chapter-4) · [MP3](chapters/04_Chapter_Four.mp3) |
| 5 | Where Errors Come From | 10:58 | [Listen](https://poseidonrobotics2024.github.io/cfd-on-the-desktop/#chapter-5) · [MP3](chapters/05_Chapter_Five.mp3) |
| 6 | A Worked Benchmark: The Potsdam Propeller on One Desktop | 15:20 | [Listen](https://poseidonrobotics2024.github.io/cfd-on-the-desktop/#chapter-6) · [MP3](chapters/06_Chapter_Six.mp3) |
| 7 | OpenFOAM: The Open Toolbox | 12:27 | [Listen](https://poseidonrobotics2024.github.io/cfd-on-the-desktop/#chapter-7) · [MP3](chapters/07_Chapter_Seven.mp3) |
| 8 | The Ansys Family: Fluent and CFX | 11:42 | [Listen](https://poseidonrobotics2024.github.io/cfd-on-the-desktop/#chapter-8) · [MP3](chapters/08_Chapter_Eight.mp3) |
| 9 | STAR-CCM+, SolidWorks Flow Simulation, and Other Approaches | 10:43 | [Listen](https://poseidonrobotics2024.github.io/cfd-on-the-desktop/#chapter-9) · [MP3](chapters/09_Chapter_Nine.mp3) |
| 10 | Cost, Learning, Support, Scaling, and the AI-Assisted Desktop | 13:31 | [Listen](https://poseidonrobotics2024.github.io/cfd-on-the-desktop/#chapter-10) · [MP3](chapters/10_Chapter_Ten.mp3) |
| 11 | Getting Started with an AI-Assisted Desktop CFD Workflow | 8:31 | [Listen](https://poseidonrobotics2024.github.io/cfd-on-the-desktop/#chapter-11) · [MP3](chapters/11_Chapter_Eleven.mp3) |

Other formats:

- **[PDF, 57 pages](book/CFD_on_the_Desktop_v2.pdf)** with figures, tables, a printable checklist and hyperlinked references
- **[Full audiobook (M4B, with chapter markers)](https://github.com/PoseidonRobotics2024/cfd-on-the-desktop/releases/download/v2.0/CFD_on_the_Desktop_v2.m4b)** for audiobook apps
- **MP3 parts (5 files):** [1](https://github.com/PoseidonRobotics2024/cfd-on-the-desktop/releases/download/v2.0/CFD_on_the_Desktop_v2_Part1_of_5.mp3) · [2](https://github.com/PoseidonRobotics2024/cfd-on-the-desktop/releases/download/v2.0/CFD_on_the_Desktop_v2_Part2_of_5.mp3) · [3](https://github.com/PoseidonRobotics2024/cfd-on-the-desktop/releases/download/v2.0/CFD_on_the_Desktop_v2_Part3_of_5.mp3) · [4](https://github.com/PoseidonRobotics2024/cfd-on-the-desktop/releases/download/v2.0/CFD_on_the_Desktop_v2_Part4_of_5.mp3) · [5](https://github.com/PoseidonRobotics2024/cfd-on-the-desktop/releases/download/v2.0/CFD_on_the_Desktop_v2_Part5_of_5.mp3)
- **[All 11 chapters as a zip](https://github.com/PoseidonRobotics2024/cfd-on-the-desktop/releases/download/v2.0/CFD_on_the_Desktop_v2_chapters_mp3.zip)**
- All files are also on the [Release v2.0 page](https://github.com/PoseidonRobotics2024/cfd-on-the-desktop/releases/tag/v2.0)

## About the AI narration

The narration uses an AI-generated voice: [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) (open source, Apache-2.0 license), voice "af_heart". The text was drafted with the help of AI assistants and reviewed by people. The audiobook opens with a spoken note saying so.

## License and credit

© Poseidon Robotics 2026. Licensed under the [Creative Commons Attribution 4.0 International license (CC BY 4.0)](LICENSE). You may share and adapt the book, including commercially, as long as you give appropriate credit, link to the license, and indicate if you made changes.

Suggested credit: *"CFD on the Desktop: A Practical Guide for Small Robotics Teams," Poseidon Robotics, 2026, CC BY 4.0.*

Product names are trademarks of their owners; no endorsement is implied.

**Poseidon Robotics — [poseidonrov.com](https://poseidonrov.com)**
