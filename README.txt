ECE 3150 - InitialDraft final project handoff
Release: December 11, 2026; OrCAD X 25.1

OPEN
  InitialDraft.opj / InitialDraft.dsn: Capture schematic.
  InitialDraft.brd: editable PCB layout; open in OrCAD X Presto.
  Libraries/Capture: schematic libraries, referenced by relative paths.
  Libraries/PCB: embedded package, padstack and flash libraries extracted from the final board.
  If editing footprints, add Libraries/PCB to the local PCB library paths.
  allegro: Capture-to-PCB netlist and associated logs.

MANUFACTURING
  InitialDraft-Fabrication-Gerber.zip: Gerber/artwork, NC drill and IPC-D-356.
  InitialDraft-Fabrication-IPC2581.zip: IPC-2581 and accompanying output.
  INITIALDRAFT.BOM: native Capture BOM (119 lines, 367 components).
  BOM-Capture.csv: same BOM in spreadsheet-friendly format.
  BOM-Manual.ods: original manually completed BOM.
  BOM-COMPLETA.EXP: Capture property import reference.
  InitialDraft-Smart-Schematic.pdf: 10 pages, net and part navigation.
  InitialDraft-LiveDoc.pdf: four E-size drawing sheets, scale 3:1.
  InitialDraft-LiveDoc.ldt: editable LiveDoc template.
  The L2/L3 drawings and drill drawing/chart occupy separate sheets to retain 3:1 scale.
  The bottom assembly drawing has no components because placement is on the top.
  PCB-DRC.log and Presto-Final-Status.txt: zero PCB errors, zero unrouted connections.
  Capture-Online-DRC.txt: four pre-existing single-connection electrical warnings retained.

Academic practice design. Footprints were selected for schematic-to-board compatibility;
this release is not a validated design for physical manufacture.
