# Code for Laptop

## Description

The Magnetic Field Viewer code is a Python-based system for visualizing real-time magnetic field data from remote sensors. It integrates network communication protocols to receive data via TCP and UDP channels and supports remote control of data sources using SSH through Paramiko. Data parsing routines handle incoming sensor streams, which are then visualized using a combination of graphical libraries. 2D heatmaps are rendered using OpenCV and Matplotlib, while 3D field distributions are displayed interactively using Plotly. 

## Overview

This application simulates acquiring sensor data from a remote device and provides:

1. Real-Time Data Acquisition : Listens for TCP data to parse and log the sensor readings and UDP packets for a heatmap update.
2. Visualizations : The following two methods are used
   - 2D Heatmaps: Multiple views are created by binning data and colorizing using OpenCV functions.
   - 3D Scatter Plot: Uses Matplotlib’s 3D capabilities to render a spatial distribution of the magnetic field.  
3. User Interface : A full-screen Tkinter interface provides control buttons (Start, Stop, Pause, Reset) and coordinate updates. Additionally, arrow key handlers allow real-time adjustment of the coordinates and x,y,z keys for toggling between mode of magnetic field being plotted.
4. Remote Control : Uses Paramiko for SSH connections to a Raspberry Pi to launch remote scripts that send sensor data and accept commands from the viewer application.


## Installations Rquired
Make sure you have Python 3 installed along with the following packages:
- numpy
- matplotlib
- opencv-python
- Pillow
- paramiko
- tk

## Additional Setup
- Ensure that you have a remote device (like a Raspberry Pi) configured for SSH, and the necessary scripts (for example, magpi1.py) are available on the remote system.
- The code references a simulation script (simulation.py) that should be present in the same directory. This script simulates sensor data acquisition. To use this jus toggle the SIMULATION variable in the code to 1.

## Usage

1. Configure Remote Parameters : 
  - Edit the parameters at the top of the code to match your Raspberry Pi or remote sensor settings: PI_HOSTNAME, PI_USERNAME, PI_PASSWORD
  - REMOTE_SCRIPT_PATH should point to the remote Python script (e.g., magpi1.py).
2. Run the main Python file : Use the command python maglap.py
3. Using the Interface :
   - Control Buttons: Click Start, Stop, Pause, or Reset to control data acquisition.
   - Coordinate Updates: Enter new coordinate values (r, θ, z) and click Update Coordinates. You can also use the arrow keys for quick changes.
   - Toggling mode of magnetic field: Use x key to plot Bx signed, y key to plot By signed, z key to plot Bz signed and m to plot modulus of B.
