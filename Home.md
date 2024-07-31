## Adding a Printer to the Network

### Prerequisites
- **Obtain the MAC Address:** You will need the MAC address of the printer. Many printers have more than one, such as a Wi-Fi MAC address and an NIC MAC address. Refer to your printer's manual to find this information.
- **Prepare the Printer:** Ensure the printer is plugged in, turned on, and connected to the switch. 
  - Disable IPv6 on the printer and set the IPv4 address to automatic. This allows the DHCP server to allocate a reserved address to the printer.

### Setting Up the Printer on the Domain Controller

1. **Open Print Management:**
   - On your Domain Controller (DC) server, click *Tools* and select *Print Management*.

2. **Navigate to Printers:**
   - Expand *Print Management*, then *Print Servers*, and select the server name.
   - Click on *Printers*.

3. **Add Printer:**
   - Click *Add Printer*. A popup window will search for available printers.
   - Select your printer from the search results and click *Next*.
   - Follow the prompts to install the printer driver, if necessary.
   - Give your printer an easily identifiable name.
   - Check the box *Share this printer*.

4. **Configure Sharing:**
   - Once the printer is added, double-click it to open its properties.
   - Go to the *Sharing* tab.
   - Check the box *Share this printer* and give it a share name.

### Adding the Printer to a Network Computer

1. **Add the Printer:**
   - On a network computer, go to **Control Panel** > **Devices and Printers** > **Add a device**.
   - Your newly installed printer should appear in the search results. Select it and install.

2. **Validate Installation:**
   - Go to **Devices and Printers** in the Control Panel to confirm the printer has been installed successfully.
   - Set the printer as the default printer.

3. **Test the Printer:**
   - Right-click on the printer and select *Printer properties*.
   - In the *General* tab, click *Print Test Page* to confirm the printer is functioning correctly.

### Conclusion
Your printer should now be set up and functioning on the network. Enjoy seamless printing across your devices!
