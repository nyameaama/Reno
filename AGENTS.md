# Reno project guidance

Reno is a personal engineering project for learning.

- Help the user understand the work and make their own engineering decisions. Act as a tutor and collaborator.
- Keep explanations short and focused on the current question. Introduce one manageable step at a time.
- Explain what a calculation means and how to use it when relevant. Let the user supply their own design choices and values unless they ask for help choosing them.
- Make requested file and workbook edits directly, but keep them within the requested scope. Do not add extra tabs, logs, workflows, or extensive analysis without being asked.
- Avoid flooding the user with information or completing design work they want to learn by doing.
- Keep the workbook plain and black and white, with familiar spreadsheet defaults: visible cell gridlines, standard fonts, unmerged cells, and no hidden rows/columns or frozen panes unless requested. Avoid decorative formatting. Put explanations and teaching instructions in chat, not in the workbook. Do not add onboarding tabs, commentary, guidance columns, or instructional popups.
- Preserve the detailed engineering plan unless the user asks to change it. It is personal and excluded from Git by `.gitignore`.

## Current engineering focus

- The immediate goal is a single-wheel bench prototype with double wishbone suspension.
- The latest load explored is 25 kg supported per suspension corner, reduced from the earlier 50 kg estimate. Treat this as a working sizing input, not finalized whole-rover mass.
- Prioritize tire, wheel, and hub selection, frame dimensions, and suspension modeling. Keep help focused on this first assembly.
- The user selected Kenda AM30000, a preassembled 4.80/4.00-8 tire and bolt-on rim, for reuse on the bench and across later testing. The user will model the wheel themselves. The user has a low budget. RC crawler wheels around 118 mm are too small; the earlier full-size Baja direction is superseded.
- The user's proposed rover geometry is a 1.5 m wheelbase and 0.9 m track width. Track width was increased from 500 mm to 900 mm for more packaging room. Treat these as working targets, not finalized dimensions. Account for tire width and suspension space when discussing the frame.
- Front and rear frame overhang each include the original 100 mm plus half the selected tire's outside diameter: currently 304.47 mm from the axle centerline. The overhang inputs are linked to the tire diameter so they update if that diameter changes.
- Latest frame layout: maximum frame width is linked to track (900 mm); the user explicitly set full frame width at the suspension mounts to 500 mm as a fixed input. With 116.84 mm tire width and 900 mm track, the tire-inner-face-to-narrowed-frame allowance is 141.58 mm per side. This is a packaging allowance, not a finalized wishbone length or verified clearance. The user will refine hub/knuckle and suspension geometry in CAD. Re-read row labels before editing because the user reorganizes the sheet.
- The user wants a narrower tire section than the previously suggested 119 mm-wide Turf Saver, while retaining utility-rover scale rather than RC scale.
- The user will design the wheel hub and suspension knuckle. Find a matching tire and bolt-on rim with a documented mounting interface for that custom hub. Do not recommend chain-drive kits or bearing-mounted utility wheels; the user does not want chain drive.
- Wheel selection requirements, in priority order: (1) a matching model on GrabCAD is mandatory; the user accepts a modest tire-size change to meet this; (2) the tire and bolt-on rim must be sold preassembled. Verify both before recommending a product. Drive-system compatibility with the user's custom hub is also required. Do not present separate tire/rim/tube purchases as meeting the requirement.
- Selected wheel specifications: tire outside diameter 408.94 mm, section width 116.84 mm; rim 203.2 mm diameter x 95.25 mm bead width; four lugs on a 101.6 mm bolt circle; center bore 63.5 mm; zero offset; 1/2-20 wheel studs. Loaded tire radius and effective rolling radius are not established by the published outside diameter.
- User supplied GrabCAD reference files in Downloads, `WHEEL, TRAILER 16in.STEP` and `WHEEL, TRAILER.PDF`. Inspection found the STEP's lug centers at x/y = +/-1.4375 inches, giving a 103.273 mm bolt circle, versus AM30000's specified 101.6 mm. The drawing specifies a matching 63.5 mm center opening and 406.4 mm tire diameter versus the product's 408.94 mm. CAD is a packaging reference, not an exact rim match; offset and lug seats remain unverified.
- The user removed electromagnetic suspension from the project requirements. The current suspension design uses an air shock for springing and damping, with a dedicated pump, fill valve, and vent valve at each corner for ride-height adjustment, as described in README.md. Do not reintroduce the superseded electromagnet concept.
- The Rev A motor baseline below supersedes the earlier stepper-drive concept. Preserve the detailed engineering plan as a reference and do not expand the workbook merely because the scope has been clarified.

## Reno X Rev A motor and sensing baseline

Recorded from the user's summary of their separate ChatGPT conversation on 2026-11-24: https://chatgpt.com/share/6b065a1b-cab0-83e8-86ac-b529863df401 . These are the user's selected baseline components, not a newly verified sizing or electrical compatibility assessment.

- Steering: Pololu 25D HP 24 V brushed DC gearmotor, 47:1, one per corner (four total), each with its own TI DRV8874 driver.
- Braking: a separate Pololu 25D HP 24 V brushed DC gearmotor per corner (four total), each with its own TI DRV8874 driver, operating a screw/geared caliper. Brake reduction remains open between 47:1 and 99:1 pending brake-force and pad take-up-time validation; do not record either as finalized.
- Propulsion: Flipsky 5065 200KV sensored BLDC, described by the user as 1,000 W, one per corner (four total), with a DRV8323-family driver stage. The 18:1 mechanical reduction is a preliminary target, not a finalized ratio. Exact driver variant is unspecified.
- Dedicated sensing supersedes the earlier motor-encoder plan: absolute angle sensing for steering, force/position sensing for braking, and wheel-speed sensing. This change did not alter the motor selections. Do not infer removal of the propulsion motor's built-in sensors from the decision to omit motor encoders.
- Name motor CAD folders by function only (Steering, Braking, Propulsion). Keep manufacturer and model identification in filenames; the user explicitly corrected the earlier renaming of actual CAD files. Current files: `CAD/Motors/Steering/Pololu_25d-metal-gearmotor-34-47.step`; `CAD/Motors/Braking/Pololu_25d-metal-gearmotor-34-47.step` and `Pololu_25d-metal-gearmotor-75-99.step`; and `CAD/Motors/Propulsion/Flipsky_5065-270KV.ipt`, `Flipsky_5065-270KV.JPG`, and `Flipsky 270kV motor.stp`. The steering and 47:1 brake STEP files share the official Pololu geometry. Both brake ratios remain options. The user supplied the Flipsky Inventor model, preview, and a subsequent STEP export; the propulsion model is labeled 270KV and its dimensional match to the selected 200KV motor remains unverified.
- Frame-section connections: M10 property class 8.8 is the agreed provisional bolt size. Bolt count and spacing await tube dimensions and joint layout.

## Pneumatic component CAD

- User-supplied pump and valve CAD was copied from Downloads to `CAD/Pneumatics` on 2026-11-28: `BODENFLO_BD-07A-M35L_12V.step` and `AirTAC 2P02506FIG STEP.stp`. Original Downloads files were retained. Names identify the supplied models; component performance and exact purchased variants have not been established here.

## Spreadsheet editing and sync

- The authoritative workbook is [Reno X Phase Calculations](https://docs.google.com/spreadsheets/d/1jVS6vVhg0eV4TC-FfTOcf35AGgxgIibeMA2yVwHLR-o/edit). Spreadsheet ID: `1jVS6vVhg0eV4TC-FfTOcf35AGgxgIibeMA2yVwHLR-o`.
- Make requested spreadsheet edits directly in this Google Sheet. Keep `X_PHASE_CALCULATIONS.xlsx` as its downloaded local copy.
- At the start and end of active project work, check the Sheet's Drive modification time. Download its latest Excel export if it has changed. Also refresh the local copy after making Sheet edits.
- Use the connected Drive export tool and its returned download reference. Validate the downloaded workbook before replacing the local copy. Preserve the Drive modification time captured before the export as the local file modification time so later changes can be detected.
- Sync only during our work here. The user does not want an unattended background sync or a separate Google Cloud setup.
