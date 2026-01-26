# Description
The challenge involved accessing a restricted web portal belonging to a known user (ctf-player@picoctf.org) without knowing the password. Since brute-force attempts were ineffective, the challenge hinted at a hidden or unintended access method.

# Discovery
By inspecting the page source code, I found a developer comment containing an encoded message. The encoding was identified as ROT13. Decoding it revealed a hidden instruction related to access control.

# Exploitation
The decoded message indicated the use of a custom HTTP header. By adding the header x-dev-access: yes to the request, the application granted access to the restricted portal without requiring authentication.

# Result
Once access was granted, the protected content was revealed and the flag was displayed in the expected picoCTF{...} format.
```
picoCTF{brut4_f0rc4_3e21b3a3}
```

# Conclusion
The vulnerability was caused by a hidden backdoor implemented via an HTTP header, exposed through commented source code. This allowed authentication bypass through security-by-obscurity.
