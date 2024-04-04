We can grab password hashes by taking them from the site we are trying to infiltrate. In this instance. they were stored in the directories of the server running the site. 

John the ripper:
John can automatically recognize the encryption format of common hashes. This saves time compared to manually identifying hash types. It functions by comparing a dictionary of common passwords with the hash being cracked. It’s effective for systems with weak passwords.

Hashcat:
Hashcat allows you to create custom rules for wordlists. You can define transformations, apply masks, and combine wordlists. Hashcat can use numerous hashing algorithms, which makes it super intuitive and flexible. 

