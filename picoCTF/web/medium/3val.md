# Challenge Overview
Vulnerability: The application uses Python's eval() function to process user input from the calculator.

# Goal: Read the file at /flag.txt.

Constraints: A blacklist blocks keywords (like os, import, exec) and a regex filter blocks specific characters (like /, \) and file extensions (like .txt).

# Step 1: Reconnaissance & Analysis
The challenge provided hints indicating that eval() was being used but secured by:

Keyword Blacklist: You couldn't use standard RCE words like os, system, or cat.

Regex Filter: r'0x...|\.[A-Za-z0-9]{1,3}\b|[\\\/]|\.\.'

This blocked literal slashes (/) needed for the file path.

This blocked the dot (.) followed by an extension (like .txt).

# Step 2: Bypassing the Character Filters
Since we couldn't type /flag.txt directly, we had to generate the forbidden characters using Python code.

The Slash (/): We used chr(47).

The Dot (.): We used chr(46).

This allowed us to construct the path dynamically without triggering the regex.

# Step 3: Bypassing the Syntax Error
We initially tried concatenating strings using the + operator: chr(47) + 'flag' ...

However, the server returned an "invalid syntax" error. This happens because web forms often interpret the plus sign (+) as a space. The backend received chr(47) 'flag', which is invalid Python.

The Fix: We switched to using the .format() method, which joins strings without needing the + operator.

# Step 4: The Final Payload
We constructed a payload that uses the built-in open() function (which wasn't blacklisted) and .format() to build the path string.

```Python
open('{}{}{}{}'.format(chr(47), 'flag', chr(46), 'txt')).read()
Breakdown of execution:

chr(47) generates /.

chr(46) generates ..

.format() combines them into /flag.txt.

open('/flag.txt') opens the file handle.

.read() extracts the contents.
```
# Flag
```
picoCTF{D0nt_Use_Unsecure_f@nctionsba15f0f7}
```
Takeaway: Never use eval() on untrusted user input, as filters (blacklists/regex) are almost always bypassable using Python's dynamic features.