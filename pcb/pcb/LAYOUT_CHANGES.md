# Layout update: HV/LV split, ESP32 at the edge, motor-driver thermal copper

## Floorplan
- **12 V side (top row + right column):** BT1 12 V in, shunt R5 + INA219 filter, 3.3 V buck (top-left),
  5 V MCU LDO U5 (top-middle), 5 V encoder LDO U1 (top-right), both VNH7070BAS drivers with their
  reverse-battery FETs, bulk caps and motor connectors J13/J14 on the right edge.
- **Logic side (left, middle, bottom):** BUS1 (U4 + J7–J12) left-middle, BUS2 (U3 + J1–J6) left-bottom,
  driver interface resistors in a column between the ESP and the drivers (x ≈ 90–104 mm),
  encoder dividers above the ESP.
- **ESP32 (FireBeetle 2 S3)** moved to the bottom edge, antenna end facing the board edge.
  - `ESP_ANTENNA_keepout` (both layers): no tracks, vias or copper pour under/around the antenna.
  - `ESP_no_tracks_under_module` (both layers): no tracks/vias between the header rows (GND pour allowed).
  - The old `rf_zone` was over the **USB** end of the module (the footprint marks ANT at the other end) and was removed.
    Check this against the real board before ordering.

## Motor drivers (VNH7070BAS datasheet §4, Fig. 21/24)
Rthj-amb flattens out at about 2 cm² of copper on each of VCC, OUTA and OUTB. Each driver now has:
- F.Cu (opposite the IC): VCC ≈ 2.7 cm², OUTA ≈ 2.4 cm², OUTB ≈ 2.2 cm² (estimated after clearances)
- B.Cu (IC side): extra VCC/OUTA/OUTB copper (0.3–1.1 cm²) and a driver-GND column to the reverse-battery FET
- 2.0/1.0 mm thermal/stitching vias between the layers (board via rule)
- Zones use solid pad connections and priority 5 (above the GND pours)

## High-current copper (already placed)
| Path | Width |
|---|---|
| BT1 → R5 shunt → 12 V trunk down the right column | 3.0 mm |
| Trunk → each driver's VCC pour, bulk 270 µF caps | 2.5 / 2.0 mm |
| Driver OUTA/OUTB → J13/J14 (plus pours) | 1.5–2.0 mm |
| Driver GND → reverse-battery FET | 2.0 mm |

IPC-2221, 1 oz outer layer, 10 °C rise: 3.0 mm ≈ 5.3 A, 2.0 mm ≈ 4 A. If the motors draw more,
widen the trunk or add a 12 V pour along it.

Netclasses (`pcb.kicad_pro`): Power 3.0 mm, Motor 2.0 mm, DriverGND 2.0 mm, Rail 0.5 mm, Default 0.3 mm.
The old Power pattern `*Vin(12V)` never matched the lowercase net name, which is why the 12 V
net used to be routed at 0.3 mm.

`pcb.kicad_dru` flags any signal track or via inside the driver thermal areas (`VNH_THERMAL` rule areas)
and enforces 0.3 mm clearance around the 12 V and motor nets.

## Still to do
1. Route the remaining signal and regulator nets (the ratsnest). `pcb_layout_v2.dsn` (repo root) is
   exported from this layout and includes the thermal-area and antenna keep-outs, so Freerouting stays out of them:
   Freerouting → open `pcb_layout_v2.dsn` → autoroute → save `.ses` → KiCad: File → Import → Specctra Session.
2. Press **B** (Fill All Zones), then run DRC.
3. Regenerate the Gerbers. The `.gbr`/`.drl` files in `pcb/pcb/` and the old `.dsn`/`.ses` files are from the previous layout.

The previous board is saved as `pcb-backups/pcb-before-layout-update.kicad_pcb`.
