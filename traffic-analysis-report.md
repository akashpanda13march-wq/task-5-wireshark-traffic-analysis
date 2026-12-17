# Task 5: Capture and Analyze Network Traffic

## Objective

Capture a short sample of my Mac’s network traffic and identify the protocols present.

## Method

- **Tool:** Wireshark
- **Interface:** Wi-Fi (`en0`)
- **Activity:** Captured traffic while browsing the web
- **Filters reviewed:** `arp`, `tcp`, and `udp`
- **Capture file:** `wifi-traffic-capture.pcap`

## Protocols observed

- **ARP:** Local network requests and replies that help devices find the hardware address associated with a local IPv4 address.
- **TCP:** Connection-based traffic used by many web connections.
- **UDP:** Datagram traffic also appeared in the capture.
- **TLS:** Encrypted application data appeared in the capture; the contents were not readable in Wireshark without decryption keys.

## Conclusion

The capture included local network address-resolution traffic and web-related TCP, UDP, and encrypted TLS traffic. Wireshark’s display filters helped isolate and inspect each protocol.

## Evidence

- Capture: `wifi-traffic-capture.pcap`
- ARP filter screenshot: `arp-filter.png`
- TCP filter screenshot: `tcp-filter.png`
- UDP filter screenshot: `udp-filter.png`
