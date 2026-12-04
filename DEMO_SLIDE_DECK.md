# ARXML SecDiff — Step-by-Step Demo & Slide Material (`00_demo_showcase`)

> **Purpose**: This slide deck uses a single minimal, self-contained scenario ([`scenario_runs/00_demo_showcase`](file:///D:/arxml-secdiff-main/graph_based_security_validation-main/scenario_runs/00_demo_showcase)) to teach **every core concept** of the ARXML SecDiff pipeline from start to finish.

---

## Slide 1: Title & Core Problem
**Title**: ARXML SecDiff: Automated Security Regression Gate for Automotive OTA Updates

### Slide Content
* **The Challenge**: Modern Software-Defined Vehicles (SDVs) update architecture via Over-the-Air (OTA) releases described in **AUTOSAR XML (ARXML)**.
* **Why `git diff` Fails**:
  * Reordering XML tags creates **thousands of diff lines** with **zero security impact** (false alarms).
  * Adding **one 6-line connector** or moving one component across ECUs can silently bridge Bluetooth/OBD to **ASIL-D Brakes or Airbags**.
* **Our Solution**: Convert `before.arxml` and `after.arxml` into **3-valued SecOC influence graphs**, compute **newly opened attack paths**, score them via **ISO/SAE 21434**, and emit a CI/CD release verdict (`PASS`, `FLAG`, `BLOCK`, `INCONCLUSIVE`).

### Speaker Notes
> *"Today we will walk through our entire 5-stage pipeline using one minimal, 10-component vehicle scenario (`00_demo_showcase`). By the end of this walkthrough, you will see every single feature our system solves in action—from raw XML parsing to the final CI/CD `BLOCK` decision."*

---

## Slide 2: Why Do We Need a Graph? (Can't We Just Parse ARXML?)
**Title**: Why Raw ARXML Parsing Is Not Enough

### Slide Content
An ARXML file **does not contain paths**. Information for a single wire is split across **4 disconnected XML silos**:
1. `<COMPONENTS>` — What software components exist (`ble`, `diag`, `brake`)
2. `<CONNECTORS>` — Static port links (`PROVIDER-IREF`, `REQUESTER-IREF`)
3. `<SWC-TO-ECU-MAPPING>` — Which physical ECU hosts each component
4. `<Comm>` / `<DATA-MAPPINGS>` — 4-tier chain (`SystemSignal` $\to$ `ISignal` $\to$ `ISignalIPdu` $\to$ `SECURED-I-PDU`)

* **Tree vs. Network**: XML parsing gives a *syntax tree*; attack reachability requires a *directed multigraph* (`nx.MultiDiGraph`) that joins all 4 silos once and runs DFS in **milliseconds** without infinite loops on feedback cycles.

### Speaker Notes
> *"A common question is: why build a graph if we already parsed the XML? Because parsed XML is just a nested phonebook of disconnected tags. Tracing a multi-hop attack requires joining 4 separate XML sections into edges and running cycle-safe DFS. Even if you avoided a graph library, those lookups form an implicit graph anyway—building `nx.MultiDiGraph` explicitly makes it clean, fast, and auditable."*

---

## Slide 3: The Minimal Demo Architecture (`00_demo_showcase`)
**Title**: One Minimal Scenario Covering Every Core Feature

### Slide Visual (Before vs. After)
```text
BEFORE (10 Prototypes, 4 ECUs, 7 Connectors, 2 SecOC PDUs):
┌──────────────────────────────┐     ┌──────────────┐     ┌──────────────────┐
│       InfotainmentEcu        │     │  GatewayEcu  │     │    ChassisEcu    │
│ [ble] ──(RTE)──► [ivi]       │────▶│  (SECURED)   │────▶│ [engine] ASIL-D  │ (PowertrainEcu)
│   │                └─────────┼────▶│  (SECURED)   │────▶│ [steer]  ASIL-D  │
│   ├──(RTE)──► [diag] ────────┼────▶│ [gw] ────────┼────▶│ [brake]  ASIL-D  │
│ [obd] ─(RTE)──┘              │     └──────────────┘     │ [airbag] ASIL-D  │ (Unconnected)
│ [legacyMod]                  │                          └──────────────────┘
└──────────────────────────────┘

AFTER (Changes in the OTA Update):
 1. REHOST: diag moves InfotainmentEcu ──► GatewayEcu  (exposes bleToDiag & obdToDiag onto bus!)
 2. CLIENT-SERVER ADDED: diag ◄──(diagToBrake)──► brake  (shorter 2-hop bypass, no SecOC!)
 3. NEW HOP ADDED: gw ──(gwToAirbag)──► airbag           (airbag becomes newly-reachable!)
 4. SECOC REMOVED: ivi ──(iviToSteer)──► steer           (loses SECURED-I-PDU!)
 5. BENIGN EDITS: legacyMod removed, monitor added on GatewayEcu
 6. SECOC KEPT: ivi ──(iviToEngine)──► engine            (stays SECURED-I-PDU!)
```

### Speaker Notes
> *"This 4-ECU demo packs every single scenario our tool handles into one run: intra-ECU memory, secured buses, stripped SecOC, component rehosting, Client-Server calls, shorter bypasses, newly reachable targets, and harmless component edits."*

---

## Slide 4A: Stage 1 — Step-by-Step XML Parsing (`xmlutil.py` & `parser.py`)
**Title**: Stage 1 (Part 1): How `after.arxml` Is Parsed Step-by-Step

### Slide Content
`parser.parse(["after.arxml"])` turns raw XML text into a structured Python `Model` in **3 steps**:

1. **Step 1.1 — Namespace Stripping (`xmlutil.py`)**:
   * Raw XML starts with `<AUTOSAR xmlns="http://autosar.org/schema/r4.0">`.
   * `xmlutil.py` strips the `{http://autosar.org/schema/r4.0}` prefix from every tag so AUTOSAR R3.x and R4.x files parse identically.
2. **Step 1.2 — Recursive DOM Walk $\to$ $\mathcal{O}(1)$ `model.index`**:
   * Every XML tag with a `<SHORT-NAME>` is registered by its full slash-separated path (**103 indexed elements** in `after.arxml`):
     ```text
     <AR-PACKAGE><SHORT-NAME>Demo</SHORT-NAME>
       <AR-PACKAGE><SHORT-NAME>Swc</SHORT-NAME>
         <COMPOSITION-SW-COMPONENT-TYPE><SHORT-NAME>Root</SHORT-NAME>
           <SW-COMPONENT-PROTOTYPE><SHORT-NAME>diag</SHORT-NAME>
             ==> model.index["/Demo/Swc/Root/diag"] = <SW-COMPONENT-PROTOTYPE>
     ```
3. **Step 1.3 — Typed Extraction Into `Model` Dataclasses**:
   * Walks `model.index` to populate `interfaces`, `component_types`, `prototypes`, `assembly_connectors`, `ecus`, `swc_to_ecu`, `system_signals`, `isignals`, and `pdus`.

### Speaker Notes
> *"Let's trace Stage 1 on `00_demo_showcase/after.arxml`. First, `xmlutil.py` strips the AUTOSAR XML namespace. Second, `parser.py` walks the tree and builds an O(1) dictionary `model.index` with 103 entries—so looking up `/Demo/Swc/Root/diag` is instant. Third, it extracts typed dataclasses for every software, hardware, and network entity."*

---

## Slide 4B: Stage 1 — Extracted `00_demo_showcase` Entities
**Title**: Stage 1 (Part 2): What `parser.parse()` Extracts from `00_demo_showcase`

### Slide Content (Exact Parsed Values from `after.arxml`)
| Extracted `Model` Table | Count (Before $\to$ After) | Exact Examples from `00_demo_showcase` |
| :--- | :---: | :--- |
| **`model.interfaces`** | 4 $\to$ 5 | `/Demo/If/MsgLink` (`SENDER-RECEIVER`), `/Demo/If/BrakeService` (`CLIENT-SERVER`) |
| **`model.prototypes`** | 10 $\to$ 10 | `/Demo/Swc/Root/ble`, `diag`, `brake`, `steer`, `airbag`, `+monitor`, `-legacyMod` |
| **`model.assembly_connectors`** | 7 $\to$ 9 | `/Demo/Swc/Root/diagToBrake`: `brake/diagToBrakeIn` $\leftrightarrow$ `diag/diagToBrakeOut`<br>`/Demo/Swc/Root/gwToAirbag`: `gw/gwToAirbagOut` $\to$ `airbag/gwToAirbagIn` |
| **`model.ecus` & `swc_to_ecu`** | 4 ECUs | `InfotainmentEcu`, `GatewayEcu`, `PowertrainEcu`, `ChassisEcu`<br>`diag` host changes: `InfotainmentEcu` (Before) $\to$ **`GatewayEcu`** (After) |
| **`model.system_signals` / `isignals`** | 4 $\to$ 7 | `bleToDiagSSig` $\to$ `bleToDiagISig`, `diagToBrakeCallSSig` $\to$ `diagToBrakeCallISig` |
| **`model.pdus` (`I-SIGNAL-I-PDU`)** | 4 $\to$ 6 | `bleToDiagIPdu`, `diagToBrakeIPdu`, `gwToAirbagIPdu`, `iviToEngineIPdu`, `iviToSteerIPdu` |
| **`model.pdus` (`SECURED-I-PDU`)** | **2 $\to$ 1** | **Before**: `iviToEngineSecPdu`, `iviToSteerSecPdu`<br>**After**: `iviToEngineSecPdu` only (`iviToSteerSecPdu` removed!) |

### Speaker Notes
> *"This table shows the exact output of Stage 1 on our demo. Notice that Stage 1 already surfaces the raw facts: `diag` moved to `GatewayEcu`, `BrakeService` is a Client-Server interface, two new connectors appeared (`diagToBrake` and `gwToAirbag`), and `SECURED-I-PDU` count dropped from 2 to 1. Stage 2 now turns these disconnected tables into an influence graph."*

---

## Slide 5: Stage 2 — Topological Multigraph Construction
**Title**: Stage 2: Influence Graph (`graph.py` & `ecu.py`)

### Slide Content
* **Node ID = Prototype Path** (`/Demo/Swc/Root/diag`), never Component Type (prevents collapsing multiple instances).
* **Edge Direction = Causal Influence**:
  * **Sender-Receiver** (`gwToAirbag`): **1 edge** (`gw -> airbag`, `influence="data"`).
  * **Client-Server** (`diagToBrake`): **2 edges**!
    1. `diag -> brake` (`key="...#request"`, `influence="request"`) — Client invokes Brake!
    2. `brake -> diag` (`key="...#response"`, `influence="response"`) — Brake returns status.
* **Physical Boundary (`cross_ecu`)**:
  * `ble -> ivi`: Both on `InfotainmentEcu` $\implies$ `cross_ecu = False`.
  * `ble -> diag` (After): `InfotainmentEcu -> GatewayEcu` $\implies$ `cross_ecu = True`.

### Speaker Notes
> *"Stage 2 builds a `networkx.MultiDiGraph`. Notice `diagToBrake` uses a `CLIENT-SERVER-INTERFACE`: if we modeled it as one edge from provider to requester, we would miss that the compromised `diag` client can invoke `ApplyEmergencyBrake` on `brake`. Splitting it into `#request` and `#response` captures that attack vector."*

---

## Slide 6: Stage 3 — 3-Valued SecOC Wire Annotation
**Title**: Stage 3: 3-Valued SecOC Logic (`secoc.py` & `signals.py`)

### Slide Content
Every edge receives `authenticated ∈ {None, False, True}` by tracing `Port -> SystemSignal -> ISignal -> ISignalIPdu -> SECURED-I-PDU`:

| Edge | `cross_ecu` | PDU / SecOC Wrapper | `authenticated` | Meaning |
| :--- | :---: | :--- | :---: | :--- |
| `ble -> ivi` | `False` | None (same ECU) | **`None`** | **`RTE_LOCAL`** (Shared RAM; SecOC N/A) |
| `ivi -> engine` | `True` | `iviToEngineSecPdu` | **`True`** | **`AUTHENTICATED`** (MAC + Freshness) |
| `ivi -> steer` (After) | `True` | `iviToSteerIPdu` (no SecOC) | **`False`** | **`UNPROTECTED`** (`secoc-removed`!) |
| `ble -> diag` (After) | `True` | `bleToDiagIPdu` (no SecOC) | **`False`** | **`UNPROTECTED`** (`newly-bus-visible`!) |

* **Why 3-Valued Beats Boolean**: Collapsing `None` into `False` hides `newly-bus-visible` regressions when an intra-ECU component is moved across a physical bus!

### Speaker Notes
> *"Stage 3 solves a classic pitfall. An intra-ECU edge like `ble -> ivi` has no PDU and no SecOC—not because someone forgot security, but because it never touches a wire. Labeling it `None` (`RTE_LOCAL`) separates 'not applicable' from 'missing SecOC' (`False`). When `diag` moves to `GatewayEcu`, `bleToDiag` flips from `None` to `False`, immediately flagging `newly-bus-visible`."*

---

## Slide 7: Stage 4 — Dual-Graph Diff & Reachability
**Title**: Stage 4: Structural Diff ($\Delta G$) & Attack Paths ($\Delta R$)

### Slide Content
* **Structural Diff (`diff.between`)**:
  * **Added Edges**: `diagToBrake` (`#request`, `#response`), `gwToAirbag#data`
  * **Rehosted**: `diag` (`InfotainmentEcu` $\to$ `GatewayEcu`)
  * **Newly Bus-Visible**: `bleToDiag`, `obdToDiag`
  * **SecOC Removed**: `iviToSteer`
  * **Added / Removed Nodes**: `+monitor`, `-legacyMod`
* **Reachability Diff (`reach.diff`)**:
  * **`newly-reachable`**: `ble -> airbag` and `obd -> airbag` (0 paths in Before $\to$ reachable in After).
  * **`new-attack-path` (Shorter Route)**: `obd -> brake` was **3 hops** (`obd -> diag -> gw -> brake`), now **2 hops** (`obd -> diag -> brake` via Client-Server `#request`).
  * **Protected Path**: `ble -> ivi -> engine` stays `fully_protected = True` (SecOC stops off-bus spoofing).

### Speaker Notes
> *"In Stage 4, we compare the Before and After graphs. We catch both brand-new reachability (`airbag` was unreachable, now both `ble` and `obd` reach it) and shorter bypasses (`obd -> brake` dropped from 3 hops to 2 hops via the new Client-Server call). Meanwhile, `engine` stays protected by its `SECURED-I-PDU`."*

---

## Slide 8: Stage 5 — ISO/SAE 21434 Risk Matrix & Release Gate
**Title**: Stage 5: Risk Scoring & 4-Verdict Gate (`severity.py` & `gate.py`)

### Slide Content
* **2D Risk Matrix**: `Risk = Matrix(Safety Impact from ASIL, Attack Feasibility)`
  * ASIL-D Target (`brake`, `steer`, `airbag`) $\implies$ **Severe Impact**
  * Unauthenticated Bus Hop $\implies$ **High Feasibility** $\implies$ **Risk 5 (Critical)**
* **Downstream Impact Inheritance**: `bleToDiag` and `diagToBrake#request` inherit **Severe** impact because they sit on a route to ASIL-D `brake`.
* **4-Verdict Gate Precedence**:
  1. **`BLOCK` (exit 3)**: Any non-assumed finding with `risk >= 5`
  2. **`INCONCLUSIVE` (exit 2)**: Analysis could not run (`not-analysed`, unwaivable!)
  3. **`FLAG` (exit 1)**: Any finding with `risk >= 3` (or assumed Risk 5)
  4. **`PASS` (exit 0)**: Clean or informational-only (`risk = 1`)

### Speaker Notes
> *"Stage 5 translates technical findings into an automated CI/CD decision using ISO/SAE 21434. Every unauthenticated hop leading to an ASIL-D actuator inherits Severe impact and scores Risk 5, triggering a hard `BLOCK` (exit code 3)."*

---

## Slide 9: Complete Live Output of `00_demo_showcase`
**Title**: All 8 Active Finding Categories Verified in One Run

### Slide Content (Exact `cli_output.json` Results)
* **Gate Verdict**: **`BLOCK`** (`exit_code = 3`) — **9 Blocking (Risk 5)**, **3 Flagged (Risk 3)**, **3 Informational (Risk 1)**

| Risk | Category | Count | Example from `00_demo_showcase` |
| :---: | :--- | :---: | :--- |
| **5** | `newly-reachable` | 2 | `ble can now reach airbag`, `obd can now reach airbag` |
| **5** | `new-attack-path` | 2 | `Shorter route from ble/obd to brake` (3 hops $\to$ 2 hops) |
| **5** | `secoc-removed` | 1 | `SecOC removed from ivi -> steer` |
| **5** | `unprotected-new-hop` | 4 | `bleToDiag`, `obdToDiag`, `gwToAirbag`, `diagToBrake#request` |
| **3** | `newly-bus-visible` | 2 | `bleToDiag` & `obdToDiag` moved from RTE-local to bus |
| **3** | `unprotected-new-hop` | 1 | `diagToBrake#response` (return signal to non-critical `diag`) |
| **1** | `rehosted-component` | 1 | `diag moved from InfotainmentEcu to GatewayEcu` |
| **1** | `component-added` | 1 | `New component monitor` |
| **1** | `component-removed` | 1 | `Component legacyMod removed` |

* **9th Category (`not-analysed` $\to$ `INCONCLUSIVE`, exit 2)**: Verified by running without `roles.yaml` (`--no-heuristics`):
  ```bash
  python -m arxml_secdiff --before before.arxml --updated after.arxml --no-heuristics
  ```

### Speaker Notes
> *"Here is the exact output from running our tool on `00_demo_showcase`. All 8 active finding categories fire cleanly with zero unresolved references: 9 Risk-5 blocking findings, 3 Risk-3 flagged findings, and 3 Risk-1 informational findings. And if we omit `roles.yaml` with `--no-heuristics`, the gate safely returns `INCONCLUSIVE` (exit 2) instead of a false `PASS`."*

---

## Slide 10: Live Demo Commands & Key Takeaways
**Title**: Reproducing the Demo & Takeaways

### Slide Content
* **Run CLI Gate (`BLOCK`, exit 3)**:
  ```bash
  python -m arxml_secdiff \
    --before scenario_runs/00_demo_showcase/before.arxml \
    --updated scenario_runs/00_demo_showcase/after.arxml \
    --roles scenario_runs/00_demo_showcase/roles.yaml
  ```
* **Launch Interactive Light-Theme GUI**:
  * Run `run_gui.bat` (Windows) or `./run_gui.sh` (Linux/Mac), select `scenario_runs` $\to$ `00_demo_showcase`, and step through Stages 1–5.
* **Key Takeaways**:
  1. **Prototype-keyed MultiDiGraph** with 2-edge Client-Server semantics.
  2. **3-valued SecOC** (`None` / `False` / `True`) prevents local-to-bus blind spots.
  3. **Explainable ISO/SAE 21434 Release Gate** catches regressions in milliseconds before C code is compiled.


---

## Reference Appendix: Complete Stage-by-Stage Technical Parse (`00_demo_showcase`)

Use the exact tables below to extract raw paths, counts, edge states, and finding details directly into your presentation slides.

### Input Files
* **Baseline**: `scenario_runs/00_demo_showcase/before.arxml`
* **Proposed Update**: `scenario_runs/00_demo_showcase/after.arxml`
* **Threat Roles**: `scenario_runs/00_demo_showcase/roles.yaml`
  * **Entry Points ($S$)**: `/Demo/Swc/Root/ble`, `/Demo/Swc/Root/obd`
  * **Critical Targets ($T$, all ASIL-D)**: `/Demo/Swc/Root/brake`, `/Demo/Swc/Root/steer`, `/Demo/Swc/Root/engine`, `/Demo/Swc/Root/airbag`

### Stage 1: AST Parsing & Canonical Path Indexing (`xmlutil.py`, `parser.py`)
1. **Namespace Stripping**: Strips `xmlns="http://autosar.org/schema/r4.0"` from every XML tag.
2. **Recursive DOM Walk $\to$ `model.index`**:
   * `before.arxml`: **85** indexed XML elements
   * `after.arxml`: **103** indexed XML elements
3. **Extracted Entities**:
   * **Interfaces (`model.interfaces`)**: 4 in Before (`MsgLink`, `SteerCmd`, `EngineCmd`, `BrakeCmd`) $\to$ 5 in After (+ `/Demo/If/BrakeService` `CLIENT-SERVER`, operation `ApplyEmergencyBrake`)
   * **Component Prototypes (`model.prototypes`)**: 10 in Before, 10 in After (`-legacyMod`, `+monitor`)
   * **Physical ECUs (`model.ecus`) & `swc_to_ecu`**: 4 ECUs (`InfotainmentEcu`, `GatewayEcu`, `PowertrainEcu`, `ChassisEcu`); `diag` moves `InfotainmentEcu` $\to$ `GatewayEcu`
   * **Assembly Connectors (`model.assembly_connectors`)**: 7 in Before $\to$ 9 in After (`+diagToBrake`, `+gwToAirbag`)
   * **PDUs (`model.pdus`)**:
     * **Before (6)**: 4 `I-SIGNAL-I-PDU` + **2 `SECURED-I-PDU`** (`iviToEngineSecPdu`, `iviToSteerSecPdu`)
     * **After (8)**: 7 `I-SIGNAL-I-PDU` + **1 `SECURED-I-PDU`** (`iviToEngineSecPdu` only; `iviToSteerSecPdu` removed)

### Stage 2 & Stage 3: Multigraph & 3-Valued SecOC Edge Tables (`graph.py`, `secoc.py`)

#### Before Graph ($G_{\text{before}}$: 10 nodes, 7 edges)
| Edge (`source` $\to$ `target`) | Connector Key | `influence` | `cross_ecu` | `authenticated` | Carrying PDUs |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `ble` $\to$ `diag` | `bleToDiag#data` | `data` | `False` | `None` (`RTE_LOCAL`) | `[]` |
| `ble` $\to$ `ivi` | `bleToIvi#data` | `data` | `False` | `None` (`RTE_LOCAL`) | `[]` |
| `obd` $\to$ `diag` | `obdToDiag#data` | `data` | `False` | `None` (`RTE_LOCAL`) | `[]` |
| `diag` $\to$ `gw` | `diagToGw#data` | `data` | `True` | `False` (`UNPROTECTED`) | `diagToGwIPdu` |
| `gw` $\to$ `brake` | `gwToBrake#data` | `data` | `True` | `False` (`UNPROTECTED`) | `gwToBrakeIPdu` |
| `ivi` $\to$ `engine` | `iviToEngine#data` | `data` | `True` | **`True` (`SECURED`)** | `iviToEngineIPdu` |
| `ivi` $\to$ `steer` | `iviToSteer#data` | `data` | `True` | **`True` (`SECURED`)** | `iviToSteerIPdu` |

#### After Graph ($G_{\text{after}}$: 10 nodes, 10 edges)
| Edge (`source` $\to$ `target`) | Connector Key | `influence` | `cross_ecu` | `authenticated` | Carrying PDUs | Change vs. Before |
| :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| `ble` $\to$ `ivi` | `bleToIvi#data` | `data` | `False` | `None` (`RTE_LOCAL`) | `[]` | Unchanged |
| `ble` $\to$ `diag` | `bleToDiag#data` | `data` | **`True`** | **`False` (`UNPROTECTED`)** | `bleToDiagIPdu` | **`newly-bus-visible`** |
| `obd` $\to$ `diag` | `obdToDiag#data` | `data` | **`True`** | **`False` (`UNPROTECTED`)** | `obdToDiagIPdu` | **`newly-bus-visible`** |
| `diag` $\to$ `gw` | `diagToGw#data` | `data` | **`False`** | **`None` (`RTE_LOCAL`)** | `[]` | Moved onto `GatewayEcu` |
| `gw` $\to$ `brake` | `gwToBrake#data` | `data` | `True` | `False` (`UNPROTECTED`) | `gwToBrakeIPdu` | Unchanged |
| `gw` $\to$ `airbag` | `gwToAirbag#data` | `data` | `True` | **`False` (`UNPROTECTED`)** | `gwToAirbagIPdu` | **New edge** |
| `diag` $\to$ `brake` | `diagToBrake#request` | **`request`** | `True` | **`False` (`UNPROTECTED`)** | `diagToBrakeIPdu` | **New Client-Server request** |
| `brake` $\to$ `diag` | `diagToBrake#response` | **`response`** | `True` | **`False` (`UNPROTECTED`)** | `diagToBrakeIPdu` | **New Client-Server response** |
| `ivi` $\to$ `engine` | `iviToEngine#data` | `data` | `True` | **`True` (`SECURED`)** | `iviToEngineIPdu` | Stays protected |
| `ivi` $\to$ `steer` | `iviToSteer#data` | `data` | `True` | **`False` (`UNPROTECTED`)** | `iviToSteerIPdu` | **`secoc-removed`** |

### Stage 4 & Stage 5: Diff, Reachability & Gate (`diff.py`, `reach.py`, `severity.py`, `gate.py`)
* **Structural Diff**: `+1` node (`monitor`), `-1` node (`legacyMod`), `1` rehosted (`diag`), `+3` edges (`gwToAirbag#data`, `diagToBrake#request`, `diagToBrake#response`), `2` newly bus-visible (`bleToDiag`, `obdToDiag`), `1` SecOC removed (`iviToSteer`).
* **Reachability**:
  * `newly-reachable` (2): `ble -> diag -> gw -> airbag` (3 hops), `obd -> diag -> gw -> airbag` (3 hops)
  * `new-attack-path` (2): `ble -> diag -> brake` (3 $\to$ 2 hops), `obd -> diag -> brake` (3 $\to$ 2 hops)
  * Protected baseline: `ble -> ivi -> engine` (`fully_protected=True`)
* **Findings (15 total)**: 9 Risk 5 (`BLOCK`), 3 Risk 3 (`FLAG`), 3 Risk 1 (`Informational`).
* **Final Gate Verdict**: **`BLOCK`** (`exit_code = 3`). Omitting `--roles` with `--no-heuristics` triggers `not-analysed` $\to$ **`INCONCLUSIVE`** (`exit_code = 2`).
