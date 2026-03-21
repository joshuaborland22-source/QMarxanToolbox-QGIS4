# QMarxanToolbox — QGIS 4.0 Distribution (Experimental)

[![QGIS 4.0+](https://img.shields.io/badge/QGIS-4.0%2B-93b023?logo=qgis&logoColor=white)](https://qgis.org/)
[![Marxan Compatible](https://img.shields.io/badge/Marxan-2.4.3%20%7C%204.0.5-0078d4)](https://marxansolutions.org/)
[![License: GPL v2+](https://img.shields.io/badge/License-GPLv2%2B-blue.svg)](LICENSE.md)
[![Status: Experimental](https://img.shields.io/badge/Status-Experimental-orange)]()

A community-maintained port of the [QMarxan Toolbox](https://github.com/tsw-apropos/qmarxantoolbox) for **QGIS 4.0 "Norrköping"** (Qt6/PyQt6). This distribution provides the same systematic conservation planning workflow as the original plugin — data preparation, export, calibration, and analysis of [Marxan](https://marxansolutions.org/) results — updated for the QGIS 4.x platform.

> **⚠️ Experimental Release**
> This port targets the newly released QGIS 4.0 (March 2026). It has not yet undergone extensive field testing across all platforms or with all Marxan configurations. Please report issues via the [issue tracker](https://github.com/joshuaborland22-source/QMarxanToolbox-QGIS4/issues) and consider validating critical outputs against a known QGIS 3.x / QMarxan 2.0.3 setup before relying on results for production conservation planning.

---

## What is Marxan?

[Marxan](https://marxansolutions.org/) is the world's most widely used decision-support software for systematic conservation planning. Used by over 1,300 organisations in more than 100 countries, Marxan helps planners design reserve systems that achieve biodiversity representation targets at minimum cost. It underpins protected area planning at scales from local councils to national governments and international marine spatial plans.

The QMarxan Toolbox bridges the gap between QGIS — where spatial data lives — and Marxan's non-spatial analysis engine, providing a complete in-GIS workflow for preparing inputs, running calibration, and interpreting results.

---

## What Changed in This Port

This distribution is a targeted compatibility port from QMarxan Toolbox v2.0.3 to QGIS 4.0. The changes are minimal and surgical — the goal was functional compatibility with Qt6, not a feature rewrite.

| Change | Detail |
|--------|--------|
| **PyQt6 compatibility** | Replaced the direct `from PyQt5.QtCore import QCoreApplication` import with the `from qgis.PyQt.QtCore import QCoreApplication` compatibility shim, which resolves correctly under both Qt5 and Qt6 |
| **Minimum QGIS version** | Updated `qgisMinimumVersion` from `3.0` to `4.0` in `metadata.txt` |
| **Version bump** | Plugin version incremented to `3.0.0` to reflect the major platform change |
| **Flattened structure** | Plugin files moved to the repository root (rather than nested under a `QMarxanToolbox/` subdirectory) for simpler installation from ZIP |

All underlying algorithms, parameter names, file formats, and Marxan integration logic are **unchanged** from v2.0.3. If your existing QGIS 3.x workflow produced valid Marxan inputs, this port will produce identical outputs on QGIS 4.0.

---

## Requirements

| Dependency | Notes |
|------------|-------|
| **QGIS 4.0+** | Released March 2026 — [download here](https://qgis.org/download/). Qt6 builds required. |
| **Marxan 2.4.3 or 4.0.5** | Download from [marxansolutions.org](https://marxansolutions.org/). Both the classic and Microsoft Azure Quantum-optimised versions are supported. |
| **matplotlib** | Required for calibration graphs (BLM, iteration CDF plots). See installation note below. |
| **numpy** | Typically bundled with QGIS. Verify via the QGIS Python console if unsure. |

### Installing matplotlib

If matplotlib is not already available in your QGIS Python environment, install it via the QGIS Python Console (**Plugins → Python Console**):

```python
import subprocess, sys
subprocess.check_call([sys.executable, '-m', 'pip', 'install', 'matplotlib'])
```

Alternatively, if you are using the OSGeo4W distribution on Windows:

```
# From the OSGeo4W Shell
pip install matplotlib
```

---

## Installation

### Option A — Install from ZIP (Recommended)

1. Download the latest release `.zip` from the [Releases](https://github.com/joshuaborland22-source/QMarxanToolbox-QGIS4/releases) page (or download the repository as a ZIP via **Code → Download ZIP**).
2. In QGIS 4.0, navigate to **Plugins → Manage and Install Plugins → Install from ZIP**.
3. Select the downloaded ZIP file and click **Install Plugin**.
4. The plugin will appear in the **Processing Toolbox** under *QMarxan Toolbox (3.0.0)*.

### Option B — Manual Installation

1. Clone or download this repository:
   ```bash
   git clone https://github.com/joshuaborland22-source/QMarxanToolbox-QGIS4.git
   ```
2. Copy the contents into your QGIS 4.0 plugin directory:
   - **Windows:** `%APPDATA%\QGIS\QGIS3\profiles\default\python\plugins\QMarxanToolbox\`
   - **macOS:** `~/Library/Application Support/QGIS/QGIS3/profiles/default/python/plugins/QMarxanToolbox/`
   - **Linux:** `~/.local/share/QGIS/QGIS3/profiles/default/python/plugins/QMarxanToolbox/`
3. Restart QGIS and enable the plugin via **Plugins → Manage and Install Plugins**.

> **Note:** Despite the "QGIS3" path name, QGIS 4.0 continues to use this directory structure for user profiles and plugins.

### Option C — Enable Experimental Plugins (Future)

Once the plugin is submitted to the QGIS Plugin Repository with the `experimental` flag, you will be able to install it directly from the plugin manager by enabling **Show also experimental plugins** in the plugin settings.

---

## Workflow Overview

The QMarxan Toolbox follows a structured workflow for Marxan analysis. Each step maps to one or more tools in the Processing Toolbox.

```
 ┌─────────────────────────────────────────────────────┐
 │  1. PREPARE DATA (outside QMarxan Toolbox)          │
 │     • Create planning unit layer with id, cost,     │
 │       status fields                                 │
 │     • Calculate feature contributions per PU        │
 │     • Join all features into a single table         │
 └──────────────────────┬──────────────────────────────┘
                        ▼
 ┌─────────────────────────────────────────────────────┐
 │  2. CREATE PROJECT                                  │
 │     • Create Input File and Folders                 │
 └──────────────────────┬──────────────────────────────┘
                        ▼
 ┌─────────────────────────────────────────────────────┐
 │  3. EXPORT INPUT FILES                              │
 │     • Export Boundary File      → bound.dat         │
 │     • Export Feature Files      → spec.dat,         │
 │                                   puvsp.dat,        │
 │                                   puvsp_sporder.dat │
 │     • Export Planning Unit File → pu.dat            │
 │     (Edit spec.dat to set targets)                  │
 └──────────────────────┬──────────────────────────────┘
                        ▼
 ┌─────────────────────────────────────────────────────┐
 │  4. CALIBRATE                                       │
 │     • Calibrate SPF  (ensure targets are met)       │
 │     • Estimate BLM   (quick BLM approximation)      │
 │     • Graph BLM      (cost vs boundary analysis)    │
 │     • Iteration Calibration (CDF convergence)       │
 └──────────────────────┬──────────────────────────────┘
                        ▼
 ┌─────────────────────────────────────────────────────┐
 │  5. ANALYSE & REPORT                                │
 │     • Report Features for Selected Planning Units   │
 └─────────────────────────────────────────────────────┘
```

---

## Tools Reference

The toolbox provides **nine tools** organised into four groups within the QGIS Processing Toolbox.

### 1 — Create Project

#### Create Input File and Folders

Creates the standard Marxan project directory structure (`input/`, `output/`, `pu/`, `report/`) and generates an `input.dat` control file.

**Input:** Target folder path for the new Marxan project.

---

### 2 — Export Input Files

#### Export Boundary File

Generates `bound.dat`, which describes adjacency relationships and boundary weights between planning units.

**Key parameters:**
- Planning unit layer and ID field
- Boundary method — *single value*, *measured length*, *weighted*, or *field-based*
- Boundary treatment — full, excluded perimeter, or half-value perimeter
- Output folder (Marxan `input/` directory)

#### Export Feature Files

Generates `spec.dat`, `puvsp.dat`, and `puvsp_sporder.dat` in a single step. After generation, manually edit `spec.dat` to set conservation targets using `prop`, `target`, or `targetocc` fields.

**Key parameters:**
- Planning unit layer and ID field
- Feature fields to include (multi-select)
- Output folder (Marxan `input/` directory)

#### Export Planning Unit File

Generates `pu.dat` describing each planning unit's ID, cost, and status.

**Key parameters:**
- Planning unit layer with ID, cost, and status fields
- Output folder (Marxan `input/` directory)

---

### 3 — Refine Results

#### Calibrate SPF

Iteratively adjusts Species Penalty Factor values to ensure conservation targets are met across Marxan runs.

Three adjustment methods are available:
- **As Group** (recommended) — increases SPF for all under-target features together
- **Individually** — adjusts each under-target feature independently
- **All Together** — increases all SPF values if any feature fails its target

> **Marxan 4.0.5 users:** Set `VERBOSITY=4` or higher in `input.dat` so that `MarOptTotalAreas.csv` is generated.

#### Estimate BLM

Provides a quick approximation of an appropriate Boundary Length Modifier value using the method described in Section 8.3.5 of the [Marxan Good Practices Handbook](https://marxansolutions.org/wp-content/uploads/2020/04/Marxan-Good-Practices-Handbook-v2-2013.pdf). Runs Marxan three times to estimate a useful BLM range. Suitable for preliminary analysis; use Graph BLM for authoritative results.

#### Graph BLM

Systematically tests a series of BLM values and produces cost-vs-boundary-length graphs, per-value histograms, and CSV summaries. This is the preferred method for selecting a final BLM value, as detailed in the Marxan User Manual.

#### Iteration Calibration

Tests a series of iteration counts and generates Cumulative Distribution Function (CDF) graphs for cost, boundary length, and Marxan score. Implements the method from Section 8.3.2 of the Good Practices Handbook. As CDF curves shift leftward, solution variance decreases, indicating convergence.

---

### 4 — Report

#### Report Features for Selected Planning Units

Analyses the conservation feature composition of an arbitrary selection of planning units. Select planning units in QGIS first, then run this tool.

**Output CSV columns:** Feature ID, Feature Name, Feature Count, Selected PU Count, Occurrence Percent, Feature Value Total (sum).

---

## Compatibility Notes

| Topic | Detail |
|-------|--------|
| **QGIS 3.x** | This distribution targets QGIS 4.0+ only. For QGIS 3.x, use the [original QMarxan Toolbox v2.0.3](https://github.com/tsw-apropos/qmarxantoolbox). |
| **Marxan versions** | Compatible with both Marxan 2.4.3 (classic) and Marxan 4.0.5 (Azure Quantum-optimised). |
| **Operating systems** | Tested where QGIS 4.0 is available — Windows (OSGeo4W), macOS (notarised builds), and Linux. |
| **QGIS 2.x** | Not supported. A deprecated QGIS 2.x version exists in the original repository for historical reference only. |
| **ArcMarxan Toolbox** | The QMarxan Toolbox uses the same workflow design and parameter naming conventions as the ArcMarxan Toolbox, so users transitioning between ArcGIS and QGIS environments will find a familiar interface. |

---

## Known Limitations

- The plugin has not yet been submitted to the official QGIS Plugin Repository for QGIS 4.x.
- Internal version strings in some algorithm descriptions still reference v2.0.2 (cosmetic; does not affect functionality).
- The `experimental` flag in `metadata.txt` is currently set to `False`. This will be updated to `True` prior to any plugin repository submission, pending broader community testing.
- Calibration tools that invoke the Marxan executable depend on correct path configuration and OS-level execution permissions.

---

## Contributing

Contributions, bug reports, and testing feedback are welcome. This is a community-maintained fork of a project whose original author has stepped back from active development.

**Ways to contribute:**
- **Test** the plugin on your platform and Marxan configuration and report issues
- **Report bugs** via the [issue tracker](https://github.com/joshuaborland22-source/QMarxanToolbox-QGIS4/issues)
- **Submit pull requests** for fixes, improvements, or additional Qt6 compatibility work
- **Document** your experience using the toolbox with QGIS 4.0 to help other conservation planners

If you encounter Qt6-specific issues not present in the QGIS 3.x version, please note this in your issue report — it will help isolate port-related regressions from pre-existing behaviour.

---

## Provenance and Acknowledgements

This distribution is a fork of the **QMarxan Toolbox** by **Trevor Wiens / Apropos Information Systems Inc.**, licensed under the GNU General Public License v2 or later.

The original project was [announced as no longer actively maintained](https://github.com/tsw-apropos/qmarxantoolbox) as of December 2025, with the author encouraging community forks and contributions.

- **Original author:** Trevor Wiens, Apropos Information Systems Inc.
- **Original repository:** [github.com/tsw-apropos/qmarxantoolbox](https://github.com/tsw-apropos/qmarxantoolbox)
- **Original homepage:** [aproposinfosystems.com](https://www.aproposinfosystems.com/en/solutions/qgis-plugins/qmarxan-toolbox/)
- **QGIS 4.0 port by:** Joshua Borland ([github.com/joshuaborland22-source](https://github.com/joshuaborland22-source))

The Marxan software suite is developed and maintained by the [Marxan community](https://marxansolutions.org/) with contributions from The Nature Conservancy, the University of Queensland, and Microsoft's Azure Quantum team.

---

## How to Cite

If you use this toolbox in published work, please cite both the original toolbox and the Marxan software:

> Wiens, T. QMarxan Toolbox, Version 2.0.3. QGIS 4.0 distribution (v3.0.0) maintained by J. Borland. Available at: https://github.com/joshuaborland22-source/QMarxanToolbox-QGIS4

> Ball, I.R., Possingham, H.P. and Watts, M. (2009). Marxan and relatives: Software for spatial conservation prioritisation. In *Spatial conservation prioritisation: Quantitative methods and computational tools* (eds A. Moilanen, K.A. Wilson and H.P. Possingham), pp. 185–195. Oxford University Press.

---

## License

This project is licensed under the **GNU General Public License v2 or later**. See [LICENSE.md](LICENSE.md) for the full text.
