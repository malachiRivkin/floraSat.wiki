To fulfil [Requirement 4.0](https://github.com/malachiRivkin/floraSat/wiki/Requirements), various sensors are needed. These sensors observe the environment inside each plant chamber, allowing respiration, photosynthesis, and support system health to be monitored. Various sensor types are identified to suite each measurement requirement, and a trade study was conducted to inform/optimize specific sensor selection.

# Sensors!
As with most design problems, iteration will likely be required to ensure compatibility of size, mass, power consumption, and data product - power and data are particularly critical in the SmallSat design space.

## Barometric Pressure
Critical in confirming the environmental chamber seal remains viable.
| Candidate | Size | Mass | Peak Power | Energy per Sample | Interface | Data | Cost | Notes |
|-----------|------|------|------------|-------------------|-----------|------|------|-------|
|    Apogee SB-100       |      |      |            |                   |           |      |      |       |
|           |      |      |            |                   |           |      |      |       |
|           |      |      |            |                   |           |      |      |       |

## Temperature
Provides feedback to the thermal control system, verifies habitability.
- K type TC
- RTD
- thermistor

# Oxygen Gas Content
Indicates photosynthetic activity.
- SGX-4OX

# CO2 Gas Content
Indicates cellular respiration activity (i.e. seedling gemination)
- CozIR®-A 2,000 ppm CO2 Sensor
- Infineon XENSIV™ PASCO2V01 3,000ppm CO2 Sensor

# Voltage regulator
Accepts a variety of input voltages from the host spacecraft, stepping down to a value compatible with the experiment avionics.

- DRV22fxxx Series - Pololu Electronics makes a fabulous dev board:  [link](https://www.pololu.com/product/2857) (radiation tolerance unknown)

# Visual Camera
Allows inspection of organism growth!
Special attention to the produced data product is required, to ensure the downlink 'data budget' balances.
- IDS miniature cameras
- 

last edit: 22 Aug 2025