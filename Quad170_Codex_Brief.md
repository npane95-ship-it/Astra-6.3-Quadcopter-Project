# Quad170 • CAD instructions for Codex

Use the installed Text to CAD tools in my own Codex project. Build a parametric, modular, true-X quadcopter for indoor, low-speed racing practice. I have a Bambu Lab P1S with AMS, soldering equipment and a multimeter. My total project budget is USD 550 including radio, charger, batteries, printing supplies, taxes and shipping. I have an ASUS Zenbook for vision processing. Keep stabilization onboard, with a dedicated manual radio link. This is an independent trainer. Do not claim compatibility with a future competition specification.

This document is the input brief. Create the geometry and check it yourself. If Quad170.py or Quad170.step exists, preserve it as revision A. Start revision B separately. Do not require either file. Follow the project's installed modeling conventions. Work in mm, degrees and grams at 1:1. Do not buy anything or send jobs to a printer.

## 1. Dimension policy

Treat the frame dimensions below as my starting design choices. Treat component sizes as packaging constraints, subject to actual SKU, revision and connector orientation. A keep-out is space reserved for a component or moving part. Exclude those volumes from printed geometry and mass. Store numbers once in a named parameter table. Track each as chosen, published, measured, derived or unresolved. Never scale an image to locate holes. Check current vendor drawings and the manufacturer's STEP files where available.

Continue with the layout, unaffected parts, fit gauges and review exports when data is missing. Keep affected parts marked PROVISIONAL and suppress their production exports. Never invent motor screws, tapped depth, prop interface, camera hole positions or board pinouts. Bundle any remaining measurement requests into one short list with annotated views. Keep a change log for every adjustment from this brief.

## 2. Datums and independent reference calculations

Origin at center of the underside of the center plate. +X right, +Y nose, +Z up. Ranges below are absolute in assembly coordinates unless described as local. Dimensions are X × Y × Z. Use unrounded calculations. For each quadrant let u point from the origin to the motor and v be u rotated 90° counterclockwise about Z. Local coordinates (r,t) mean r*u + t*v.

| Parameter | Design input or expected result |
|---|---|
| Opposite motor spacing | 170.000 |
| Motor radius | 85.000 |
| FR, FL, RL, RR axis angles from +X | 45°, 135°, 225°, 315° |
| Motor XY | all four combinations of ±60.1040764, ±60.1040764 |
| Adjacent axes | 170 / sqrt(2) = 120.208153 |
| Purchased propeller | nominal 3 in = 76.200 diameter |
| Nominal gap between adjacent blade disks | 44.008153 |
| Outside span of blade disks in X and Y | 196.408153 |
| Optional full circular guard | 86 ID, 90 OD, 12 axial height |
| Radial blade-tip gap to guard at nominal diameter | 4.900 before deflection or manufacturing error |
| Adjacent guard gap and overall ring span | 30.208153 and 210.208153 |
| Target mass | under 250 g ready to fly, one pack, guards and all hardware included |
| Printed mass goal | 55 g total including guards, subject to slicer verification |

Use solid swept cylinders for interference checks. Thin display rings alone do not detect blade strikes. First layout only: prop midplane Z=17, sweep Z=12..22. Replace with measured installed hub height, blade sweep, tolerance and flex. Move the guard height with the rotor. The 210.21 figure excludes protruding wires, struts and fasteners.

## 3. Structural parts — revision B starting dimensions

### Center plate, 1 PETG

- 48 × 90 × 3, XY centered, Z=0..3, R7 plan corners. Extend the plate locally at each arm root. Union a 12-wide capsule with end centers (r,t)=(28,0) and (38,0), R6 ends. Blend the tab transitions with R3 where possible. Keep the tabs integral.
- Four stack centers (±10,±10). Use the verified isolation hardware. Starting frame clearance Ø3.4 for M3 or Ø2.4 for M2 only after selecting the grommets. The board's Ø3.5 holes do not specify the frame drill size.
- Eight arm bolt centers at local (28,0) and (38,0), nominal Ø2.8 through for M2.5. The outer bolt requires the integral tab. Four support axes at (±14,±38), Ø2.8 through. Check holes against every fillet and washer.
- No battery strap slots through this plate. Keep the stack and mounting screws clear. Reserve arm bolt head/washer pockets as free space above and nut/tool space below, initially Ø7 × 5 each side. The inner bolt is only 2.54 beyond the projected stack corner, so fit arm bolts before installing the stack. Limit head plus washer to 5 above the plate to leave 1 vertical gap at Z=9. Check actual hardware. Keep the stack body above the arm bolt heads with isolation spacers.

### Removable arm, 4 identical PETG

- Z=-4..0. Local rounded rectangular blank from r=22 to 85, t=±7, R3 corners. Union a concentric Ø26 motor pad at r=85. Tangent neck blends R4 minimum where feasible. Keep full thickness at the root. Matching Ø2.8 root holes at r=28 and 38. Two fasteners per arm prevent pivoting. Use washers and removable locknuts. Do not rely on threads cut directly into PETG.
- Reserve a removable guard attachment under the arm at r=62 and 68, t=0, candidate Ø2.4 through for M2 with low-profile hardware. Check head, washer, motor-base and wiring clearance before enabling. Avoid coincident screw heads. Remove these holes if a better verified attachment is used.
- Use a solid motor pad blank until the motor underface drawing is confirmed. Verify bell diameter, bottom bearing/clip relief, screw count, thread, pitch, orientation, shaft, lead exit and safe thread engagement. Increase pad diameter if needed. Check the remaining ligament at every motor screw. Keep the moving bell clear of wires. No screw may reach a winding. Route leads along the arm using replaceable clips, away from rotating parts.
- Do not split an arm at the root, neck or motor pad. Use a smooth load path. Print the broad face flat.

### Upper electronics deck and supports

- PETG deck 38 × 86 × 2, R5 corners, centered, Z=30..32. Four Ø2.8 holes (±14,±38). Starting standoff length between plate and deck 27. Specify actual purchased or printed standoffs with an initial OD of 6. Verify the top and bottom fastening scheme in section. A single plate hole cannot receive two opposing bolt heads. Use through-fasteners with sleeves or compatible male/female hardware.
- Raspberry Pi Zero 2 W long axis along Y. Bare PCB 30 × 65, centered at XY=(0,0). Hole centers (±11.5,±29) derived from 3.5 edge offsets. Use actual PCB holes and insulating standoffs, nominal M2.5, Ø2.8 deck clearance. Set PCB underside Z=36 initially. Reserve Z=33..46 for underside and top components. Orient CSI toward +Y, verify microSD removal and USB access. No header assumed. Provide airflow and strain relief.
- Keep room for four deck bolts and Pi fasteners without tool conflicts. Starting lightening window 18 × 44, R4, centered. Add only after proving sufficient support, fastener edge distances and cable routing. Keep openings out of attachment lands.
- Flight stack centered below deck. Reserve 36 × 36 × 18 at Z=9..27 to cover the larger ESC. Check actual pins, rubber mounts, nuts, USB plug and harness separately. No hard clamp through the vibration isolators.
- Receiver provisional insulated package 18 × 15 × 7 centered (0,-28,14). Dedicated Pi regulator provisional 22 × 15 × 8 centered (0,28,14). Provide removable nonconductive cradles or tie-downs anchored to the plate. Start with a 1.6 floor, 1.6 walls, 0.4 side clearance and 3 × 1.8 tie passages. Verify the actual regulator and cable exits before cutting holes. Work around the stack, never through it.

### Battery tray, retention and landing protection

- PETG tray 46 × 86 × 2, R5, centered, Z=-13..-11. Four support centers (±14,±38), Ø2.8. Sleeve length 11 from tray top to plate underside. Check clearance under all arm locknuts. Keep the battery below the tray, long axis along Y, centered laterally.
- Tattu 650 mAh 3S 75C XT30 nominal 31 × 58 × 16, manufacturer dimensional upper bounds 33 × 63 × 18. Reserve 34 × 64 × 19 plus cable exits. A 1 mm non-slip pad under the tray puts the reserved pack at Z=-33..-14. Use compliant retention without squeezing the cells. Allow small fore/aft CG trim only after checking retention and bolt clearance at both limits.
- Two independent 10-wide straps. Four rounded slots 2.5 across X × 12 along Y, centers (±19,±16), end R1.25. Check real strap thickness, narrow edge ligaments and print quality. Nominal outer ligament is 2.75. Widen the tray locally if needed. Keep buckles, sharp edges, bolt tips and solder joints off the pouch. Include a positive fore/aft restraint, connector anchor and separate balance lead keeper.
- Design four replaceable landing feet or two skids. Starting foot axes (±18,±37) are close to the tray bolts, so prefer sleeves integrated around the existing (±14,±38) supports with removable pads. Start at OD 8 and ground Z=-39. Keep at least 5 below the actual lowest battery, strap or buckle. Check tip stability, floor clearance, access and impact load path. Extend or widen skids if required. Avoid long unbraced TPU legs.

### Camera and guards

- Standard Raspberry Pi Camera Module 3, optical axis toward +Y, PCB in XZ. Reserve a 26 × 14 × 25 box centered (0,52,18), initial zero tilt. This supersedes the too-short 18 mm revision A placeholder. Use the actual lens center and manufacturer's front/back datum. For an initial bracket use a 30-wide bridge attached to the front deck supports, 2.4 walls, 3 gussets, R2 inside corners. Avoid a second fastener on the same axis. Verify the official Ø2.2 board holes and exact pattern before adding M2 hardware. Keep space for autofocus travel, cable latch and field of view. Do not clamp the lens. Verify the actual ribbon route from the Pi to the camera, with the correct Zero-series 22-to-15-pin cable, no sharp folds or prop exposure. Produce an optical view with frame and guard occlusions highlighted.
- Four removable guards. Starting ring Z=11..23, ID 86, OD 90. The full solid set is a clearance reference. It is likely too heavy together with the plates and arms for a 55 g printed mass goal. Produce a separate lightweight variant and state the actual tradeoff. Evaluate a ribbed PETG hoop with TPU bumpers against TPU 95A for stiffness and mass. Never reduce clearance to save mass. Use a removable 3 mm thick under-arm mounting shoe, local r=58..72, width 12, Z=-7..-4, and a lower spider routed under the motor with service cutouts. Initial radial ribs 4 wide × 3 high, three per guard, outward angles 0°, ±120° from u. Bridge the shoe to the spider. Place risers outside the swept volume at ring radius 44. Verify no collision with motor screws or the arm. Split hoop and spider at a mechanically keyed joint if needed for flat printing. Show the actual connections and retention. A loose ring is insufficient.
- Keep every rotor's moving envelope clear of cables, frame, electronics, adjacent guards and flexible parts in the worst tolerance and deflected cases. Require at least 2 mm residual clearance after measured runout, flex and print error as a preliminary design gate. Increase ID or revise if unverified. A perimeter ring does not prevent top/bottom contact.

## 4. Interface checks and scope

1. SpeedyBee F405 Mini BLS 35A 20×20 stack. Manufacturer lists stack 32 × 35 × 14.2, ESC 35 × 35 × 5.5 and FC 30 × 32 × 7.8. Resolve the dimensional discrepancy with the actual revision. Confirm ESC acceptance of 3S before purchase because descriptive and specification text differ. Check ArduPilot flash limitations for the exact firmware and required modes.
2. Flywoo NIN 1404 V2 candidate, 3750 KV for evaluation only. Do not assume 9×9 or 12×12 from the motor class. Verify motor drawing and exact commercially made CW/CCW prop hub fit. Use measured or manufacturer thrust/current data for that prop and 3S combination. If absent, leave thrust, current, flight duration and structural limits unresolved. Never print flight propellers.
3. RadioMaster Pocket ELRS 2.4 GHz with two compatible 18650s and RP1 V2 receiver. Board nominal 13 × 11 × 3 plus antenna, heat shrink and cable. Account for the antenna's actual active elements, coax bends and strain relief. Both Pi Wi-Fi and ELRS use 2.4 GHz. Verify radio performance while video streams. Keep manual override independent of the laptop.
4. Reserve a dedicated regulated Pi supply rated for the battery's full voltage range and at least the specified 5 V, 2.5 A output, with adequate thermal margin. Do not count on the stack's shared 5 V/2 A rail. Allow for XT30 pigtail, capacitor, battery lead strain relief, harnesses, insulated solder pads, microSD, buzzer if used, and cooling. Include unplugging/tool paths. Validate video delay, command timeout, override and link-loss behavior before any flight. A forward camera alone does not establish indoor position hold. Do not assume GPS or downward sensing is installed.
5. Reprice the whole system against USD 550. Distinguish purchased packs from one installed pack. Include charger and cable compatibility, storage charging provision, fasteners, spares and shipping. Keep CAD work going if procurement is unresolved.

## 5. Bambu Lab P1S print plan

Nominal build volume 256 × 256 × 256 mm. Use my actual Bambu Studio P1S profile, its exclusion zones and actual plate type. Assume stock 0.4 nozzle and 1.75 filament unless local settings show otherwise. Use a conservative centered 220 × 220 XY planning area and Z ≤ 245 for this project. These are project allowances. Keep all brims, purge lines, supports, skirts and any purge tower clear of the printer's excluded regions. Do not disable safeguards.

- No major part needs a bed-size split at this scale. The four separate 90 OD hoops in a 2×2 array at 104 pitch span 194 × 194 before brims, 204 × 204 with 5 brims on each outside edge. Recheck projecting tabs and actual plate placement. The full assembly is a reference only. Never print it fused.
- Plate A: PETG center, arms and fit coupons. Plate B: PETG tray, deck, brackets and rigid spacers. Plate C: guards by material. Plate D: TPU pads, clips and bumpers. Repack as needed, always separating materials. Use an external spool for ordinary flexible TPU 95A with the original AMS. Dry filament per maker. Run fit coupons before committing to a full plate.
- Start PETG at 0.20 layers, 4–5 walls, 5 top and bottom layers, 30–40% gyroid with local solid reinforcement at bolts and roots. Check mass and layers in slicer. Use appropriate TPU profile. Use flat broad faces, avoid supports in bores and load-carrying joints, and use underside elephant-foot relief about 0.25 × 45° where helpful. Calibrate actual holes using Ø2.2/2.4/2.6/2.8/3.0/3.2/3.4/3.6 coupons. Try sliding clearances 0.20/0.30/0.40 per side. Keep nominal CAD and printer compensation distinct. No blanket rescaling.
- If anything exceeds usable area, reorient or use a separate plate first. Split only low-load accessories at existing joints. Use keyed alignment plus positive retention. Include dimensions and assembly sequence for any split.

## 6. Required validation and output

Run these checks twice, first on native solids and again after export/reimport. Report actual results, tolerance and method. Mark anything not executed as NOT TESTED.

- Recompute the reference table from the modeled axes. Require CAD agreement within 0.01 mm. Inspect XY, XZ, YZ sections through motor shafts, stack, camera, support sleeves and tray. Keep-outs are separate from manufactured solids. Report overlapping solids, intended contacts and minimum running clearances. Check all assembly and removal paths, including tool access.
- Verify each printed part is a valid watertight solid with no detached features. Check minimum wall and edge distances, coaxial holes, cable routing, guard flexibility, camera view, ground clearance, board cooling and frame stiffness. Confirm hardware length from actual grip, washer stack, thread engagement, protrusion and component limits. Include motor screw penetration in section. Compare the exact printed stack and motor patterns with 1:1 test coupons.
- Estimate mass and XYZ CG using slicer weights, material data and actual component weights. Count fasteners, leads, straps, guards and connectors. Four solid 86/90 × 12 rings alone occupy about 26.54 cm³. Show printed mass and full mass separately. If over target, propose lighter designs and repeat checks. Do not silently omit guards or hardware. Do not claim strength or flight readiness from CAD validity.
- Deliver editable native source, assembled STEP, separate STEP and mm binary STL per unique printable part with quantities, dimensioned PDF drawings, labeled exploded view, BOM with exact fastener schedule, wiring space plan, print orientations and plate map, assembly guide and validation log. Include 3MF plates only if actually generated and validated. Separate provisional review files from released print files. No STL for electronics, motor, prop, keep-out or placeholder. Supply a short README with regeneration commands and outstanding actions.
- First physical checks must be unpowered fit checks, followed by propeller-off electronics tests and manual override/failsafe checks. No autonomous flight or powered prop testing is part of this CAD task.

## 7. Reference pages to recheck

- P1S quick start, specs p. 13: https://cdn1.bambulab.com/documentation/quick-start-59b0cefdc0fc4/P1S/English%20version-Quick%20Start%20Guide%20for%20P1S.pdf
- Stack: https://www.speedybee.com/speedybee-f405-mini-bls-35a-20x20-stack/
- Controller support: https://ardupilot.org/copter/docs/common-speedybeef405-mini.html
- Motors: https://flywoo.net/products/nin-1404-v2-ultralight-fpv-motor
- Battery: https://genstattu.com/tattu-3s1p-75c-11-1v-650mah-lipo-battery-pack-with-xt30-plug.html
- Raspberry Pi Zero 2 W, mechanical drawing p. 4: https://pip-assets.raspberrypi.com/categories/584-raspberry-pi-zero-2-w/documents/RP-008359-DS-1-raspberry-pi-zero-2-w-product-brief.pdf
- Standard camera, mechanical drawing p. 4: https://pip-assets.raspberrypi.com/categories/786-raspberry-pi-camera-module-3/documents/RP-008151-DS-1-camera-module-3-product-brief.pdf
- Receiver: https://radiomasterrc.com/products/rp1-expresslrs-2-4ghz-nano-receiver
