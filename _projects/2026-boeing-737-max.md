---
layout: project
title: "Boeing 737 MAX: Holistic Engineering Failure Analysis"
description: "A systems-level case study of flight-control design, human factors, safety assurance, certification and engineering ethics."
technologies:
  - Systems Engineering
  - Root Cause Analysis
  - Qualitative Risk Assessment
  - Engineering Ethics
image: /assets/boeing-737-max-framework.svg
imagealt: "Six dimensions of the Boeing 737 MAX systems safety case study"
---

**Final course exercise | Engineering portfolio**

This project examines the 2018 and 2019 Boeing 737 MAX accidents as a sociotechnical systems failure. Its objective is to identify how technical, human, organizational and regulatory weaknesses interacted and to develop transferable engineering assurance lessons.

[Download the complete project package (ZIP)]({{ '/assets/boeing-737-max-case-study.zip' | relative_url }}) — includes the full report, safety barrier analysis, risk register, corrective action matrix and references.

## 1. Background and problem definition

The 737 MAX program was developed as an evolution of the 737 family. The aircraft incorporated larger, more fuel-efficient engines and associated aerodynamic changes. The Maneuvering Characteristics Augmentation System (MCAS) was introduced to support required handling characteristics at elevated angles of attack. It was not a general-purpose autopilot or a substitute for all stall protection. [S3, S8]

An angle of attack (AOA) describes the angular relationship between a wing reference line and the approaching airflow. AOA information is important because it helps characterize the aerodynamic state of an aircraft. However, a sensor reading is an estimate of that state, not a guarantee that the measured value is correct. A safety-critical controller must account for this distinction.

Two 737 MAX 8 aircraft were lost in separate accidents: Lion Air Flight 610 in Indonesia on 29 October 2018 (189 fatalities) and Ethiopian Airlines Flight 302 in Ethiopia on 10 March 2019 (157 fatalities). Both accidents involved erroneous AOA information and the effects of the original MCAS design. [S1, S3] Their similarities establish a compelling reason to examine shared aircraft design and assurance processes; their differences prevent reducing the cases to an identical sequence of events.

## 2. Evidence and approach

The analysis uses public evidence from the NTSB, FAA, Joint Authorities Technical Review (JATR), congressional committee and French BEA. The Indonesian KNKT and Ethiopian EAIB investigation reports are included as primary-report references for further reading. The case study distinguishes observed or reported findings from retrospective interpretation and proposed controls. The analysis boundary includes aircraft design, maintenance, flight operations, manufacturer management, and government oversight.

There are four analytical steps: characterize the hazardous condition; identify preventive and mitigative barriers; evaluate how the organizations responsible for those barriers interacted; and map corrective actions to verifiable evidence. This is a qualitative analysis, not an attempt to reconstruct either flight or calculate accident probabilities.

## 3. Technical and aerodynamic considerations

### 3.1 Design purpose

Changes to the aircraft configuration altered handling characteristics under some high-AOA conditions. MCAS contributed to achieving the desired pitch-handling characteristics. This illustrates an important systems engineering principle: an airframe change can introduce new control-system requirements, which in turn create new hardware, software, human-interface and verification obligations. [S8]

### 3.2 Sensor dependence and fault containment

The original implementation could rely on a single AOA input for MCAS operation. The FAA identified a hazardous interaction involving erroneous sensor data, unintended stabilizer trim and competing flight-deck indications. [S2] The engineering issue was not simply a defective sensor: the design allowed faulty input to influence a safety-critical function without sufficient independent validation and containment.

Physical duplication of sensors alone does not establish functional redundancy. The architecture must detect disagreement, define a safe response to uncertain input, preserve operator authority and consider common-cause failures. The designer must demonstrate these characteristics at the level of the complete aircraft, not merely in isolated software unit tests.

### 3.3 Hazard assessment and change control

JATR identified shortcomings in integrated evaluation of MCAS as a complete aircraft function. [S4] A safety assessment may be internally consistent while remaining inadequate if the assumptions, system boundaries or interfaces are incomplete. Whenever a design change modifies control authority or failure consequences, the affected hazards, requirements, tests and training materials should be re-evaluated together.

A proposed design review gate should therefore require a traceable connection between each hazardous condition, its mitigation, relevant assumptions and objective verification evidence. Any unresolved safety-significant change should receive independent disposition before release.

## 4. Comparative accident analysis

| Dimension | Lion Air 610 | Ethiopian Airlines 302 |
|---|---|---|
| Date | 29 October 2018 | 10 March 2019 |
| Aircraft | 737 MAX 8 | 737 MAX 8 |
| Fatalities | 189 | 157 |
| Common design vulnerability | Erroneous AOA input and original MCAS behavior | Erroneous AOA input and original MCAS behavior |
| Case-specific focus | Maintenance history, sensor replacement and information transfer | Flight-deck workload and the analysis of crew performance |
| Investigation | Indonesian KNKT | Ethiopian EAIB, with international participation |

Sources: S1, S3, S6, S7. The table is intentionally limited to broad system-level comparisons.

The Lion Air case demonstrates the importance of treating maintenance discrepancies, component calibration and communication between operational teams as integral to flight safety. The Ethiopian case reinforces the need for designs that remain manageable when pilots encounter several unexpected indications. Neither conclusion means that maintenance or flight crews alone were responsible for the losses.

## 5. Human factors and maintenance

The NTSB challenged assumptions used to predict pilot recognition and corrective action under unexpected failure conditions. [S1] Real operators experience workload, conflicting information, uncertainty and time pressure. A design should not rely on idealized human performance as its primary defense against a catastrophic malfunction.

An effective human-machine interface communicates the presence of an abnormal condition, clarifies which information may be unreliable and helps the operator understand the state of automation. Documentation, simulator training and crew coordination are complementary controls. Their effectiveness should be demonstrated with representative operators in realistic scenarios rather than inferred from familiarity with the prior aircraft variant.

Maintenance is similarly a part of the safety architecture. Component traceability, installation checks, calibration verification and accurate transfer of unresolved discrepancies support the integrity of information used by the controller. Training cannot compensate indefinitely for ambiguous diagnostics or unreliable inputs.

The BEA and NTSB supported additional examination of crew-performance issues in the Ethiopian investigation. [S5, S6] This disagreement about the completeness of the report should be acknowledged rather than treated as proof of a single disputed causal theory. A systems analysis incorporates both design obligations and operational context without presuming that the people involved had perfect information.

## 6. Organizational and commercial factors

The congressional committee identified competitive and production pressures, shortcomings in design assumptions, failures of transparency and concerns about the relationship between Boeing and its regulator. [S3] Commercial objectives such as cost efficiency, delivery schedules and fleet commonality are legitimate engineering constraints only after minimum safety obligations are satisfied.

The organizational hazard arises when the same management chain that owns financial and schedule commitments can exert inappropriate influence over decisions about technical acceptability. Engineering authority should have a protected mechanism for escalating unresolved safety concerns and pausing release. Incentives should reward discovery and resolution of hazards, not the absence of reported problems.

An integrated change-control board should include design, software, human factors, maintenance, airworthiness and independent safety representatives. It should record dissent, define accountable decision owners and retain the evidence supporting each risk-acceptance decision.

## 7. Certification and regulatory oversight

Delegation allows qualified manufacturer personnel to perform certain certification functions on behalf of the FAA. The existence of delegation does not automatically imply regulatory failure; however, its credibility depends on independence, adequate resources and effective oversight. JATR recommendations emphasized strengthening technical oversight and an integrated aircraft-level safety approach. [S4]

Safety assurance and compliance demonstration are related but distinct: compliance establishes conformity to applicable requirements; assurance establishes confidence that hazards are adequately addressed within the intended operating context. Both are necessary. A complete compliance record must remain open to reassessment when new safety evidence appears.

The FAA's post-accident review retained direct responsibility for approval findings associated with the MCAS changes. [S8] This illustrates how independent review can be increased when uncertainty or potential consequences justify it.

## 8. Engineering ethics and stakeholders

The principal ethical obligation is protection of human life and public welfare. The engineering team must communicate material safety limitations accurately, challenge unsupported assumptions, and avoid representing incomplete evidence as a completed safety case. Confidentiality and commercial sensitivity cannot justify suppressing safety-critical information from the appropriate decision makers.

| Stakeholder | Primary responsibility | Proposed assurance mechanism |
|---|---|---|
| Design engineers | Safe requirements and design | Independent hazard and requirements review |
| Program leadership | Resources and accountable decisions | Protected escalation and release gates |
| Regulatory authority | Certification and continuing oversight | Risk-based independent compliance checks |
| Airlines | Operational readiness | Verified training and reporting processes |
| Maintenance organizations | Component and aircraft integrity | Traceable records and verified checks |
| Passengers and crews | Recipients of safety protection | Transparent reporting and effective risk controls |

An ethical dilemma arises when reporting a safety issue could delay delivery or increase cost. The defensible decision is to document the evidence, escalate through an independent technical authority and resolve the safety concern before release. The cost of delaying a program cannot serve as evidence that a hazard is acceptable.

## 9. Corrective actions and residual risk

The FAA's 2020 airworthiness directive required replacement flight-control and display software, revised operating documentation, wiring modifications, sensor testing and a readiness flight. [S2] The associated return-to-service review also addressed pilot training and maintenance. [S8] Boeing described its software revision as adding safeguards against inaccurate AOA input. These measures strengthened fault containment and operational readiness; they do not eliminate the need to monitor continuing airworthiness.

Additional proposed assurance measures include independent approval of safety-significant design changes, validation of human performance assumptions, documented management of engineering dissent and periodic audits of corrective-action effectiveness. These are portfolio recommendations, not assertions that specific organizations have failed to implement them since 2020.

A corrective action is not closed merely because a document or software update has been released. Closure requires implementation evidence, verification against the original hazard and an accountable decision about residual risk. See the companion corrective action matrix for proposed evidence and responsible functions.

## 10. Lessons transferable to engineering practice

- Define safety requirements at the system boundary, including operators and supporting organizations.
- Validate assumptions against realistic use and degraded conditions.
- Establish independent checks that do not depend on the same failure mechanism.
- Revisit safety assessments after changes to interfaces, authority or operating context.
- Maintain transparent reporting channels and clear accountability for unresolved hazards.
- Treat certification as part of a continuing safety lifecycle rather than a one-time milestone.

For mechanical and aerospace engineering, the case demonstrates why aerodynamic design, control systems and human-machine interfaces cannot be developed in isolation. For other high-consequence systems, including energy, marine and industrial equipment, the same principle applies: failure containment and organizational independence must be built into the architecture.

## 11. Conclusion

The two accidents demonstrate the inadequacy of a narrow component-failure explanation. Although the unsafe original flight-control design is central to understanding the losses, the broader engineering challenge involved assumptions, interfaces, maintenance, organizational incentives and oversight. A more robust approach would integrate these concerns into the safety lifecycle from initial requirements through operation and corrective action.

The central lesson is that safety is an emergent property of the complete engineered and organizational system. It cannot be guaranteed by a reliable component, a trained operator or regulatory approval in isolation. Engineering decisions must preserve independent defenses and produce credible evidence that foreseeable failures remain manageable.

## Limitations

This is a retrospective, qualitative educational study. It does not use proprietary design documents or flight recorder datasets, calculate flight dynamics, establish statistical probabilities, or assess current fleet safety. Detailed accident-report findings should be checked in the primary reports before further use. See the evidence register below for provenance and the risk register in the downloadable project package for illustrative screening judgments.

## Supplemental safety barrier analysis

This conceptual defense-in-depth model is an original analytical synthesis based on S1–S4, S6 and S8, not an official accident reconstruction. It evaluates where preventive and mitigative controls should operate.

| Barrier | Intended function | Historical concern | Verification concept |
|---|---|---|---|
| System requirements | Define tolerable aircraft-level failure behavior | Incomplete integration of MCAS into safety evaluation | Independent requirements-to-hazards audit |
| Input integrity | Prevent unsafe reliance on erroneous information | Original single-input dependence | Demonstrated disagreement handling |
| Control containment | Keep degraded behavior within safe limits | Hazardous unintended trim effects | Independent system-level verification |
| Human interface | Enable diagnosis and effective response | Combined indications and unvalidated response assumptions | Representative human factors evaluation |
| Maintenance assurance | Preserve sensor and system integrity | Component and discrepancy-management concerns | Traceable calibration and installation evidence |
| Independent oversight | Challenge incomplete safety arguments | Fragmented assessment and delegation concerns | Independent approval records |
| Continued airworthiness | Detect and act on emerging risks | Need for prompt risk reassessment | Documented escalation and review of fleet reports |

## Qualitative risk screening

The companion register uses severity and likelihood-of-exposure judgments on ordinal scales from 1 to 5. Severity ranges from negligible (1) to catastrophic (5). Exposure judgment ranges from very low concern (1) to very high concern (5). No empirical failure frequencies are implied. Because the historical denominator and exposure data are unavailable, these are illustrative review-priority values only.

Score = severity × exposure judgment. Scores 15–25 are high, 8–14 medium, 1–7 low. Any severity-5 hazard requires independent review regardless of the product. Do not interpret this as an FAA risk matrix or an airworthiness acceptance criterion.

## Closure philosophy

A barrier is credible when its design, independence, verification evidence, implementation status and monitoring owner are explicit. Risk reduction must be demonstrated rather than assumed from a planned action. Residual risk is intentionally not numerically scored because implementation and operational evidence are outside the scope of this portfolio.

## References and evidence register

IDs used throughout the repository are stable references. Sources are linked, not reproduced. Public findings are paraphrased; original analysis and proposed controls are identified separately.

| ID | Source | Evidence used and limitations |
|---|---|---|
| S1 | [NTSB: Investigation of Lion Air Flight 610 and Ethiopian Airlines Flight 302](https://www.ntsb.gov/investigations/pages/DCA19RA017-DCA19RA101.aspx) | Accident dates and outcomes; recommendations A-19-10 through A-19-16 on pilot response and alerts. NTSB participated under Annex 13; it was not the lead investigating authority. |
| S2 | [FAA: Airworthiness Directive 2020-24-02, 20 November 2020](https://www.govinfo.gov/content/pkg/FR-2020-11-20/html/2020-25844.htm) | Original unsafe condition and mandatory corrective measures; see Summary of Final Rule and paragraphs (g)–(m). Historical directive, not a statement of all current requirements. |
| S3 | [U.S. House Committee on Transportation and Infrastructure: Final report announcement, September 2020](https://democrats-transportation.house.gov/news/press-releases/after-18-month-investigation-chairs-defazio-and-larsen-release-final-committee-report-on-boeing-737-max) | Organizational and oversight themes; congressional investigation, not an Annex 13 accident determination. [Full report landing page](https://democrats-transportation.house.gov/committee-activity/boeing-737-max-investigation). |
| S4 | [Joint Authorities Technical Review, October 2019](https://www.faa.gov/sites/faa.gov/files/2021-08/Final_JATR_Submittal_to_FAA_Oct_2019.pdf) | Executive summary, recommendations R5–R6: oversight independence and integrated aircraft safety evaluation. |
| S5 | [NTSB: Additional comments on Ethiopian final report, 24 January 2023](https://www.ntsb.gov/news/press-releases/Pages/NR20230124.aspx) | Investigation disagreements and human-factors context. |
| S6 | [BEA: Ethiopian Airlines accident investigation page and comments, January 2023](https://bea.aero/en/investigation-reports/notified-events/detail/accident-to-the-boeing-737-registered-et-avj-and-operated-by-ethiopian-airlines-on-10-03-2019-near-bishoftu-investigation-led-by-eaib-ethiopia/) | EAIB final report link and BEA's perspective on crew-performance analysis; distinguishes shared MCAS conclusions from disputed issues. |
| S7 | [KNKT: Lion Air final investigation report, KNKT.18.10.35.04 (October 2019), mirrored copy](https://www.flightradar24.com/blog/wp-content/uploads/2019/10/JT610-PK-LQP-Final-Report.pdf) | Primary report for further reading on maintenance, contributing factors and safety recommendations; linked copy is externally hosted. The full report was not independently reviewed for this portfolio. |
| S8 | [FAA: Summary of the FAA's Review of the Boeing 737 MAX, 18 November 2020](https://www.faa.gov/sites/faa.gov/files/2022-08/737_RTS_Summary.pdf) | Executive summary, return-to-service review, changes, independent evaluation and scope boundaries. See also [Boeing's software update explanation](https://www.boeing.com/commercial/737max/737-max-update/737-max-software-updates) for manufacturer's explanation of MCAS purpose. |

## Evidence interpretation

The FAA review predates the Ethiopian final report. The BEA and NTSB later identified areas of disagreement with that report. These publications have different purposes and must not be treated as interchangeable. The portfolio does not resolve disputed technical details or make independent findings of legal liability.
