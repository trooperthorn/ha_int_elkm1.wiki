# Setup Guide

Follow these steps to connect your Elk-M1 security panel to Home Assistant.

## Prerequisites
Before adding the integration, ensure that your Elk-M1 panel's serial port transmit options (**G35 through G40**) are enabled via the ElkRP Windows programming software so that the panel broadcasts real-time state updates.

---

## Step-by-Step Configuration

1. Navigate to **Settings** > **Devices & Services** in your Home Assistant UI.
2. Click **Add Integration** in the bottom right corner.
3. Search for **Elk-M1 Security** and select it.
4. Choose your connection method:
   * **Network (M1XEP):** Enter the IP address and port (default `2101` for non-secure, `2601` for secure) of your M1XEP Ethernet module.
   * **USB / Serial Port Discovery:** The integration will automatically scan available system ports, test hardware responses, and present a dropdown highlighting detected Elk panels (marked with 🎯).
5. (Optional) Enter your default master/user PIN code if you wish to allow quick arming/disarming directly from the Home Assistant dashboard without entering a code every time.
6. Click **Submit**.

The integration will initialize connection, verify panel parameters, and automatically load your areas, zones, keypads, outputs, and counters.