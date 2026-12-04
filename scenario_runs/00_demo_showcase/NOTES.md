# All-in-One Minimal Demo Showcase (`00_demo_showcase`)

A compact 9-component, 4-ECU vehicle architecture designed to demonstrate **every core feature** of the ARXML SecDiff pipeline in a single run:

- **3-Valued SecOC**: `None` (`RTE_LOCAL`), `True` (`SECURED-I-PDU` — cryptographic DFS pruning on `engine`), `False` (`UNPROTECTED` bus).
- **Both Interface Types**: `SENDER-RECEIVER-INTERFACE` (1 edge) and `CLIENT-SERVER-INTERFACE` (2 bidirectional edges `#request` / `#response`).
- **All 8 Active Finding Categories**:
  1. `newly-reachable` (`ble -> steer`, `ble -> brake`)
  2. `new-attack-path` (`obd -> brake` shortened from 3 hops to 2 hops via Client-Server `#request`)
  3. `secoc-removed` (`iviToSteer` loses `<SECURED-I-PDU>`)
  4. `unprotected-new-hop` (`diagToBrake` Client-Server connector without SecOC)
  5. `newly-bus-visible` (`bleToDiag` exposed onto bus after `diag` rehost)
  6. `rehosted-component` (`diag` moved `InfotainmentEcu -> GatewayEcu`)
  7. `component-added` (`monitor` added on `GatewayEcu`)
  8. `component-removed` (`legacyMod` removed from `InfotainmentEcu`)
- **Final Verdict**: `BLOCK` (exit code 3).
