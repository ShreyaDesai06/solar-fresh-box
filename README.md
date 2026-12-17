# Solar Fresh Box – Solar Powered Cooling System

A portable thermoelectric cooling hardware prototype developed to explore solar-assisted cooling for rural and off-grid communities.

## Hardware prototype

![Solar panel, cooling unit and charge controller](hardware-setup.jpg)

![Insulated chamber and lid-mounted cooling unit](inside-box.jpg)

## Components

| Component | Specification |
|---|---|
| Solar panel | 10 W |
| Battery | 12 V, 4 Ah (48 Wh nominal) |
| Charge controller | 12 V system |
| Peltier module | TEC1-12706 |
| Temperature module | Manual control |
| Cooling assembly | Heat sinks and fan |
| Storage chamber | 5 mm foam board |

## System architecture

Solar panel → Charge controller → Battery → Temperature module → Peltier cooling module → Insulated chamber

## Working principle

The solar panel supplies energy through a charge controller to the battery system. The Peltier module transfers heat from the inside of the chamber to the outside when powered by DC. Heat sinks and a fan dissipate heat, while the insulated chamber limits heat ingress. A manual temperature module allows adjustment of the cooling level.

## Implementation and testing

- Fabricated and sealed the foam-board chamber.
- Mounted the thermoelectric cooling assembly on the lid.
- Integrated solar charging, battery storage and temperature control.
- Tested operation under sunlight and shade.

## Results and limitations

The team reported noticeable cooling through touch-based observation, improved cool-air retention with insulation, battery-backed operation in shade and functioning temperature control. No measured temperature series, current draw, battery runtime or food-preservation trial is documented. The 10 W panel may not meet the full operating demand of the cooling assembly; sustained operation depends on actual load, sunlight and battery capacity. This is an educational prototype, not a validated food-safe refrigerator.

## Future scope

- Quantitative temperature and power logging.
- Improved insulation and solar/battery sizing.
- Automatic temperature regulation and IoT monitoring.

## Team and acknowledgement

Rakshita, Shreya and Shrinidhi A J — Department of Electrical and Electronics Engineering, Vidyavardhaka College of Engineering, Mysuru (2025–26).

Developed under the guidance of Prof. Mohamed Jalaluddin (as named in the project presentation).

## Repository contents

This hardware project is documented using the original prototype photographs and a summary of the team report and presentation. No custom firmware was supplied.
