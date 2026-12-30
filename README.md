# Survey tools

Both tools run locally in your browser. Drawing files stay on your device.

| Tool | Purpose |
| --- | --- |
| [Cross Sections](https://mogo2721.github.io/survey/cross-sections/) | Generate regularly spaced section lines along a DXF centreline. |
| [Ramp Toe Lines](https://mogo2721.github.io/survey/) | Open the Ramp Toe Lines workspace. |

## Cross Sections

[Download the Windows ZIP](https://mogo2721.github.io/survey/cross-sections/CrossSections-Windows.zip) for offline use. Extract it and open `CrossSections.html` in Edge or Chrome. The ZIP includes a synthetic ramp and its expected output.

1. Choose an ASCII DXF containing a model-space 2D or 3D POLYLINE or an XY LWPOLYLINE. Select the centreline if the file contains several polylines.
2. Check the gold arrow. It marks the start and forward direction, which determine left and right.
3. Enter the spacing, first chainage and arm lengths in the drawing's units. Use **90° horizontal** and **0° vertical** for level sections perpendicular to the centreline in plan.
4. Check the preview and choose **Download DXF**. The output contains one LINE entity per station on the `CROSS_SECTIONS` layer. The source centreline stays out of the export.

Spacing follows horizontal chainage. At corners the tool bisects the incoming and outgoing headings. It interpolates elevations along 3D segments. The horizontal angle runs clockwise from the forward tangent to the right arm. A positive vertical angle raises the right end and lowers the left. Arm lengths are measured along the inclined section.

Check units, elevations and intersections on tight bends before using the output. The example ramp should produce 16 sections at the default settings.
