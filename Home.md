# Home

Welcome to the **InkHub Wiki**! This wiki is designed to help you set up and customize your InkHub device, providing all the tools you need to make it uniquely yours.

## About InkHub

InkHub combines the simplicity of e-ink displays with the versatility of a Raspberry Pi, allowing users to create a device tailored to their needs. With an emphasis on customizability, InkHub enables you to design and implement your own modes using Python.

## Wiki Index

1. [[Installation Guide](https://github.com/FrancescoDefulgentiis/inkHub/wiki/Installation-Guide)](https://github.com/FrancescoDefulgentiis/inkHub/wiki/Installation-Guide)
2. [[How to Add Your Custom Modes](https://github.com/FrancescoDefulgentiis/inkHub/wiki/Adding-Custom-Modes)](https://github.com/FrancescoDefulgentiis/inkHub/wiki/Adding-Custom-Modes)
3. [[Troubleshooting and FAQ](https://github.com/FrancescoDefulgentiis/inkHub/wiki/Troubleshooting-and-FAQ)](https://github.com/FrancescoDefulgentiis/inkHub/wiki/Troubleshooting-and-FAQ)

---

# Installation Guide

## Prerequisites

### Hardware

- Raspberry Pi (recommended model: Raspberry Pi Zero 2 W)
- Compatible e-ink display and its HAT (e.g., HINK-E075A01 7.5" E-Ink Display)
- Case with 5 physical buttons (3D print files will be available soon)
- Moisture sensor (optional, for the "Plant Moisture" mode)

### Software

- Raspberry Pi OS (latest version)
- Python (pre-installed on Raspberry Pi OS)

## Installation Steps

1. **Prepare the Raspberry Pi:**

   - Install Raspberry Pi OS on your SD card using tools like Raspberry Pi Imager.
   - Connect your Raspberry Pi to a monitor, keyboard, and mouse. Boot it up and complete the setup process.

2. **Install Required Libraries:**
   Use the provided `requirements.txt` file to install all necessary Python libraries:

   ```bash
   sudo apt update && sudo apt upgrade
   sudo apt install python3-pip
   pip3 install -r requirements.txt
   ```

3. **Clone the InkHub Repository:**

   ```bash
   git clone https://github.com/your-username/Inkhub.git
   cd Inkhub
   ```

4. **Configure Your Display:**
   Edit the configuration file in the repository to match your e-ink display model. Refer to the manufacturer's documentation for details.

5. **Launch InkHub:**
   Start the main InkHub script:

   ```bash
   python .\app.py
   ```

---

Need more help? Check out the [[Troubleshooting and FAQ](https://github.com/your-username/Inkhub/wiki/Troubleshooting-and-FAQ)](https://github.com/your-username/Inkhub/wiki/Troubleshooting-and-FAQ) page or join the community discussion on GitHub!