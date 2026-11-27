# Networking Deep Dive — IPv4 & Subnetting

## Objective

Develop a practical understanding of IPv4 addressing, subnet masks, CIDR notation and subnet capacity using Ubuntu Linux.

## Tools Used

- Ubuntu Linux (WSL2)
- Linux terminal
- ipcalc
- Manual subnetting calculations

## Practical Commands

```bash
ip -br addr
ip -4 addr
ipcalc 192.168.1.10/24
ipcalc 192.168.1.10/25
ipcalc 192.168.1.10/26
ipcalc 192.168.1.10/28
```

## Subnetting Comparison

| CIDR | Subnet Mask | Total IPs | Usable Hosts |
|---|---|---|---|
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /28 | 255.255.255.240 | 16 | 14 |

## Practical Evidence

### IPv4 Configuration

![IPv4 Configuration](screenshots/01-ipv4-configuration.png)

### Subnetting Calculations

![Subnetting Calculations](screenshots/02-subnetting-calculations.png)

## Key Takeaways

- IPv4 addresses consist of 32 bits.
- Subnet masks separate network bits from host bits.
- Increasing the CIDR prefix reduces the available host addresses.
- ipcalc helps verify manual subnetting calculations.
- Subnetting supports efficient IP allocation and network segmentation.

## Relevance to Cloud Security

These concepts provide a foundation for Azure Virtual Networks, subnets, routing, network security groups and network segmentation.

## Next Steps


- MAC addresses and ARP
- Network traffic analysis
- Practical subnetting and troubleshooting
