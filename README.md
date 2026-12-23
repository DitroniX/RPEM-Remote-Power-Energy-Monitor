# RPEM Remote Power Energy Monitor

<!-- ditronix-project-overview -->
RPEM is a retained remote power and energy-monitoring evaluation project for solar, wind, battery and inverter installations.
<!-- /ditronix-project-overview -->

<!-- ditronix-guide-links -->
## Find a guide

[Project overview](https://docs.ditronix.net/projects/rpem/) · [Code docs](https://docs.ditronix.net/code/RPEM-Remote-Power-Energy-Monitor/) · [GitHub Wiki](https://github.com/DitroniX/RPEM-Remote-Power-Energy-Monitor/wiki) · [Board updates (GitHub Wiki)](https://github.com/DitroniX/RPEM-Remote-Power-Energy-Monitor/wiki/Updates) · [Discussions](https://github.com/DitroniX/RPEM-Remote-Power-Energy-Monitor/discussions)
<!-- /ditronix-guide-links -->

<!-- ditronix-project-at-a-glance -->
## Board at a glance

| What it offers | Details |
| --- | --- |
| Status | Evaluation board; no longer supported. |
| Purpose | Remote power and energy monitoring. |
| Interfaces | Current sensing, meter-pulse and serial-interface reference material. |
| Resources | Original board documentation and bring-up examples. |
<!-- /ditronix-project-at-a-glance -->

RPEM is a STEM project, providing a flexible Remote Power Energy Monitor SDK for your Solar/Wind/Battery/Inverter System.



UPDATE: 20th April 2026.  This evaluation board is no longer supported.

![Display-Type-B](https://ditronix.net/wp-content/uploads/2022/05/RPEM-v1-Remote-Power-Energy-Monitor-SDK-Connections-scaled.jpg?raw=true)

![Display-Type-B](https://ditronix.net/wp-content/uploads/2022/05/DitroniX.net-Banner-RPEM-1-Green-Power-Monitor.jpg?raw=true)

Required Libraries:

- #include "Arduino.h"

- #include "Wire.h"

- #include "i2c_adc_ads7828.h" // https://github.com/4-20ma/i2c_adc_ads7828 (Doc Walker)

- #include <AT24Cxx.h> // https://github.com/cvmanjoo/AT24Cxx (Manjunatyh)

- #include "RS485.h" // https://github.com/RobTillaart/RS485  (Rob Tillaart)


Tags: Breakout, CT, CT Clamp, Current Sensor, Current Transformer Clamp, Display, EEPROM, Energy Monitor, ESP-12, ESP8266, FET Driver, Green Energy, Home Automation, I2C, Integrated, IoT, Meter Pulse Reader, Meter Reader, OLED, Opto Reader, Power Energy, Power Sensor, Remote, RS-485, RS482, RS485, SCT-013, USB UART, Voltage Sensor
Description Specification Reviews (0)


## Purchase

Check the DitroniX website for RPEM boards, kit options and compatible accessories. Check the eBay store for current listings.

<p align="center"><a href="https://ditronix.net/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/DitroniX%20Shop.png" alt="DitroniX Shop" width="49%"></a> <a href="https://www.ebay.co.uk/usr/ditronixuk"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/eBay%20Shop.png" alt="DitroniX eBay Store" width="49%"></a></p>

## Further information

| Project resources | Community and support |
| --- | --- |
| [Code examples](Code/) for firmware and sketches | [Discussions](https://github.com/DitroniX/RPEM-Remote-Power-Energy-Monitor/discussions) for questions and feedback |
| [Datasheets and information](Datasheets%20and%20Information/) for hardware documentation | [Issues](https://github.com/DitroniX/RPEM-Remote-Power-Energy-Monitor/issues) for bug reports and fixes |
| [Certification](Certification/) for project and component records | [Contact DitroniX](https://ditronix.net/contact/) |
| [Project wiki](https://github.com/DitroniX/RPEM-Remote-Power-Energy-Monitor/wiki) for setup and technical guidance | [Other DitroniX projects](https://github.com/DitroniX?tab=repositories) |

[Hackster](https://www.hackster.io/DitroniX) · [X / Twitter](https://twitter.com/DitroniX) · [LinkedIn](https://www.linkedin.com/in/g8puo/) · [Support the STEM projects](https://www.buymeacoffee.com/DitroniX)

**Dave Williams · Maidstone, UK**

Electronics engineer, software developer, R&D support, RF engineering, product certification and testing, and STEM ambassador.

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

<p align="center"><a href="https://www.stem.org.uk/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Learning.png" alt="DitroniX supporting STEM Learning" width="49%"></a> <img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Ambassadors%20Volunteer.png" alt="STEM Ambassadors Volunteer" width="49%"></p>
