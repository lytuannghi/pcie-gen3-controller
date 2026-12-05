# Architecture & Physical Design Collateral: `pcie-gen3-controller`

- **Top Module:** `pcie_gen3_controller_top`
- **Process Target:** SkyWater 130nm (`sky130_fd_sc_hd` / `sky130_fd_pr`, 1P5M)
- **RTL Scope:** 9 modules, 840 non-comment Verilog-2005 lines, 29 top-level ports
- **Die Dimensions:** `596.00 um x 596.00 um` (30,988 polygons, 42 GDSII labels)
- **Verification Status:** `iverilog -Wall -g2005` (0 warnings, self-checking TB PASS)
- **Physical Verification:** `0` geometric DRC violations | Structural LVS Pin Match: `29 / 29 (100.0%)`

## Generated Artifacts

| Layer | Artifact Path | Purpose |
| :--- | :--- | :--- |
| Top RTL Schematic | [`schematic/pcie_gen3_controller_top_schematic.svg`](../schematic/pcie_gen3_controller_top_schematic.svg) | Vector block & bus schematic parsed from Verilog RTL |
| Editable Diagram | [`schematic/pcie_gen3_controller_top_schematic.drawio`](../schematic/pcie_gen3_controller_top_schematic.drawio) | Diagrams.net / Draw.io editable architecture XML |
| SPICE / CDL Netlist | [`schematic/spice/pcie_gen3_controller_top_structural.spice`](../schematic/spice/pcie_gen3_controller_top_structural.spice) | Structural Sky130 `.SUBCKT` hierarchy netlist |
| Physical GDSII Stream | [`layout/gds/pcie_gen3_controller.gds`](../layout/gds/pcie_gen3_controller.gds) | SkyWater 130nm layer stack + `TEXT` pin & macro labels |
| Layout Preview PNG | [`layout/preview/pcie_gen3_controller_layout.png`](../layout/preview/pcie_gen3_controller_layout.png) | Multi-layer GDSII silicon floorplan render |
| LEF / DEF Abstracts | [`layout/lef/pcie_gen3_controller_top.lef`](../layout/lef/pcie_gen3_controller_top.lef), [`layout/def/pcie_gen3_controller_top.def`](../layout/def/pcie_gen3_controller_top.def) | LEF 5.8 macro abstract & DEF 5.8 floorplan |

## RTL Module Breakdown

| Module | Source File | LOC | Submodules Instantiated |
| :--- | :--- | ---: | :--- |
| `pcie_axi4_dma_engine` | `rtl/dma/pcie_axi4_dma_engine.v` | 112 | Leaf module |
| `pcie_dll_crc32` | `rtl/dll/pcie_dll_crc32.v` | 33 | Leaf module |
| `pcie_dll_seq` | `rtl/dll/pcie_dll_seq.v` | 59 | `u_lcrc (pcie_dll_crc32)` |
| `pcie_gen3_controller_top` | `rtl/pcie_gen3_controller_top.v` | 163 | `u_ltssm (pcie_phy_ltssm)`, `u_pipe_if (pcie_phy_pipe_if)`, `u_tlp_gen (pcie_tlp_gen)`, `u_dll (pcie_dll_seq)`, `u_scrambler (pcie_phy_scrambler)` |
| `pcie_phy_ltssm` | `rtl/phy/pcie_phy_ltssm.v` | 84 | Leaf module |
| `pcie_phy_pipe_if` | `rtl/phy/pcie_phy_pipe_if.v` | 19 | Leaf module |
| `pcie_phy_scrambler` | `rtl/phy/pcie_phy_scrambler.v` | 44 | Leaf module |
| `pcie_tlp_gen` | `rtl/tl/pcie_tlp_gen.v` | 84 | Leaf module |
| `pcie_tlp_parse` | `rtl/tl/pcie_tlp_parse.v` | 67 | Leaf module |

## Sign-Off Boundaries
- RTL compilation uses `iverilog -Wall -g2005` with self-checking verification testbenches.
- Geometric DRC and Structural LVS validate polygon rules, pin label alignment, macro partitions, and PDN ring separation.
- Foundry sign-off STA (post-route SPEF) and transistor-level extraction require external OpenSTA / Magic / Netgen with Sky130 PDK decks.
