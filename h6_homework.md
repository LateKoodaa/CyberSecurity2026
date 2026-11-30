# h6 Mature

## x) Read and summarize
 
### Summary and checklist of the assessment process (Cybermeter User Guide p. 10)

The assessment is a five-step cycle:

- **Initiate:** management decides to run the assessment, defines what is assessed and names a sponsor and a facilitator.
- **Prepare:** sponsor and facilitator define the operating area (critical services and the systems, processes and data they depend on), pick the specialists to invite, and agree on method and schedule.
- **Conduct:** the facilitator and participants fill in the self-assessment tool together.
- **Identify development activities:** the facilitator analyses the results, participants set a target level and write a prioritised development plan.
- **Perform and update:** the organisation carries out the plan, updates the assessment and reassesses when needed.

### 3 Cybermeter maturity model (p. 11-14)

Cybermeter is made up of 11 domains, which contain 52 objectives in total, and each objective is assessed through a set of practices. Each practice is rated as not, partly, mostly or completely implemented, and only the last two count as implemented. The maturity level runs from 0 to 3, where level 1 means basic but ad hoc activity, level 2 means documented processes with defined roles and resources, and level 3 means activity steered by policy and continuously improved. An objective reaches level 1 when all of its level 1 practices are implemented. Levels 2 and 3 additionally require all practices of the lower levels and more than half of that level's own practices. The domain level is the level of its weakest objective. The model is a lighter version of the US C2M2 model, and the target level should be set based on the organisation's own risks and business goals rather than aiming for level 3 everywhere.

### The Cybermeter maturity report (p. 23)

- A detailed report for security, risk management and technical staff, used for analysis and internal development.
- Shows the maturity level 0-3 for each of the 11 domains as a graph, plus the level of each objective next to it.

### Kybermittari spreadsheet

- An offline Excel workbook. The Summary sheet has the language selection (Finnish/English).
- One sheet per domain. Each practice row has a dropdown for the four answer options and space for comments/evidence.
- The workbook calculates the objective and domain levels automatically and draws the summary graphs.

## a) Make-belief analysis
 
Two practices from ACCESS-1 (Establish and Maintain Identities):
 
- **1c (level 1):** Identities are deprovisioned, at least in an ad hoc manner, when no longer required.
- **1f (level 2):** Identities are deprovisioned within organization-defined time thresholds when no longer required.

**People:** Mira (security specialist), Jari (HR manager), Riikka (CFO).
 
**Mira:** 1c. Do we remove accounts when people leave?
 
**Jari:** Yes, HR sends a ticket to IT.
 
**Riikka:** Usually. We still paid licences for a few people who had left.
 
**Mira:** Then *Mostly implemented*. 1f asks if there is a defined time limit. Is there?
 
**Jari:** No, nothing written.
 
**Mira:** Then *Partially implemented*. We should agree that access is removed on the last working day.
 
**Result:** 1c Mostly implemented, 1f Partially implemented.

<img width="1507" height="495" alt="image" src="https://github.com/user-attachments/assets/b52b0013-66d7-4717-a8cb-83b568338003" />


## b) Sucks or succeeds

**Useless if:**
- One person fills in the sheet alone, so nobody discusses anything.
- Only IT people take part and miss problems in HR, finance or operations.
- Answers are guesses without comments or evidence.
- The results are shown once and no development plan follows.
- The target is level 3 everywhere, which is too much to fix at once.

**Useful if:**
- People from different departments discuss together. In my story, HR and finance found the gap, not IT.
- Management gets a simple, common view of where the organisation stands.
- Targets are set based on real risks and gaps get owners and deadlines.
- The assessment is repeated later to see if things actually improved.

## c) Competition

**CIS Controls v8.1** is a prioritised list of 18 controls and 153 safeguards. Implementation Group 1 (56 safeguards) is the basic minimum for every organisation.
- Benefits: concrete and technical, easy to turn into tasks, clear starting point for small organisations.
- Downsides: focuses on technology more than management and processes and is not made for Finnish organisations.

**NIST Cybersecurity Framework 2.0** groups security into six functions: Govern, Identify, Protect, Detect, Respond and Recover. Organisations describe their current and target state with Profiles.
- Benefits: internationally known and understandable for management. Kybermittari is partly based on it.
- Downsides: says *what* to achieve but not *how* and does not calculate maturity levels the way Kybermittari does.

Compared to these, Kybermittari's strengths are that it is free, in Finnish and made for Finnish organisations.

### References

- Traficom: Cybermeter, National framework for the assessment of cybersecurity capabilities, User guide, version 1.0. https://terokarvinen.com/kybermittari/files/Kybermittari_Cybermeter_User_Guide_V1.pdf
- Traficom: Kybermittarin arviointityökalu v2.1. https://terokarvinen.com/kybermittari/files/Kybermittarin%20arviointity%C3%B6kalu_v2.1_20230829.xlsx
- Karvinen, T.: Kybermittari - Traficom security maturity spreadsheet. https://terokarvinen.com/kybermittari/
- Traficom: Kybermittari - Cybermeter. https://kyberturvallisuuskeskus.fi/en/our-services/situation-awareness-and-network-management/kybermittari
- Center for Internet Security: Guide to Implementation Groups (IG), CIS Critical Security Controls v8.1. https://www.cisecurity.org/insights/white-papers/guide-implementation-groups-ig-cis-critical-security-controls-v8-1
- Center for Internet Security: CIS Critical Security Controls Implementation Groups. https://www.cisecurity.org/controls/implementation-groups
- NIST: The NIST Cybersecurity Framework (CSF) 2.0, NIST CSWP 29. https://doi.org/10.6028/NIST.CSWP.29
