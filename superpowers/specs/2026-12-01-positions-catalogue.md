# Positions catalogue (post-holders and roles) and the A → B plan

Internal spec, 2026-12-01. Origin: task #1428 (customer-defined roles).
Plan A ("positions") first, then B (wider permission matrix and scope fixes).

**Sources.** Rule text was read from these sources:
- legislation.gov.uk: UK-retained copies of EU 965/2012, 1178/2011 and 1321/2014. The wording matches EASA except where a row says otherwise.
- EASA FAQs.
- eCFR: Title 14, current as of 2026-11-27.
- ICAO Doc 9841 (3rd ed.) and Annex 6 Parts I, II and III.
- Bolivia RAB 119 and RAB 141, as a sample of the LAR (SRVSOP) family.

EUR-Lex blocked automated access, so most EASA AMC text is cited through EASA FAQs. Items marked **UNVERIFIED** still need a read of the primary text before seeding.

Flylogs regulator values map as follows: `easa` and `caa` use the EASA column, `faa` uses FAA, and `oaci` uses ICAO / LAR.

**Status codes**
- **NP**: a post the rule says must be nominated, appointed or designated.
- **NP?**: NP only under a condition, e.g. the ATO gives flight training, or some other trigger.
- **Q**: a qualification or function the rule requires. It is held by many people and is not a management post.
- **AMC**: the title comes from AMC, GM or ICAO guidance.
- **IND**: an industry title with no rule basis.

---

## 1. Training organisations: `school` (ATO / DTO)

### Management / post-holders

| Position | Abbr | EASA / UK | FAA | ICAO / LAR | Status | Suggested account type |
|---|---|---|---|---|---|---|
| Accountable manager | AM | ORA.GEN.210(a) | — | Accountable executive, Doc 9841 §1.3.2(a); *gerente responsable* RAB 141.135(c) | NP | 100 Company Administrator |
| Compliance monitoring manager (quality manager) | CMM | ORA.GEN.200(a)(6); ORA.GEN.210(b) | — | Quality manager, Doc 9841 §1.3.2(d) | NP (function) | 110 |
| Safety manager | SM | AMC to ORA.GEN.200(a)(3) | — | Doc 9841 §1.3.2(f); Annex 19 App 2 | AMC / NP (ICAO) | 110 |
| Head of training | HT | ORA.ATO.210(a); DTO.GEN.210(a)(2) | — | Doc 9841 §1.3.2(b) | NP | 135 Trainings Manager |
| Deputy head of training | DHT | DTO.GEN.250(b)(1), one per extra aerodrome | — | — | NP? | 135 |
| DTO representative | — | DTO.GEN.210(a)(1); may be the HT, DTO.GEN.210(b) | — | — | NP (DTO) | 100 |
| Chief flight instructor | CFI | ORA.ATO.210(b), if flight training | — | Doc 9841 App A §9.1 | NP? | 150 (today labelled "Chief Pilot") |
| Chief theoretical knowledge instructor | CTKI | ORA.ATO.210(c), if theory | — | Chief ground instructor, Doc 9841 App A §9.1 | NP? | 135 or 175 |
| Chief instructor (per approved course) | CI | — | 141.33(b), 141.35 | *Jefe instructor*, RAB 141.210(e)(1), 141.215 | NP (Part 141) | 150 |
| Chief instructor, ground school course | — | — | 141.35(e) | *Jefe de instrucción teórica*, RAB 141.225 | NP? | 135 |
| Assistant chief instructor | ACI | — | 141.33(c), 141.36 | RAB 141.210(e)(2), 141.220 | NP? ("when necessary") | 150 |
| Check instructor | — | — | 141.33(d), 141.37 (10 or more students) | — | NP? | 170 |
| Instructional services manager | ISM | — | — | Doc 9841 §1.3.2(c) | AMC | 135 |
| Maintenance manager | — | — | — | Doc 9841 §1.3.2(e), if applicable | AMC | 300 / 105 |
| Training manager, ground school manager, school manager | — | — | — | — | IND | — |

### Instructors, examiners and students (Q: many holders)

| Position | EASA / UK | FAA | ICAO |
|---|---|---|---|
| Flight instructor FI(A/H/As/S/B) | FCL.900, Subpart J | CFI, 61.183 | Annex 1 |
| Class rating instructor CRI | FCL.900 | — | — |
| Instrument rating instructor IRI | FCL.900 | CFII, 61.5(c)(4) | — |
| Type rating instructor TRI | FCL.900 | — | — |
| Multi-engine instructor | (CRI ME) | MEI, 61.5(c)(2)(ii) | — |
| Synthetic flight instructor SFI | FCL.900 | — | — |
| MCC instructor MCCI | FCL.900 | — | — |
| Synthetic training instructor STI | FCL.900 | — | — |
| Mountain rating instructor MI | FCL.900 | — | — |
| Flight test instructor FTI | FCL.900 | — | — |
| Sport pilot instructor | — | CFI-S, 61.5(c)(5) | — |
| Theoretical knowledge instructor TKI | ORA.ATO.210(c); DTO.GEN.210(d) | Ground instructor BGI / AGI / IGI, 61.213 | Doc 9841 |
| Examiner: FE, TRE, CRE, IRE, SFE, FIE | FCL.1000 ff. | DPE, 183.23 | Annex 1 |
| Senior examiner SE | UK CAA only | — | — |
| Training centre instructor / evaluator / TCE | — | 142.47, 142.53; TCE per Order 8900.1 (UNVERIFIED) | — |
| Student pilot | — | — | — |
| Dispatcher / line / ramp personnel | — | 141.33(a)(2) | — |

Sailplane and balloon instructors and examiners (FI(S), FI(B), FE(S/B)) fall under Part-SFCL and Part-BFCL. Their section numbers are UNVERIFIED.

**Alleviation for small ATOs.** An ATO that trains only for the LAPL, PPL, SPL or BPL may replace the management system with an annual organisational review (ORA.GEN.200(c)). This is why small schools often have no CMM or SM.

## 2. Aeroclubs: `club` (new type; behaves like a school)

A club can also be a DTO or an ATO. If it is, it uses the §1 posts too. If not, no regulation names its posts, and every title below is **IND**.

| Position | Notes | Suggested account type |
|---|---|---|
| President / chairperson | Usually signs as the club's accountable person. | 100 |
| Secretary | | 120 |
| Treasurer | | 130 |
| Chief flying instructor | The UK club term for CFI. In a DTO club it is the HT. | 150 / 135 |
| Safety officer | | 110 |
| Technical / aircraft officer | Coordinates maintenance with the CAMO or CAO. | 105 / 300 |
| Membership secretary | | 120 |
| Duty instructor | | 170 |
| Tug master / launch point controller | Gliding clubs. | 180 |
| Member pilot / student member | | 190 / 200 |

## 3. General operators: `aoc` (CAT) and `gen` (NCC / NCO)

### Management / post-holders

| Position | Abbr | EASA / UK | FAA | ICAO / LAR | Status | Suggested account type |
|---|---|---|---|---|---|---|
| Accountable manager / accountable executive | AM / AE | ORO.GEN.210(a); also NCC via ORO.DEC.100 | Accountable executive, 5.25(a) (121, 135) | Annex 19 App 2 el. 1.2; *directivo responsable* RAB 119.330(b) | NP | 100 |
| Compliance monitoring manager (quality manager) | CMM | ORO.GEN.200(a)(6); ORO.GEN.210(b) | — | — | NP (function) | 110 |
| Safety manager | SM | AMC1 ORO.GEN.200(a)(1) | SMS personnel, 5.25(c) | Annex 19 App 2 el. 1.3; *gerente SMS* RAB 119.330(d)(3) | AMC / NP | 110 |
| Director of Safety | DOS | — | 119.65(a)(1) (Part 121) | — | NP | 110 |
| Nominated person, flight operations | NPFO | ORO.AOC.135(a)(1) | Director of Operations, 119.65(a)(2), 119.69(a)(1) | *Director de operaciones*, RAB 119.330(d)(1) | NP | 105 Operations Manager |
| Nominated person, crew training | NPCT | ORO.AOC.135(a)(2) | — | *Jefe de instrucción*, RAB 119.330(d)(5) (121-type) | NP | 135 |
| Nominated person, ground operations | NPGO | ORO.AOC.135(a)(3) | — | — | NP | 105 / 145 |
| Nominated person, continuing airworthiness | NPCA | ORO.AOC.135(a)(4); CAMO.A.305(b)(2) | Director of Maintenance, 119.65(a)(4), 119.69(a)(3) | *Director de mantenimiento*, RAB 119.330(d)(2); Annex 6 Pt I 8.1.3 | NP | 105 / 300 |
| Chief pilot | CP | IND (not in Part-ORO) | 119.65(a)(3) (per aircraft category), 119.69(a)(2) | *Jefe de pilotos*, RAB 119.330(d)(4) | NP (FAA, LAR) / IND (EASA) | 150 |
| Chief inspector | — | — | 119.65(a)(5); 91.1413(b)(2) | — | NP (121; 91K with CAMP) | 300 |
| Program manager (fractional) | — | — | 91.1001(b)(9) | — | NP (91K) | 100 |
| Security manager | — | IND; national security programme (UNVERIFIED) | — | — | IND | 110 |
| Information security manager | — | Part-IS IS.I.OR.240 (EU only; UK adoption UNVERIFIED) | — | — | NP (EU) | 110 |
| FDM manager | — | ORO.AOC.130 requires the programme, not a post | — | — | IND | 110 |
| Fleet manager / fleet captain, base captain, chief of cabin crew, OCC duty manager | — | — | — | — | IND | 150 / 105 / 140 |
| Aviation department manager (corporate, Part 91) | — | — | — | — | IND | 100 |

### Crew and operational roles (Q: many holders)

| Position | EASA / UK | FAA | ICAO |
|---|---|---|---|
| Commander / pilot-in-command | ORO.FC.105(a) | PIC | Annex 6 Pt I |
| Co-pilot / second in command | Annex I def. | SIC | Annex 6 Pt I |
| Cruise relief pilot | — | — | Annex 6 Pt I |
| Flight engineer / flight navigator | — | Part 63; 121.389 | Annex 6 Pt I 9.1.3–9.1.4 |
| Senior cabin crew member | ORO.CC.200(a) (NP when more than one cabin crew member) | — | — |
| Cabin crew member / flight attendant | Annex I def. | 121.391; 135.107 | Annex 6 Pt I Ch 12 |
| HEMS / HHO / NVIS technical crew member | SPA.HEMS.130; SPA.HHO.130(d); SPA.NVIS.130(d) | — | — |
| CRM trainer | ORO.FC.215(b) | — | — |
| Training and checking personnel (TRI/TRE on the line) | ORO.FC.146(a)–(b) | Check pilot: 121.411, 135.337, 91.1089; flight instructor: 121.412, 135.338 | — |
| EBT line evaluator; nominated commander for line training / line checks | ORO.FC.146(d)–(h) (UK lettering, SI 2024/1290; EU lettering UNVERIFIED) | — | — |
| Training captain / line check captain | IND | — | — |
| Flight operations officer / dispatcher | IND in EASA (operational control) | Aircraft dispatcher: 65.51, 121.395 | FOO: Annex 6 Pt I 4.6, Ch 10 |
| Required inspection personnel | — | RII: 121.371, 135.429 | — |
| Crew scheduler | IND | 91.1049(e) (91K) | — |

NCO has no organisation posts, only the PIC. Under EASA, NCC needs the AM, the compliance person(s) and the management system, but no ORO.AOC.135 posts.

## 4. Specialised operations: `spo`

| Position | Abbr | EASA / UK | FAA | ICAO | Status | Suggested account type |
|---|---|---|---|---|---|---|
| Accountable manager | AM | ORO.DEC.100 / ORO.SPO.100 → ORO.GEN.210 | — | — | NP | 100 |
| Compliance monitoring manager | CMM | ORO.GEN.200(a)(6) | — | — | NP (function) | 110 |
| Safety manager | SM | AMC ORO.GEN.200 | — | — | AMC | 110 |
| NP flight operations / crew training / ground operations / continuing airworthiness | — | ORO.SPO.100(a) → ORO.AOC.135 (commercial SPO) | — | — | NP | 105 / 135 / 300 |
| Persons nominated to train crew and task specialists | — | SPO.SPEC.HESLO.100(c), HEC.100(c), PAR.100(c) | — | — | NP | 135 |
| Chief pilot, rotorcraft external load (and assistant) | — | — | 133.21(b), 133.23 | — | NP | 150 |
| Chief supervisor, agricultural operations | — | — | 137.19(e) | — | NP? | 105 |
| Supervisor, agricultural operation | — | — | 137.41(b) | — | Q | 150 |
| Pilot-in-command | PIC | SPO.GEN.107 | 137.41(c) (agricultural) | — | Q | 180 / 190 |
| Crew member | — | SPO.GEN.105 | — | — | Q | 190 |
| Task specialist | — | Annex I def.; SPO.GEN.106 | — | — | Q | 245 Specialist |
| HESLO ground crew / load master | — | SPO.SPEC.HESLO.100 (the titles are IND) | — | — | Q | 245 |
| HEC hoist / hook operator | — | SPO.SPEC.HEC.100 (the title is IND) | — | — | Q | 245 |
| Parachutist / parachutist in command (tandem) | — | SPO.SPEC.PAR.105 | 105.3, 105.45 | — | Q | 245 |
| Jump master; drop zone operator | — | IND | Named in the 105.3 definitions only | — | IND | 245 / 105 |
| Parachute rigger (senior / master) | — | — | 65.111, 65.113 | — | Q | 245 |
| Tow pilot (banner / sailplane) | — | FCL.805 (UNVERIFIED) | — | — | Q | 190 |
| Remote pilot in command; visual observer | RPIC / VO | — | 107.12(b); 107.3 | — | Q | 190 / 245 |
| Aerial work manager, firefighting coordinator | — | — | — | — | IND | 105 |

ICAO defines aerial work but names no posts for it. Annex 6 Pt III Ch 2 excludes aerial work, and states regulate it nationally.

## 5. Maintenance organisations (not implemented now; listed for awareness)

| Org | Posts |
|---|---|
| CAMO (CAMO.A.305/310) | AM; continuing airworthiness NP; compliance monitoring NP; safety management NP; airworthiness review staff (ARS); ARC extension authorised person |
| CAO (CAO.A.035–045) | AM; compliance person(s); certifying staff; airworthiness review staff |
| Part-145 (145.A.30/35) | AM; maintenance management NP(s) (base / line / workshop manager titles in AMC, UNVERIFIED); compliance monitoring NP; safety management NP; certifying staff B1, B2, B2L, B3, L, C; B1/B2 support staff; NDT / specialised staff |
| Part-ML | Independent certifying staff; pilot-owner |
| FAA 145 / Part 65 | Accountable manager (145.151(a)); supervisors (145.153); inspection personnel (145.155); return-to-service personnel (145.157); A&P; IA (65.91); repairman (65.101, 65.107); DAR (183.33) |

---

## Plan A: Positions (post-holders), about 2 weeks

The account type (user group) stays the permission base and is untouched. A **position** is what a person *is* towards the authority.

1. **Catalogue**: a system table `positions`, seeded from §1–§4 (about 110 rows). Each row holds:
   - code, i18n name key, abbreviation;
   - family (management, training, crew, operations, safety and compliance);
   - regulators (`easa`, `caa`, `faa`, `oaci`) and company types it is suggested for;
   - rule reference, status (NP / NP? / Q / AMC / IND) and suggested account type.
   §5 is seeded but hidden until maintenance companies exist.
2. **Company positions**: `company_positions`. A company switches on catalogue entries, filtered by its type and regulator, or adds its own name and abbreviation. This covers "a name we write".
3. **Holders**: `company_position_users`, holding position, user, `valid_from`, `valid_to` and a deputy flag. History is kept and never overwritten.
4. **UI**:
   - Company > Settings > Positions.
   - A Positions block on the user profile.
   - A position column and filter on the staff and crew lists.
   - "Post-holders" panel: who holds every NP post, with an alert for vacant ones.
5. **Use positions where we name people today**:
   - Custom forms: "Signed by: position X", next to "Specific people".
   - Audits: the accountable manager becomes the holder of the "Accountable manager" position.
   - Training certificates: the signer's title (`training_signer_position`, unused today) comes from the position.
6. **Role at signing**: store the signer's position names on every signed record:
   - attendance;
   - training approvals;
   - stage checks;
   - training flights;
   - course revision approvals;
   - audit approvals;
   - loadsheets;
   - safety-action verification;
   - custom-form and mission signatures.
   PDFs print the stored value. This meets #1428's audit-trail requirement.

## Plan B: Permissions and scope, about 3–5 weeks

1. **Permission matrix**: extend `company_permissions` (today Flight.create / confirm / edit) with 10–15 more actions, per account type, in the Settings > Flights pattern. Candidates:
   - see all students;
   - edit student records;
   - sign attendance;
   - approve course revisions;
   - manage schedule;
   - read all safety reports;
   - manage documents;
   - edit aircraft;
   - manage maintenance;
   - create users.
   Each one is enforced on the server, with a guard test. NEO hides what is denied.
2. **Scope fixes**:
   - The FI Trainings > Students overview should list only supervised students, with a company toggle.
   - A pilot-group scope for TKI and ground instructors (pilot groups already exist).
3. **Position-based overrides** (bridge to custom roles): a position may carry permission overrides on top of the account type. Built only if B1 proves insufficient.
4. **Compliance & Safety split**: with Plan A, CMM and SM become separate positions, so a new account type may not be needed. Decide after A.
