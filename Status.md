### 2018-06-13 Lou Nigra
**Flight 119:**
- Demonstrated communications with the OBC via the XBee link with a simple message echo from the payload transceiver and the OBC. It seemed to take two tries to get the OBC echo to work.
- There is still a serious problem with the uplink range, which cut out at about 2000m. This range is on order of 1/100 of the expected range at full sensitivity. The sampled background spectrum viewed on the ground was on the order of 40 dB above the sensitivity level noise which would reduce the range by that amount. So, the likely candidate is excess noise from some source.
- It's not likely to be noise from other payload elements as this flight only had the OBC, a Byonics beacon and the new low power beacon. None of these produce much noise based on lab measurements with a sniffer antenna. So, it's either self-generated (by the transceiver) or there is some ground-based interference.
- The flight was limited to a short ground range and there is an airport nearby so this is another candidate.

### 2018-01-31 Lou Nigra
**Flight 115:**
- Chase crew had difficulties with the ground unit and never got it functional for any length of time, so Payload reception of ground unit transmissions wasn't tested. Don't know if the extended reception window fixes the problem.

### 2018-01-27 Lou Nigra
**Will use _master_ for flight today:** Changed my mind about loading the dev version for the flight today. I forgot that it's relatively easy to get the SD card out of the Ground Unit: Remove the lid and CAREFULLY (avoid bending) remove the larger shield cover. e Software has some improvements:
- Missed ground packets may be due to insufficient time to transmit and receive full ground packet with only one second before power saving. The window was extended to two seconds.
- To see if there's any RF interference causing the problem, the payload unit now measures the background spectrum prior to transmission and sends it with the packet. The Ground unit now has a n ASCII-Graphics display of the downloaded spectrum on its serial monitor.

**Current Drain/Battery Life:** With the software changes being flown today, I decided to measure the Payload Unit current for battery life estimates:

- 180 mA with good RF link to Ground Unit
- 220 mA with no RF Link to Ground Unit.

This was done by using an ammeter in the ground lead, probing the voltage across the ammeter terminals with an oscilloscope, triggering it on the signal and expanding the timescale to 1 s/div to capture a whole cycle, and activating the Measure menu so that the mean value is displayed. Using the ratio of the highest current reading on the power supply to the peak oscilloscope voltage to scale the mean value for the actual mean current.

The 2x2 cell configuration provides 1500 mAH capacity. At full battery health, room temperature and good RF link:

- Max Lifetime: 1500 / 180 = 8.2 hr

Assuming 50% of the time at good RF link and allowing for 20% capacity reduction due to aging:

- Expected lifetime: 1200 / 200 = 6 hr

### 2018-01-26 Lou Nigra
Created a dev branch off the master that was intended for the Nite-Lite flight tomorrow in order to incorporate the [ftp-like CLI library header](https://github.com/lnigra/MaintenanceConsole) I'm developing. Will try to install and verify it tomorrow morning and use it for the flight. This will allow the chase crew to directly read the Ground Unit's log file in the Serial Monitor should it be required to help locate the payload.