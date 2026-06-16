# Electronic Marshal System - Frontend Showcase

<img src="images/login.png" alt="Login Interface" style="border: 1px solid #555;"/>

## 🏁 Project Overview

This repository showcases the frontend of the Electronic Marshal System (Elektronikus Bírói Rendszer - EBR), developed for the Hungaroring race track. I was responsible for the frontend development of this project.

This application serves as a critical control panel used by track marshals at various posts around the circuit. It allows operators to record and transmit events that happen on the track in real time.

**Technologies used:** Vanilla JavaScript, HTML5, CSS3.

## 🖥️ Interface Overview

To provide a clear understanding of how the system is used during a race, here is a practical breakdown of the main operator screen (Incident Mode), explaining its layout from top to bottom:

<img src="images/incident_mode.png" alt="Main Interface" style="border: 1px solid #555;"/>

* **Incident List (Top):** The main upper section displays a list of available incidents. A marshal can select a maximum of one incident at a time.
* **Selection Summary (Middle):** Just below the list, the system prominently displays the text of the currently selected incident.
* **Start Numbers (Middle):** Below the incident text, marshals can input the start numbers (car numbers) of the vehicles involved in the event.
* **History (Middle-Bottom):** This section shows the most recently submitted incident for reference.
* **Status Bar (Bottom):** At the very bottom, the interface displays the **Post Number** on the left (which serves as the unique identifier for the marshal's location) and the **Current Track Time** on the right.

## ✨ Main Features

- **Dual Operation Modes**
  - A streamlined interface that allows marshals to switch instantly between **Incident Mode** (for reporting track events, e.g., cars off-track) and **Flag Mode** (for deploying visual racing flags).
  
  <br>
  <img src="images/mode_selector.png" alt="Mode Selector" width="400" style="border: 1px solid #555;"/>

- **Flag Mode**
  - Provides an intuitive interface to deploy, manage, and clear active racing flags.
  
  <br>
  <img src="images/flag_mode.png" alt="Flag Mode" width="400" style="border: 1px solid #555;"/>

- **Post-Specific Configuration**
  - Secure initialization process where marshals can configure the dashboard for their specific track post number before the race begins.
  
  <br>
  <img src="images/add_post.png" alt="Post Configuration" width="400" style="border: 1px solid #555;"/>

- **Robust Error Handling & Safety**
  - Features critical visual alerts for server connection loss, timeouts, or rejected commands, ensuring operators are always fully aware of the system's live status.
  
  <br>
  <img src="images/error_lost_connection.png" alt="Connection Lost Error" width="400" style="border: 1px solid #555;"/>
  <img src="images/error_no_incident.png" alt="No Incident Error" width="400" style="border: 1px solid #555;"/>
