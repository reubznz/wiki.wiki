## Starlink Laptop Bridge

1. Set up Starlink in store
2. Disconnect iNET from primary firewall
> Network team to provide port number
3. If HA pair, remove power to secondary firewall
> Network team to advise
4. Patch laptop into this port
5. Log into laptop as local admin
> Password retrieved from LAPS
6. Disable sleep
7. Enable Internet Connection Sharing
* 

a. Start > Run > gpedit.msc

b. Navigate to Computer Configuration/Administrative Templates/Network/Network Connections
c. Disable the following policies:
i. Prohibit installation and configuration of Network Bridge on your DNS domain network
ii. Prohibit use of Internet Connection Firewall on your DNS domain network
iii. Prohibit use of Internet Connection Sharing on your DNS domain network
iv. Require domain users to elevate when setting a network’s location
d. Start > Run > regedit
e. Locate Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\Network Connections
i. If this key doesn’t exist, it may be disabled by means other than group policy.
f. Add/update a registry DWORD entry for the following, and set it to 1;
i. NC_PersonalFirewallConfig
ii. NC_ShowSharedAccessUI

