🇹🇷 Türkçe: [README.md](README.md)

# Claude and SolidWorks: a diary of teaching CAD to an AI agent

<p>
  <img src="https://img.shields.io/badge/SolidWorks-2024%20SP1-c8102e" alt="SolidWorks 2024 SP1">
  <img src="https://img.shields.io/badge/experiments-57-2b6cb0" alt="57 experiments">
  <img src="https://img.shields.io/badge/mechanisms-19-2f855a" alt="19 mechanisms">
  <img src="https://img.shields.io/badge/models-STEP%20%C2%B7%20STL%20%C2%B7%20SLDPRT-6b46c1" alt="STEP, STL, SLDPRT">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-CC%20BY%204.0-lightgrey" alt="CC BY 4.0"></a>
</p>

On 12 November 2026 I had Claude draw its first part in SolidWorks: a plate with a hole in the middle. By 9 December 2026 the same agent was building involute gears, setting up a double cardan joint for constant velocity, and auditing its own earlier results to correct its mistakes.

This repository is the diary of those four weeks: 57 experiments, what was done, what broke and what was learned. This page is a short English summary; the full chapters are in Turkish.

<table>
  <tr>
    <td align="center"><a href="bolumler/7-mekanizma.md"><img src="gorseller/hareket/43-dort-cubuk.gif" width="185" alt="Four-bar linkage"></a><br><sub><b>Four-bar linkage</b></sub></td>
    <td align="center"><a href="bolumler/7-mekanizma.md"><img src="gorseller/hareket/43-disli-kremayer.gif" width="185" alt="Rack and pinion"></a><br><sub><b>Rack and pinion</b></sub></td>
    <td align="center"><a href="bolumler/7-mekanizma.md"><img src="gorseller/hareket/52-kulis.gif" width="185" alt="Slotted lever"></a><br><sub><b>Slotted lever</b></sub></td>
    <td align="center"><a href="bolumler/7-mekanizma.md"><img src="gorseller/hareket/45-krank-biyel-kizak.gif" width="185" alt="Slider-crank"></a><br><sub><b>Slider-crank</b></sub></td>
  </tr>
</table>

<p align="center">
  <a href="bolumler/7-mekanizma.md"><b>▶ See the whole mechanism series: 19 experiments, animations and lessons → Chapter 7 (in Turkish)</b></a>
</p>

<sub>The animations use positions read from a SolidWorks motion study (Basic Motion). The in-between frames of the four-bar linkage were spaced evenly with the loop-closure equation, which matches the SolidWorks frames within 0.004 mm. Clicking a GIF also opens Chapter 7.</sub>

### Selected models from the experiments

![Selected models from the experiments](gorseller/00-pano.png)

## How we worked

- **Tool:** SolidWorks 2024. Claude worked directly through the COM API, using an MCP connection to SolidWorks and PowerShell/C# scripts. No mouse or keyboard was used; every part was built by a script.
- **My role:** Giving the task, answering its questions, teaching it my standards and checking the result.
- **Rule:** Every claim was verified by measurement. Volumes were calculated by hand, dimensions were changed and the model rebuilt, and results were saved, closed and reopened to test them. Instead of guessing, we measured with a small test part.
- **Over time:** We started with a single agent. Later several agents took turns using the same SolidWorks: one wrote the plan, one carried it out, and one checked it independently.

```mermaid
flowchart TD
    U["Me: task and standards"]
    P["Planning agent: writes the plan"]
    X["Executing agent: builds it with scripts"]
    L["SolidWorks lock: one at a time"]
    SW["SolidWorks (COM API)"]
    D["Independent reviewer agent: checks plan and result"]
    Q{"Any findings?"}
    O["Me: review and approve the result"]

    U -->|"task"| P
    P -->|"questions (K1, K2, …)"| U
    P -->|"plan"| X
    X -->|"takes the lock"| L
    L -->|"single writer"| SW
    SW -->|"model"| D
    P -.->|"plan"| D
    D --> Q
    Q -->|"Yes: new round"| X
    Q -->|"No"| O
```

## Chapters

All chapters are in Turkish.

| # | Chapter | Experiments | What's inside |
|---|---|---|---|
| 1 | [First steps](bolumler/1-ilk-adimlar.md) (in Turkish) | 01-09 | First plate, reverse modelling, sheet metal, turned parts, first drawing |
| 2 | [From drawing to model: blind test sets](bolumler/2-test-setleri.md) (in Turkish) | 10, 11, 14 | 30 parts I drew myself, rebuilt from the drawing alone; a measurable learning curve |
| 3 | [API detective work](bolumler/3-api-dedektifligi.md) (in Turkish) | 12, 13, 16-21, 27 | The gap between the documentation and reality; calls that fail silently |
| 4 | [Templates and standards](bolumler/4-sablonlar.md) (in Turkish) | 15, 22, 36 | Changing my own templates without breaking them |
| 5 | [Freeform and product modelling](bolumler/5-serbest-form.md) (in Turkish) | 23-34 | A cup, perfume bottles, a gaming mouse, surface modelling |
| 6 | [Multiple agents and infrastructure](bolumler/6-cok-ajan.md) (in Turkish) | 30, 32, 35, 37, 38 | Splitting one job between agents, running two SolidWorks instances in parallel |
| 7 | [Mechanism series](bolumler/7-mekanizma.md) (in Turkish) | 39-57 | From four-bar linkage to double cardan: how do mates really behave? |

## Models

The SolidWorks files from the experiments are in the [`modeller/`](modeller/README.md) folder: 29 experiment folders, 123 SolidWorks files, 110 STEP and 108 STL files.

- **No CAD software?** Click any `.stl` file on GitHub; the model opens in your browser and you can rotate and zoom it with the mouse. STEP files open in any CAD program.
- **Version:** The files were saved with SolidWorks 2024 SP1. SolidWorks files do not open in older versions; if you use 2023 or earlier, open the STEP files.
- **Download everything:** All models are available as a single zip on the [Releases](https://github.com/Olmustur/claude-ile-solidworks/releases/latest) page.

## Six key lessons

1. **"No errors" does not mean correct.** Even without any SolidWorks errors, we saw a gear in the wrong phase, a mechanism on the wrong branch and a locked lever. The result always has to be compared with the formula.
2. **A matching volume does not mean a correct model.** In the test sets the volume matched exactly in 7 of 10 parts, but the feature tree fully matched in none of them. Things like thread diameter, relief type and dimension names do not show up in a volume check.
3. **Documentation can be wrong; experiments decide.** Some official API descriptions were disproved by experiment. Some calls do nothing without raising an error.
4. **Writing rules has its own risks.** About half of the rules drawn from the first test set did not hold in the second. The rules were changed to the form "default + ask if unsure".
5. **Static solving and motion simulation are different worlds.** Gear, screw, universal joint and belt mates do not transmit motion in the API's normal solve; in a motion study (Basic Motion) they work exactly as theory predicts.
6. **The agent can find its own mistakes.** Once a pitfall was discovered, earlier results were inventoried and the risky ones were tested again. This self-audit turned out to be the most valuable part of the work.

## In numbers

![Learning curve across three blind test sets: sketch-plane agreement rose from 2/10 to 9/10, habit-driven errors fell from 35 to 15 (chart labels in Turkish)](gorseller/ogrenme-egrisi.png)

- 57 experiments, 4 weeks (12 November - 9 December 2026)
- 3 blind test sets with 30 parts I drew myself
- Parts where the sketch plane matched my choice: 2/10 → 5/10 → 9/10
- Errors coming from habit: 35 → 15
- 19 mechanism experiments, agreement with theory mostly within 0.001°

## License

Text, images and models are shared under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): you may use, adapt and share them with attribution. Full license text: [LICENSE](LICENSE).
