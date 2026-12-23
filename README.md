# A very simple USB to RS-232 Converter
This device was intendedn for remote control of Testequipment like Agilent 34401A over RS-232 since commercial options are very expensive, or do not provide the necessary handshaking signals on the DTR/DSR lines. It works directly with such test equipment in the default configuration using Picocom with the following arguments: -b 9600 -y e -d 7 -p 2 --omap crcrlf
## features:
- 2 fully independent ports
- full RS-232 including hardware flow control and handshaking
- supports all common frame formats 8N1, 7N2 odd, even and no parity
- works with default linux USB drivers
- no programming required

## Notes for replicating this project:
- USB Datalines are routed as a differential pair intended for 4-Layer boards, though it *might* still work with only 2 Layers
- Version 1.0 had a design flaw where Pin 20 was grounded, which prevents operation. This is fixed from V2.0 onwards
- only populate one of each Resistors R31/32 and R33/34 to choose between always active and only active with valid RS-232 voltage levels
<img width="2615" height="1701" alt="20261223_172604 (1)" src="https://github.com/user-attachments/assets/e0958e22-ff75-4482-8000-37f83c43d9c3" />
