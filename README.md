# Home Assistant Helios Calculator - README
![Helios Calculator](images/HeliosCalculatorBanner.jpeg)

## Intro
The **HELIOS Calculator** is a native Home Assistant Service designed to demonstrate how
Python **SciPy Linear/MILP Programming** can be used from a Home Assistant Custom Component.

**WARNING:** The Current Version is a **Proof of Concept** for the Helios Calculator and does NOT yet deliver a real-life implementation yet.

[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-Integration-3DDC84?logo=home-assistant&logoColor=#03A9F4)](https://www.home-assistant.io/) 

## Features
- **LP/MILP Optimization:** Uses SciPy linear programming to minimize energy costs for a simple model.
- **WARNING:** This is a Proof of Concept to demonstrate that LINPROG in Home Assistant (actual functions will be delivered later)!

## Description
Provide a service that calculates the lowest cost for a very simple model with 3 input parameters (Energy Demand, Low Tarif and High Tarif)
and 3 variables (Low and High Tarif Energy and Solar Production).
<br>See the **[Helios Calculator Documentation](DOC.md)** for details.

## Installation
- **Prerequisites:**
  * Access to Marketplace (via Settings) on your Home Assistant System
    
- **Marketplace:** 
  * On the Marketplace Browse Tab: **Search** for "Helios Calculator"
  * Click the **"Helios Calculator"** to open the Helios README page with the [Install] button
  * Press the **[Install]** button to start the installation
  * Press the **[Install]** button again to accept the warning and to start the download
  * Helios Calculator is stored in the following folder: /config/custom_components/helios_calculator

- **Integration:**
  * Press **Send** to add the Helios Calculator integration 
  * A popup appears: "Configuration created for Helios Calculator" with a "Complete" button
  * Press **Complete** to close the popup
  * **Note:** All further configuration is done in the call to Helios Calculator Service  

- **Restart** Home Assistant
  * Make sure that all modules of Helios Calculator are reloaded
- Create an **Automation** to start the Helios Calculator Service (see the example)

## What's New:
- **Proof of Concept**: for LINPROG in a HA Custom Component
- See for details: **[Release Notes](RELEASE_NOTES.md)**

# License
**[Helios Calculator License](https://github.com/Jos1958/ha-helios-calculator/blob/main/LICENSE)**

**Keywords:** Home Automation, Home Assistant, Linear Programming, Optimal Cost, Solar, Energy

[README](README.md) - [Doc](DOC.md) - [Why LP](WHY.md) - [Release Notes](RELEASE_NOTES.md) - [License](LICENSE "GitHub Docs")
