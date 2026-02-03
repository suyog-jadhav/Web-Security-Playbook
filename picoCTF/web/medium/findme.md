# picoCTF Web Exploitation – findme
Challenge Overview

Category: Web Exploitation
Difficulty: Medium

The challenge provides a login page and some credentials:

username: test
password: test!

# Step 1: Login and Observe Behavior

After logging in using the given credentials, the application redirects to another page with a search box saying “Search for flags”.

Trying common things like:

View Source

SQL Injection

XSS payloads

❌ None of them work.

So instead of guessing inputs, we observe traffic.

# Step 2: Inspect Requests Using Burp Suite

Open Burp Suite and check the Proxy → HTTP history after login.

You’ll notice something interesting:

Redirect Requests
/login
→ /next-page/id=cGljb0NURntwcm94aWVzX2Fs
→ /next-page/id=bF90aGVfd2F5X2QxYzBiMTEyfQ==


The id parameter changes across redirects.

# Step 3: Identify Encoding

The values in the id parameter look like Base64.

Example:

cGljb0NURntwcm94aWVzX2Fs


Decode it using:

Burp Decoder

CyberChef

base64 command line

# Step 4: Decode the Values

Decoded parts reveal fragments of the flag.

Combining the decoded values gives the full flag:

picoCTF{proxies_all_the_way_d1c0b112}

# Final Flag
```
picoCTF{proxies_all_the_way_d1c0b112}
```
# Key Takeaway

🔑 Always inspect redirects and hidden parameters.
Flags are often leaked through:

URL parameters

Redirect chains

Encoded values (Base64, hex, etc.)

Burp Proxy History is your best friend in web challenges.