<p align="center"><img src="https://raw.githubusercontent.com/mamun01eee/mamun01eee/main/assets/banner.svg" width="100%" alt="Abdullah Al Mamun: Power Sector and Industrial Electrical"/></p>

![PFI and APFC Panel cover](cover.png)

# PFI and APFC Panel

By [Abdullah Al Mamun](https://github.com/mamun01eee), Meherpur, Bangladesh. Live interactive diagrams: [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

![PFI and APFC Panel diagram](diagrams/pfi-apfc-panel.svg)

## Overview

Motors draw lagging reactive power; the capacitor bank supplies it locally so the supply carries mostly useful power. The CT sits on the main incomer, upstream of both load and capacitor bank, so the APFC relay sees the true net power factor.

## Components and blocks

| Block | Rating / state | What it does |
| --- | --- |
| Supply | LT INCOMER | Incoming LT supply to the main incomer. |
| Main Incomer + CT | UPSTREAM OF EVERYTHING | CT on the incomer measures load plus capacitor current together. |
| APFC Relay | CURRENT + VOLTAGE SENSING | CT current and a voltage sensing line from the LT bus give it the phase angle. |
| Capacitor Steps | FUSE + CONTACTOR + REACTOR | Each step: fuse and contactor, detuned reactor in series, then the capacitor: switched in sequence as load rises. |
| Industrial Load | LAGGING PF | Motors and other inductive loads on the same LT bus. |

## Sequence and checks

- **CT sensing:** on the main incomer, upstream of load and bank: never on the load branch alone.
- **Voltage sensing:** a separate line from the LT bus lets the relay measure phase, not just current.
- **Step switching:** steps switch in one at a time (watch the step lamps) to hold about 0.98 lagging; discharge resistors must bleed charge before re-switching.
- **Result:** lower line current for the same work, less loss, no utility penalty.

## Safety checks

- Isolate and prove dead before working on any live equipment.
- Verify ratings, protection settings and earthing before energising.
- Label every feeder and control wire so faults can be traced safely.

## Related

- All electrical projects: https://github.com/mamun01eee/electrical-projects
- Live portfolio: https://mamun01eee.github.io/abdullah-al-mamun-portfolio/
- GitHub profile: https://github.com/mamun01eee
- LinkedIn: https://www.linkedin.com/in/mamun01eee/
- Email: mamun01eee@gmail.com
