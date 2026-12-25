<p align="center"><img src="assets/banner.svg" width="100%" alt="Functional Safety: Lane Assistance: A full ISO 26262 safety case for a lane keeping feature"></p>

> *A learning project from 2018, kept for reference and no longer maintained. Newer work is on [the project map](https://sharathsrini.github.io/map/).*

A lane assistance system nudges the steering wheel when a car drifts out of its lane, and keeps it there. Done wrong, it can steer a car off the road. This project works through ISO 26262, the automotive functional safety standard, to make sure it cannot: from what could go wrong, to how risky each failure is, to the requirements and architecture that keep it safe.

### How a safety case is built

```mermaid
flowchart LR
    P["1. Safety plan<br/>roles, process"] --> H["2. Hazard analysis<br/>and risk assessment<br/>→ ASIL per hazard"]
    H --> F["3. Functional<br/>safety concept<br/>safety goals → requirements"]
    F --> T["4. Technical<br/>safety concept<br/>allocate to hardware and software"]
    T --> S["5. Software requirements<br/>and architecture"]
```

The key hazard: the lane departure warning vibrates the wheel too hard or for too long, so the driver loses control. Each hazard gets an ASIL (A lowest to D highest) from how severe, how likely and how controllable it is, and the higher the ASIL the stricter every later requirement.

### Architecture

<table>
<tr><td width="50%" align="center"><img src="Submission/Architecture_Diagrams/graphic_asset_1.png" width="100%" alt="Item and subsystem boundaries"><br><sub>Item and subsystem boundaries</sub></td><td width="50%" align="center"><img src="Submission/Architecture_Diagrams/graphic_asset_3.png" width="100%" alt="Software architecture with safety blocks and ASILs"><br><sub>Software architecture with safety blocks and ASILs</sub></td></tr>
</table>

### Documents

| Document | Folder |
|---|---|
| Safety plan | [`Submission/01_SafetyPlan_LaneAssistance_Template.docx`](Submission/01_SafetyPlan_LaneAssistance_Template.docx) |
| Hazard analysis and risk assessment | [`Template_Files/02_HazardAnalysisAndRiskAssessment_Template.xlsx`](Template_Files/02_HazardAnalysisAndRiskAssessment_Template.xlsx) |
| Functional safety concept | [`Submission/03_FunctionalSafetyConcept_LaneAssistance.docx`](Submission/03_FunctionalSafetyConcept_LaneAssistance.docx) |
| Technical safety concept | [`Submission/04_TechnicalSafetyConcept_LaneAssistance (1).docx`](Submission/04_TechnicalSafetyConcept_LaneAssistance%20%281%29.docx) |
| Software requirements and architecture | [`Submission/05_SoftwareRequirementsAndArchitecture_LaneAssistance.docx`](Submission/05_SoftwareRequirementsAndArchitecture_LaneAssistance.docx) |

Built for the Udacity Self-Driving Car Engineer Nanodegree; the templates are Udacity's, the analysis is mine.

### Credits

A project of Udacity's Self-Driving Car Engineer Nanodegree. The files in `Template_Files/` and the item under study are Udacity's, under the MIT licence in [`LICENSE`](LICENSE). The filled-in documents in `Submission/` are mine. It is an exercise, not a certified safety case.

---

<sub>By <a href="https://github.com/sharathsrini">Sharath Srinivasan</a> · more work at <a href="https://sharathsrini.github.io">sharathsrini.github.io</a></sub>
