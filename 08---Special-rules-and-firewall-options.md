# Special rules
The rules that compose a firewall's policy are stored in the database table `policy_r`. This table has an integer field with the name `special` that is used for policy rules with a special role.

These are the available special rules and the code assigned to each one:
- 1 : Stateful firewall. 
- 2 : Catch all.
- 3 : Docker compatibility.
- 4 : CrowdSec compatibility.
- 5 : Fail2Ban compatibility.
- 6 : Hook script.

# Firewall options
Some os these special rules are created/removed by means of the `options` field of the `firewall` table, used for store firewall's information. This `options` field is a 16 bits flags map for enable/disable firewall options.

Here you can see the meaning of each bit:
- 0x0001 : If enabled then the firewall is a stateful one, if not it is stateless.
- 0x0002 : IPv4 packet forwarding.
- 0x0004 : UPv6 packet forwarding.
- 0x0008 : Enables debugging of firewall script (runs it with `bash -x`).
- 0x0010 : Enables logging in all policy rules.
- 0x0020 : Docker compatibility.
- 0x0040 : CrowdSec compatibility.
- 0x0080 : Fail2Ban compatibility.
- 0x0100 : 
- 0x0200 : 
- 0x0400 : 
- 0x0800 : 
  
The empty ones are free for future use.

The last four bits are used as a compiler code, that allows us to have until 2^4=16 compilers. At this moment we have these ones:
- 0 : IPTables compiler.
- 1 : NFTables compiler.

When by means of FWCloud-UI we enable, for example, the stateful firewall option, in the API call for modify firewall the special stateful rule while be created. The same happens with the Docker, CrowdSec and Fail2Ban compatibility options. 

The compiler will generate special compilation for each one of these special rules.
