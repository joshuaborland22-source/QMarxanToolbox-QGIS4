# QMarxan Toolbox

QMarxan Toolbox for QGIS 4.0+

The QMarxan Toolbox provides a toolbox-based approach to creating inputs for Marxan as well as for calibration and examining the results. This tool has the same workflow and parameter naming as the ArcMarxan Toolbox.

## QGIS 4.0 Port

This version has been ported to QGIS 4.0 (Qt6/PyQt6) with the following changes:

- Replaced direct `PyQt5` imports with `qgis.PyQt` compatibility layer
- Updated `qgisMinimumVersion` to 4.0

## Requirements

- QGIS 4.0+
- matplotlib (install via QGIS Python console: `import pip; pip.main(['install', '--target', '<user-python-path>', 'matplotlib'])`)
- numpy (bundled with QGIS)

## Installation

1. Download the latest release zip file
2. In QGIS, go to Plugins > Manage and Install Plugins > Install from ZIP
3. Select the downloaded zip file

## License

GPL v2+. See [LICENSE.md](LICENSE.md) for details.

## Original Author

Apropos Information Systems Inc (tsw.web@gmail.com)
Homepage: https://www.aproposinfosystems.com/en/solutions/qgis-plugins/qmarxan-toolbox/
