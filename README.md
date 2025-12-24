MikroTik Domain Bypass Generator
A lightweight Windows batch script that automates the creation of MikroTik RouterOS Firewall Address Lists. It takes raw URLs (e.g., https://www.youtube.com/watch?v=...) and converts them into clean domain entries compatible with RouterOS.

🚀 Features

Smart URL Cleaning: Automatically removes http://, https://, www., and trailing paths/queries. You can paste full URLs, and the script extracts only the domain.

Dual Modes:


Single Mode: Interactive console for quick, one-off domain cleaning.


Bulk Mode: Drag-and-drop a text file containing hundreds of URLs to process them instantly.




Hardware Safe: Includes an automatic delay every 100 entries during bulk export to prevent CPU spikes on entry-level devices (like the hAP lite).

Auto-Formatting: Generates a ready-to-use .rsc file for immediate import.

🛠️ How to Use
Option 1: Bulk Processing (Recommended)
Create a text file (e.g., domains.txt) with a list of URLs you want to bypass/route.

Drag and drop that text file directly onto mt_gen.bat.

The script will generate a file named mikrotik_import.rsc in the same folder.


Option 2: Single Entry
Double-click mt_gen.bat.

Paste a URL when prompted and hit Enter.

The script will display the cleaned domain and the specific RouterOS command to add it.

in RouterOS
Once you have generated the mikrotik_import.rsc file:

Upload the .rsc file to your MikroTik router (Files menu).

Open a Terminal in WinBox.

Run the following command:

Bash

/import mikrotik_import.rsc

(Note: This creates an address-list named VPN_Bypass. You can change this variable inside the script if needed.)

📝 Configuration
You can edit the top of the script to change the default list name:

set LIST_NAME=VPN_Bypass
DOS

set LIST_NAME=VPN_Bypass
