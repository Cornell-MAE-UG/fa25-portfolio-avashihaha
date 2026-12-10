---
layout: project
title: "MAE3270 Final Project: Torque Wrench Design"
description: "Redesigning a 600 in-lbf torque wrench with hand calculations, Python, material selection, and FEM"
technologies: [ANSYS, Fusion 360, Python, Ansys Granta]
image:
---

<h2>Table of Contents</h2>
<ul>
  <li><a href="#overview">Project Overview</a></li>
  <li><a href="#design">Design and Material Selection</a></li>
  <li><a href="#results">Results</a></li>
  <li><a href="#report">Full Report</a></li>
</ul>

<hr>

<h2 id="overview">Project Overview</h2>

<p>
For MAE 3270, Elaine Wang and I redesigned a torque wrench rated at 600 in-lbf. We analyzed a baseline M42 steel design by hand, in Python, and in ANSYS, then chose a new material and geometry and repeated the analysis.
</p>

<hr>

<h2 id="design">Design and Material Selection</h2>

<ul>
  <li><strong>Screening.</strong> Used Ansys Granta to compare yield strength and fracture toughness, each normalized by Young's modulus, and shortlisted five alloys.</li>
  <li><strong>Optimization.</strong> Used a Python script to size candidate geometries and compare deflection, stress, safety factors, weight, and cost.</li>
  <li><strong>Final design.</strong> Ti-12Mo-6Zr-2Fe (TMZF) titanium beta alloy with a 0.40 in x 0.38 in handle section and a 16 in load distance.</li>
</ul>

<hr>

<h2 id="results">Results</h2>

<table>
  <tr><th>New design</th><th>Hand calculation</th><th>ANSYS</th></tr>
  <tr><td>Maximum deflection</td><td>2.27 in</td><td>2.31 in</td></tr>
  <tr><td>Maximum normal stress</td><td>59.2 ksi</td><td>99.3 ksi (magnitude)</td></tr>
</table>

<p>
Deflection agreed within 1.9%. The FEM stress peak is higher because it occurs at the sharp corner where the handle meets the square drive, which the nominal beam formula does not capture. Estimated weight is 0.44 lb and material cost is $6.65.
</p>

<hr>

<h2 id="report">Full Report</h2>

<iframe
  src="{{ '/assets/images/MAE3270_FinalProject_TorqueWrench.pdf' | relative_url }}"
  width="100%"
  height="900"
  style="border:0;">
</iframe>

<p><a href="{{ '/assets/images/MAE3270_FinalProject_TorqueWrench.pdf' | relative_url }}">Open the report PDF in a new tab</a></p>
