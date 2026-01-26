# Challenge Overview
This challenge presented a “secure login portal” that validated the password entirely using client-side JavaScript.

# Discovery
By viewing the page source, I found a JavaScript verify() function that checked the password using multiple substring() comparisons. The password was divided into fixed-length chunks, controlled by the variable split = 4.

# Analysis
Each if statement validated a specific 4-character portion of the password at a known index. Since the checks were hardcoded in JavaScript, the expected password could be reconstructed directly from the source without guessing or brute-forcing.

The required substrings were:
```
pico

CTF{

no_c

lien

ts_p

lz_2

eb02

b45}
```
# Exploitation
Concatenating these substrings in order produced the full password, which is also the flag.

# Flag
```
picoCTF{no_clients_plz_2eb02b45}
```
# Conclusion
The vulnerability was a client-side authentication check. Because the password validation logic was fully implemented in JavaScript, the correct password could be extracted by simply inspecting and reversing the code. Authentication logic must always be enforced server-side to be secure.