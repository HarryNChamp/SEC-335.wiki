In this lab, I cracked a few hashes using hashcat. I acquired these hashes through various ssh connections and the utilization of databases that were stored on the user. This lab had me go through a few different accounts to find the credentials needed to get to the point where I could log into root.

for example, one of the hashcat commands we ran looked something like this:
hashcat -m [hash algorithm] name.txt -w 4 -a 0 wordlist.txt
