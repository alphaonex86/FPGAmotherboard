# FPGAmotherboard

KiCad files of motherboards for original x86 CPUs, where an FPGA is the whole
chipset: network-virtualised hard disk, NIC, a BIOS, no VGA.

| Folder | CPU |
|---|---|
| `socket3` | AMD Am5x86-P75 |
| `socket7` | Pentium MMX (P55C) |
| `socket370` | Pentium III (Coppermine) |
| `i386` | 80386SX |

Status of every board, counted by KiCad's DRC at each publication:

| Board | Status |
|---|---|
| `i386/fpga-ep4ce22/i386sx-motherboard.kicad_pcb` | fully routed, 0 DRC errors, fab checks pass |
| `i386/fpga-gw2ar18/hw/i386sx-gw2ar18.kicad_pcb` | fully routed, 0 DRC errors, fab checks pass |
| `socket3/fpga-xc7a50t-csg324/hw/socket3-csg324.kicad_pcb` | fully routed, 0 DRC errors, fab checks pass |
| `socket3/hw/socket3-motherboard.kicad_pcb` | fully routed, 0 DRC errors, fab checks pass |
| `socket370/fpga-xc7a100t/routed/socket370-motherboard.kicad_pcb` | **NOT FINISHED, do not fabricate**: 76 open connection(s), 199 or more DRC error(s) |
| `socket370/fpga-xc7a100t/socket370-motherboard.kicad_pcb` | **NOT FINISHED, do not fabricate**: 401 open connection(s), 0 DRC error(s) |
| `socket7/fpga-xc7a100t/hdi1/socket7-motherboard-hdi1.kicad_pcb` | routed, 0 DRC errors, but **do not fabricate**: 8 DDR3 length(s) out of the limits; 20 span(s) short of copper, 7 exposed pad(s) short of vias |
| `socket7/fpga-xc7a100t/routed/socket7-motherboard.kicad_pcb` | **NOT FINISHED, do not fabricate**: 22 open connection(s), 200 or more DRC error(s) |
| `socket7/fpga-xc7a100t/socket7-motherboard.kicad_pcb` | routed, 0 DRC errors, but **do not fabricate**: 4 DDR3 length(s) out of the limits |

Linked project: [FPGA-CPU](https://github.com/alphaonex86/FPGA-CPU) - the other
way round, an x86 CPU in an FPGA that plugs into an original motherboard's CPU
socket.

Licence: GPL-3.0, see `LICENSE`.
