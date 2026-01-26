# Challenge Overview
This challenge required inspecting the robots.txt file to find hidden or disallowed paths on the web server.

# Discovery
Navigating to /robots.txt revealed the following entry:
```
User-agent: *
Disallow: /cc6b1.html

```
In picoCTF challenges, disallowed paths often indicate locations that are intentionally hidden but still accessible.

# Exploitation
I manually navigated to the disallowed path:
```
/cc6b1.html
```

The page was publicly accessible and directly displayed the flag.

# Result
The flag obtained was:
```
picoCTF{ca1cu1at1ng_Mach1n3s_cc6b1}
```
# Conclusion
This challenge demonstrates that robots.txt does not enforce security—it only provides guidance for web crawlers. Sensitive files listed there can still be accessed directly if proper access controls are not implemented.