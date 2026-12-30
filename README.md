# Network Scanning & Reconnaissance with Nmap

Hands-on lab: scanning a Windows 10 VM from Kali Linux in an isolated,
authorised virtual environment (Nmap 7.99).

## What I practised
- Host discovery and port scanning (-sn, -p, -sT, -sS, -sU, -sA)
- Service and OS detection (-sV, -O, -A)
- NSE scripts, timing templates, saving output
- Fragmentation and decoys

## Key findings
- Full TCP scan found 8 open ports, including SSH (22) and SMB (445)
- SMB signing enabled but not required
- Results differed between the two scan days (cause not recorded)
- No exploitable vulnerability was confirmed

📄 [Full report](Nmap_Network_Scanning_Report.pdf)

> For educational use. Scan only systems you own or have permission to test.
