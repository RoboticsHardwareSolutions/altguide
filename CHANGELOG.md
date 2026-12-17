# 17-12-2026

**Library / PCB stacks**
Added JLCPCB 4-layer stackups (1.6 mm, 1oz/2oz outer, 0.5oz/1oz/2oz inner) and 2-layer JLC0216A stackups (1oz, 2oz)
Updated old `.stackup` files: renamed Mechanical 13/14 to `Courtyard Top` / `Courtyard Bottom`; fixed legacy `Component Side` and `Solder Side` names in 2-layer stacks

**Template**
Added `Courtyard Top` (Mechanical 13) and `Courtyard Bottom` (Mechanical 14) to `template/hardware/pcb.pcbdoc` with Courtyard pair kinds enabled

**Guide**
Updated layer images: `two_layers2.png` (`Top Layer` instead of `Component Side`) and `two_layers-2.png` (added `Courtyard Top` / `Courtyard Bottom`)
Added description of courtyard layers to `index.md`

# 25-06-2025
  
**Utils**
Added check of draftsman.pdf
Added length and width check
No check drill files if drill_file_check == false in board_options.txt
Added vscode launch.json and requirements.txt for venv only of pcb_checker

**Files**
Updated Job.OutJob: Added generate of draftsman.pdf
Added drill_file_check field in board_options.txt
Update template of README.md

**Other**
Added a description
Added CHANGELOG.md
