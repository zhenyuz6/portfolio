# Zhenyu Zhang | Engineering Portfolio

Electrical Engineering, University of Illinois Urbana-Champaign

[Explore the online portfolio](https://zhenyuz6.github.io/portfolio/) | [View the portfolio PDF](./Zhenyu_Zhang_Engineering_Portfolio.pdf)

This portfolio documents research and engineering projects spanning RF instrumentation, nanomaterials, integrated circuits, semiconductor fabrication, embedded sensing, computer vision, autonomous systems, and language models. Each project combines a concise technical explanation with photographs, diagrams, or experimental results.

## Project collection

| Project | Technical focus |
| --- | --- |
| [NMR/NQR instrumentation and pulse calibration](https://zhenyuz6.github.io/portfolio/#nmr-nqr) | RF probe circuitry, electrical tuning, instrument automation, and pulsed acquisition |
| [3D printing with carbon nanotube inks](https://zhenyuz6.github.io/portfolio/#cnt) | Ink formulation, programmed deposition, microscopy, and electrical characterization |
| [F1TENTH autonomous time trial](https://zhenyuz6.github.io/portfolio/#autonomous-driving) | ROS 2, LiDAR gap following, pure pursuit, and hardware validation |
| [Real-time foreground segmentation for Android](https://zhenyuz6.github.io/portfolio/#android-video) | OpenCV, PyTorch Lite, asynchronous inference, and background blur |
| [Wizard of Wor arcade on FPGA](https://zhenyuz6.github.io/portfolio/#fpga-game) | MicroBlaze, SystemVerilog, AXI4-Lite, graphics, and game logic |
| [Language model construction, training, and serving](https://zhenyuz6.github.io/portfolio/#llm) | Transformer implementation, GRPO, DPO/SimPO, and inference scheduling |
| [Semiconductor fabrication and device characterization](https://zhenyuz6.github.io/portfolio/#semiconductor-fab) | A five-mask cleanroom process and electrical device measurements |
| [SKY130 CMOS layout and test-chip design](https://zhenyuz6.github.io/portfolio/#cmos-chip) | Transistor-level design, Cadence layout, DRC/LVS, extraction, and simulation |
| [STM32 electronic nose for food freshness](https://zhenyuz6.github.io/portfolio/#electronic-nose) | Custom PCB design, gas-sensor acquisition, UART software, and classification |

## Website and PDF

The website provides an image-based project index, project studies, key results, five system workflow diagrams, and expandable galleries. Click an image to enlarge it or open the original file.

The current PDF contains 13 pages: a cover, nine project overview pages, and supplementary evidence pages for NMR, language models, and the electronic nose. NMR images in the expandable web gallery are included automatically in the PDF; the gallery does not need to be expanded before printing.

- **Download PDF** opens the prepared portfolio document.
- **Print / Save PDF** prints the current website using its dedicated print layout. Use Letter paper at 100% scale, enable background graphics, and disable browser headers and footers. The stylesheet defines the page margins and breaks.

The downloadable PDF is a snapshot of the documented project content. After changing text or images, review the print layout and update the downloadable PDF as needed.

## Repository files

| File or directory | Purpose |
| --- | --- |
| `index.html` | Page structure and entry point |
| `portfolio-data.js` | Project descriptions, metrics, captions, image selections, and links |
| `portfolio.js` | Project rendering, navigation, image enlargement, and print controls |
| `styles.css` | Screen layouts, responsive styles, and PDF print formatting |
| `assets/` | Project photographs, diagrams, charts, and supporting data |
| `Zhenyu_Zhang_Engineering_Portfolio.pdf` | Prepared portfolio PDF |
| `MATERIALS_NEEDED.md` | Optional documentation to add as projects develop |

## Local preview

Download or clone the repository and open `index.html` in Chrome or Edge. No installation or build command is required.

## Updating GitHub Pages

1. Open the [portfolio repository](https://github.com/zhenyuz6/portfolio).
2. In the **Code** tab, choose **Add file**, then **Upload files**.
3. Upload the updated files to the repository root. Keep `index.html` at the root and preserve the directory structure inside `assets/`.
4. Select **Commit changes** and check the latest **pages build and deployment** workflow in **Actions**.
5. Open the public portfolio after deployment finishes. Use **Ctrl + F5** if the browser still displays a cached version.

When uploading an extracted archive, upload its contents at the repository root, keeping the asset directories intact.

## Editing project content

Project content is defined in `portfolio-data.js`.

| Field | Description |
| --- | --- |
| `summary` | A short explanation of the project objective |
| `design` | Technical implementation paragraphs |
| `results` | Outcomes and current status |
| `insight` | A specific design judgment or lesson |
| `metrics` | Key values with descriptive labels |
| `figures` | Image paths, alternative text, and captions |
| `primary` | Image indices displayed in the main web gallery; remaining images appear in the expandable gallery |
| `printPrimary` | Optional image indices for the printed project overview |
| `printSupplement` | Optional image indices for the printed supplementary page |
| `printSupplementTitle` | Supplementary page title |
| `printSupplementSummary` | Supplementary page introduction |
| `printSupplementNote` | Optional interpretation accompanying supplementary evidence |
| `diagram` | Optional system workflow diagram |

Image names and paths are case-sensitive. After updating CSS or JavaScript, the resource version suffixes in `index.html` can also be updated to help browsers retrieve the current files.

## Interpreting the results

- The Android project's 60 FPS result describes the application preview, which runs independently of neural inference.
- The CNT resistance reduction of approximately 23-27% uses the updated measurements described in the project.
- The CMOS project's 768.8 MHz value is a baseline oscillator simulation result. The off-chip frequency of at most 50 MHz is a design target, and full test-chip integration is documented as ongoing.
- Electronic-nose classification results are accompanied by training and separate test-set sample counts. The software screenshot shows its disconnected initial state.
- The GRPO chart retains all 400 logged training steps and a 25-step trailing mean. Training reward is distinct from held-out GSM8K accuracy. Unsmoothed values are available in [the training CSV](./assets/llm/grpo-training-telemetry.csv), with provenance in [the data notes](./assets/llm/TRAINING_DATA_NOTES.md).

## Presentation references

The presentation draws on engineering portfolio guidance and examples of image-based project navigation. The project content and visuals come from the documented engineering work.

- [MIT Mechanical Engineering Communication Lab: Portfolio](https://mitcommlab.mit.edu/meche/commkit/portfolio/)
- [Andy Dequin's portfolio](https://adequin.github.io/index.html)
- [Elijah Young's portfolio](https://elijahhyoung.github.io/index.html)
