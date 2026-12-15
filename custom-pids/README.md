# BMW G31 B47 520d — Torque Pro custom PIDs

The CSV is the supplied file, preserved with all nine PID rows and equations.

## Import
1. Copy `BMW_G31_B47_520d_TorquePro_PIDs.csv` to the phone.
2. Import it in Torque Pro using the custom-PID import function.
3. Open AA Torque Settings and edit a gauge or display.
4. Select the imported PID from the PID list. AA Torque queries Torque Pro's `listAllPIDs()` service, so it does not keep a separate copy of the custom PID definitions.

## Entries from the supplied CSV

| Short name | Mode/PID | Equation | Units | Source note |
|---|---:|---|---|---|
| Boost actual | `0170` | `(D*256+E)/32` | kPa abs | Actual boost |
| Boost target | `0170` | `(B*256+C)/32` | kPa abs | Commanded boost |
| Baro | `0133` | `A` | kPa abs | Barometric pressure |
| Oil temp | `015C` | `A-40` | °C | Verify availability on this car |
| Rail press | `0123` | `((A*256)+B)*0.1` | bar | Test availability |
| LP fuel | `010A` | `A*0.03` | bar | Test availability |
| MAP test | `010B` | `A` | kPa abs | May be unsupported |
| Torque % | `0162` | `A-125` | % | Percent only |
| Ref torque | `0163` | `(A*256)+B` | Nm | Not remap torque |

The CSV notes about verification and PID support are retained. Confirm live values and units on the vehicle before relying on them.
