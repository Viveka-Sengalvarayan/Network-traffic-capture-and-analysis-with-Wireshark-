# Network-traffic-capture-and-analysis-with-Wireshark
## AIM:
To capture and analyze network traffic using Wireshark in order to observe protocols, packets, and potential anomalies.
## Requirements:
- **Hardware:**
    - Computer with internet access
    - Network adapter (Ethernet/Wi-Fi)
- **Software:**
    - Wireshark (latest stable version)
    - Sample PCAP files (optional for offline analysis)
## Architecture:
```mermaid
flowchart TD
    A[Network Interface Card] --> B[Wireshark Packet Capture Engine]
    B --> C[Packet Decoder & Protocol Analyzer]
    C --> D[Packet Display & Filtering Interface]
    D --> E[Investigator Analyzes Network Data]
    E --> F[Findings: IPs, Ports, Protocols, Anomalies]
```
## DESIGN STEPS:
### Step 1:
Install Wireshark on the system.

### Step 2:
Launch Wireshark and select the network interface (Ethernet/Wi-Fi).

### Step 3:
Start the capture, apply filters (like http, tcp, ip.addr == x.x.x.x) to analyze specific traffic, and stop the capture after observing relevant data.
### Step 4:
**Analyze traffic to identify:**
  - Source & Destination IP addresses
  - Protocols (HTTP, DNS, TCP, UDP, etc.)
  - Suspicious activities (e.g., unusual ports, repeated requests).
## PROGRAM:
Wireshark Packet Capture and Filter Usage

## OUTPUT:
### Captured Packets with Protocol Analysis and Detailed Packet Info
- Selecting Port 443 for HTTPS Traffic
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/57a288ce-3e23-42b8-a732-97062bafc88f" />
- TCP SYN Filtering
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d68be702-0b42-492e-a13b-aab56093153b" />
- UDP Filtering
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/20de3d81-15e3-48b8-be6f-4fa40f1f5c6a" />
- Name resolution for Ease
  <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/92ed2b07-e8e3-45b3-8c65-809ec0290e71" />
- Select a Conversation
  <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/91375cdc-bf56-4ec4-8814-cfaf28ab7d64" />

- Selected Conversation for further analysis
  <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ce60f71e-42fd-4828-9678-b021e4bc829e" />


## RESULT:
Network traffic was successfully captured and analyzed using Wireshark.
