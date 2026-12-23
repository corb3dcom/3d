# Corb3D filament color change test

Use `Corb3D-Color-Change-Test-020.stl` to check whether your slicer pauses one layer early or late. The print measures 38 × 16 × 2.8 mm. A notch marks the 2.0 mm step, the last surface that should keep the original color.

## Set up the pause in Bambu Studio

1. Place the flat base on the build plate at 100% scale. Set both the first layer and the remaining layers to 0.20 mm. Disable variable layer height.
2. Slice and check for 14 layers. At layer 11, only the two tallest steps should appear in the toolpath for that layer.
3. Right-click layer 11 on the preview slider and choose **Add Pause**. The STL contains geometry only. The pause belongs after layer 10 finishes at 2.00 mm and before layer 11 prints. The preview may show 2.20 mm because that is the top of layer 11.
4. At the pause, follow your printer’s filament change procedure. Switch to a contrasting color of the same material, purge the old color and resume.

## Read the four steps

| Top height | Last layer | Expected top color |
| --- | ---: | --- |
| 1.8 mm | 9 | First |
| 2.0 mm (notched) | 10 | First |
| 2.2 mm | 11 | Second |
| 2.8 mm | 14 | Second |

If the notched top shows the second color, the swap was early. If the next step still shows the first color, the swap was late. Check the first-layer height and pause position before printing again.

Compare your print with the [Corb3D filament color change test preview](https://corb3d.com/model/filament-color-change-test-stl/).
