# Challenge Overview
The Pachinko challenge allowed users to submit NAND circuit parameters to a backend verifier.

# Vulnerability
The backend trusted user-supplied numeric values (input1, input2, output) without recomputing or validating them server-side.

# Exploitation
I intercepted the circuit submission request and sent it to Burp Intruder. Using a Sniper attack, I fuzzed each numeric field individually over a small range while keeping the other values constant.

# Detection
After the Intruder attack, I sorted responses by length and identified an anomalous response that differed from the rest.

# Result
Inspecting the anomalous response revealed the flag:
```
picoCTF{p4ch1nk0_f146_0n3_e947b9d7}
```

# Conclusion
This vulnerability was caused by trusting client-controlled parameters. Simple parameter fuzzing and response analysis were sufficient to trigger hidden backend logic and extract the flag.