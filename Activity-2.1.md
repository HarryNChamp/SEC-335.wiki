Key scripts used:

![image](https://github.com/HarryNChamp/SEC-335/assets/112408779/8880b70d-4010-44b1-acc5-d4571710f97d)

(pings ip range and appends it to sweep.txt)

nmap -sn 10.0.5.2-50 | grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}' > sweep3.txt (runs nmap -sn on ip range)

Reflections:

I don't think I had many problems with this lab, I did however, have one part where I needed help. For the nmap -sn script, I had originally used "nmap -sn 10.0.5.2-50 | awk '/Up$/ {print $2}' > sweep3.txt" but had no luck getting it to write to the file. However when I switched to grep and used a regex pattern, it worked.





