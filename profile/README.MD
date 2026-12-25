<h1 align="center">CNC-Master</h1>

<p align="center">
  <b>Free tools and knowledge for the CNC shop floor.</b><br>
  For CNC programmers, machinists, inspectors and small machine shops.
</p>

<p align="center">
  <a href="https://cnc-master.xyz/en/">Website</a> ·
  <a href="https://cnc-master.xyz/en/academy/">Academy</a> ·
  <a href="https://cnc-master.xyz/en/gedit/">gEdit</a> ·
  <a href="https://github.com/CNC-Master-xyz/DimoMark">DimoMark</a> ·
  <a href="mailto:info@cnc-master.xyz">Contact</a>
</p>

<p align="center">
  Free · Open source · Works offline · No account · Windows, macOS, Linux
</p>

---

## gEdit: the NC code editor

<a href="https://cnc-master.xyz/en/gedit/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CNC-Master-xyz/.github/main/profile/img/gedit-nc-editor-backplot-milling-dark.png">
    <img src="https://raw.githubusercontent.com/CNC-Master-xyz/.github/main/profile/img/gedit-nc-editor-backplot-milling-light.png" alt="gEdit NC code editor with a Fanuc milling program, the Program Map and a 3D backplot of the tool path" width="100%">
  </picture>
</a>

Read, examine, change and compare NC programs after the post-processor has made them.

- Fanuc, Heidenhain Klartext, Sinumerik 840D and Okuma OSP
- Backplot of the tool path: 2D for turning, 3D for milling
- Help text for each code, and an inspector for each block
- Compare two versions of a program
- Channels of a multi-channel program side by side
- Safe commands: renumber, translate, rotate, mirror, scale feed rates
- Your own Python scripts

**[What gEdit does](https://cnc-master.xyz/en/gedit/)** · **[Download](https://github.com/CNC-Master-xyz/gEdit/releases/latest)** · **[Source code](https://github.com/CNC-Master-xyz/gEdit)** · MIT licence

---

## DimoMark: drawing ballooning and inspection reports

<a href="https://github.com/CNC-Master-xyz/DimoMark">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CNC-Master-xyz/.github/main/profile/img/dimomark-drawing-ballooning-dark.png">
    <img src="https://raw.githubusercontent.com/CNC-Master-xyz/.github/main/profile/img/dimomark-drawing-ballooning-light.png" alt="DimoMark drawing ballooning: a balloon on a PDF drawing, the limits of the fit 8 f7 from ISO 286 and the list of characteristics" width="100%">
  </picture>
</a>

Open the drawing of your customer. DimoMark numbers each dimension with a balloon, calculates the limits and writes the inspection report.

- PDF drawings, scans and photos
- Automatic detection of dimensions, tolerances, fits and notes, with a review queue
- Limits from ISO 2768-1 and ISO 286, each one explained
- Measured values for each part, with pass or fail
- Check sheet, inspection report, first article inspection form and initial sample report
- Export as ballooned PDF, CSV, Excel, JSON and QIF
- English and German

> **Alpha version.** DimoMark is new and for tests. Compare each result with the drawing, and tell us what you find.

**[Releases](https://github.com/CNC-Master-xyz/DimoMark/releases)** · **[Source code](https://github.com/CNC-Master-xyz/DimoMark)** · **[Report a problem](https://github.com/CNC-Master-xyz/DimoMark/issues)** · Apache 2.0 licence

---

## More projects

| Project | What it is |
|---|---|
| **[NCView](https://github.com/CNC-Master-xyz/NCView)** | A small, fast viewer for G-code. Open a program, read it, close it. |
| **[NCXchange](https://cnc-master.xyz/en/ncx/)** | A neutral intermediate format for NC code, independent of the control vendor. |
| **[NC-Code](https://github.com/CNC-Master-xyz/NC-Code)** | NC code examples for different CNC controls. |
| **[Table rotation macro](https://github.com/CNC-Master-xyz/CNC-Table-rotation-macro)** | CNC macros that calculate the work offset again after a table rotation. |

## CNC-Master Academy

The **[Academy](https://cnc-master.xyz/en/academy/)** explains NC code from the start: G-code basics, CAD and CAM practice, and reference tables for Fanuc, Heidenhain, Hurco, Mazak, Okuma and Siemens controls. It is available in English and German.

## Contact

Did you find an incorrect code in a table, or a problem in a tool? Open an issue in the repository of the project, or write to [info@cnc-master.xyz](mailto:info@cnc-master.xyz).
