**Advanced Wireless Security Auditing: WPA2 Handshake Analysis**
License: MIT
Stars
This repository provides a comprehensive technical breakdown of the 4-Way Handshake capture process. It is designed for cybersecurity researchers to understand the vulnerabilities in IEEE 802.11 networks. For educational purposes only; use on your own networks and comply with laws.
Table of Contents

**Architectural Workflow**
1. RF Environment Initialization (Layer 1 & 2)
2. Spectral Analysis & Reconnaissance
3. Targeted Frame Filtering
4. The 4-Way Handshake Trigger (Deauthentication)
5. Cryptographic Brute-Forcing (Offline Analysis)

**Technical Reference Table**
Best Practices for Defense
Prerequisites
Installation and Usage
Contributing
References

**Architectural Workflow**
**1. RF Environment Initialization (Layer 1 & 2)**
Before capturing packets, the wireless interface must be decoupled from the OS networking stack.

The Problem: By default, interfaces operate in Managed Mode, filtering out any frames not addressed to their specific MAC.
The Solution: Shifting to Monitor Mode allows the radio tap header to capture all 802.11 frames in the air regardless of the destination.


Terminate interfering daemons (wpa_supplicant, NetworkManager)
to prevent automated channel switching.
sudo airmon-ng check kill
Transition wlan0 to a virtual monitoring interface (wlan0mon).
sudo airmon-ng start wlan0
**2. Spectral Analysis & Reconnaissance**
Using airodump-ng, we perform a passive scan of the 2.4GHz or 5GHz spectrum.

BSSID: The hardware MAC address of the Access Point (AP).
Beacons: Periodic frames sent by the AP to announce its presence.
Data/s: Indicates active traffic, essential for choosing a target with connected clients.

**3. Targeted Frame Filtering**
Once a target is selected, we must lock the hardware's frequency (Channel) to avoid packet loss during hopping.

Capture specific traffic and write to disk (.cap format)
-c: Sets the fixed frequency channel.
--bssid: Filters frames based on the AP's MAC address.
-w: Prefixes the capture file for post-processing.
sudo airodump-ng -c 2 --bssid E4:FO:C4:6T:56:T6 -w handshake_log wlan0
**4. The 4-Way Handshake Trigger (Deauthentication)**
The WPA/WPA2 4-Way Handshake occurs only when a client (Station) authenticates with an AP. To capture this without waiting for a new user, we use a Deauthentication Attack.

How it works: We spoof the AP's MAC address and send "Deauth" frames to the client. The client is kicked off and immediately attempts a re-connection.
The Prize: During the re-connection, the exchange of the MIC (Message Integrity Check) and Anonce/Snonce (random numbers used to generate keys) happens. We capture these encrypted values.


Execution of the Deauth frame injection
-0: Specifies the deauthentication frame type.
15: Number of deauth bursts sent.
-a: The target Access Point BSSID.
sudo aireplay-ng -0 15 -a E4:FA:C4:0D:56:F5 wlan0
**5. Cryptographic Brute-Forcing (Offline Analysis)**
Now that we have the handshake saved in handshake_log-01.cap, we perform an offline dictionary attack.

PBKDF2 Algorithm: WPA2 uses a heavy hashing algorithm. We take a word from our list, combine it with the SSID (Network Name), and run it through 4096 iterations of SHA-1.
Matching: If our generated hash matches the one we captured from the air, the password is recovered.


Utilizing the RockYou wordlist for computational verification
aircrack-ng -w /usr/share/wordlists/rockyou.txt handshake_log-01.cap
Technical Reference Table
Command Component: airmon-ng
Logic: Driver Level
Technical Purpose: Manages kernel-level drivers for monitor mode.
Command Component: airodump-ng
Logic: Packet Sniffer
Technical Purpose: Captures raw 802.11 frames and extracts metadata.
Command Component: aireplay-ng
Logic: Packet Injector
Technical Purpose: Generates and injects custom frames into the RF medium.
Command Component: aircrack-ng
Logic: Cryptanalysis
Technical Purpose: Multi-threaded CPU/GPU cracker for WPA/WEP hashes.
Best Practices for Defense
To defend against the attacks demonstrated in this documentation:

Use WPA3: It utilizes SAE (Simultaneous Authentication of Equals) which is immune to offline dictionary attacks.
Complex Passwords: Ensure the PSK (Pre-Shared Key) is at least 12-15 characters with mixed symbols.
Disable WPS: Wi-Fi Protected Setup is a common entry point for PIN-based brute-forcing.

**Prerequisites**

Kali Linux or a compatible distribution.
Monitor mode supported WiFi adapter (e.g., Atheros chipset).
Aircrack-ng suite installed (sudo apt install aircrack-ng).
Legal Disclaimer: These tools should only be used on your own networks for educational purposes. Any illegal use is your responsibility.

**Installation and Usage**

Clone the repo: git clone https://github.com/cinar-repo/wpa2-handshake-audit.git
Follow the steps in the README.
Run example scripts (if added).

Contributing
Pull requests are welcome! For example:

Add WPA3 extensions.
Integrate more tools.
Fix bugs.

To contribute: Fork, create a branch, commit, and open a PR.
References

Aircrack-ng Official Wiki
IEEE 802.11 Standards
Articles on WPA2 Vulnerabilities
