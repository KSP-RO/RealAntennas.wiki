# Antenna Debugger Introduction
Although most people will never need to use the antenna debugger, it is still a useful tool to understand why a connection does or doesn't work, and how you can change that.
# Reading the Antenna Debugger
For this example, we will use the Apollo HGA in lunar orbit to demonstrate how to interpret the Antenna Debug window
## Choosing a connection
When the connection debug window is first opened, it will show a list of all antennas in the same radio band that have a direct line-of-sight to the antenna being debugged, including antennas on other vessels. This means antennas obstructed by the Earth or other planets will not be shown in this window. To continue, choose an antenna to keep debugging. For this example, we will choose DSS 14 - Goldstone.

![Screenshot 2025-01-28 140055](https://github.com/user-attachments/assets/8f0b64b9-0455-45c7-ab2a-40e782697286)

Once an antenna is selected, the full debug readout for that connection will open.
![image](https://github.com/user-attachments/assets/13be7478-745e-4782-9848-94025daeef69)

## Transmitter and receiver
The first parts shown in the connection debug readout is the Transmitter and Receiver information.
### 1. Antenna
This is the antenna being used on both sides of the connection. Here, we can see the transmitter is the Apollo High Gain Antenna located on the vessel Apollo Test, while the receiver is DSNTrackingStation on Earth
### 2. Power and Received Power
This shows the power output of the transmitter (30 dbm) and the amount of power received by the receiver (-87.84 dbm)
### 3. Target
This shows the target the transmitter and receiver are pointing at, and the relative locations of those targets (these locations use game engine coordinates and aren't important to the player). This shows the Apollo High Gain Antenna is pointed at Earth. You may notice the target field for the DSNTrackingStation is blank. This is because tracking stations on earth are considered to be able to point at everything at the same time, so they have no "target".
### 4. Position
This shows the position of the transmitter and receiver. These positions are relative using game engine coordinates, like the target position, and aren't important to the player.
### 5. Beamwidth
This shows the 3 dB-width of the antenna beam in degrees, or how far something needs to be off the centerline of the antenna beam for it to suffer 3 dB of losses. This is also shown in the map view as a dark purple cone, and is inversely proportional to antenna gain. The Apollo High Gain Antenna has a beamwidth of 6.97 degrees, while the much higher gain DSNTrackingStation has a beamwidth of only 0.15 degrees.
### 6. Antenna AoA and Antenna Elevation
This shows the relative pointing of the two antennas at each other. The Apollo High Gain Antenna is pointed at the Earth, not the DSNTrackingStation directly, so it has an Angle-of-Attack of 0.6 degrees, which means the DSNTrackingStation is 0.6 degrees off the center of the antenna beam. This is much smaller than the antenna 3 dB-width of the antenna beam (6.97 degrees), so the losses due to pointing inaccuracies should be minor. The DSNTrackingStation has an Antenna AoA of 0 degrees (since as mentioned above, Tracking Stations are considered to be perfectly pointed at everything) which is smaller than it's 3-dB beamwidth of 0 degrees, so it's losses due to pointing inaccuracies should be minor. You will notice the DSNTrackingStation also has an Antenna Elevation reading. This is the degrees of antenna elevation above the horizon of the Earth (such that an antenna will be pointing straight up at an elevation of 90 degrees). Just as the sun appears to warp and change color as it approaches the horizon, radio waves that pass low to the horizon will also be warped and changed, causing atmospheric losses. This effect only becomes significant below about 10 degrees of antenna elevation.