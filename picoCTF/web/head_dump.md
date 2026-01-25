# Overview
The challenge involved finding sensitive data exposed by a web application. Endpoint enumeration revealed an exposed heap dump containing the flag.

# Approach
Using hakrawler, I enumerated available endpoints and discovered /heapdump. Accessing this endpoint allowed downloading a Node.js heap snapshot file.

# Analysis
The heap dump was readable text, so I searched for the picoCTF flag pattern using grep.

# Extraction
Running:

grep -o "picoCTF{[^}]*}" heapdump-1769339057681.heapsnapshot


revealed the flag.

# Flag
```
picoCTF{Pat!3nt_15_Th3_K3y_12ee0b87}
```

# Conclusion
The flag was exposed due to an unsecured heap dump endpoint, demonstrating the risk of leaving debug artifacts accessible in production.