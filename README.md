# Security Assessment - Recon, Scanning and Vulnerability Analysis
Target: Metasploitable 2 (192.168.56.101), VirtualBox Host-Only network.
Tools were run from Ubuntu on WSL2. nmap.org was used for passive reconnaissance only.

- Final_Report.pdf : report
- Screenshots/ : S1 to S6
- Scan_Outputs/ : saved tool outputs. Dates shown for saved files are file modification times.

Note on host discovery: the default 'nmap -sn' from WSL reported 70 hosts, while ICMP
discovery (-PE) showed only .100 and .101. Both outputs are kept in 03.
