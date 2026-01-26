# Overview
This challenge focused on analyzing client-side cookies to uncover hidden information.

# Discovery
Using the browser’s Developer Tools, I inspected the cookies set by the website. One of the cookie values appeared encoded rather than readable and looked like Base64 data:
```
cGljb0NURntjMDBrMWVfbTBuc3Rlcl9sMHZlc19jMDBraWVzX0E2RkEwN0Q4fQ==
```

(The %3D%3D indicated URL-encoded padding characters.)

# Analysis
After URL-decoding the value, it was clear that the string was Base64-encoded. Decoding it revealed a string in the picoCTF flag format.

# Decoding
Base64 decoding the cookie value produced:
```
picoCTF{c00k1e_m0nster_l0ves_c00kies_A6FA07D8}

```
# Result
The flag was successfully extracted from the cookie.

# Conclusion
This challenge demonstrates that sensitive information stored in cookies—even if encoded—can be easily recovered by inspecting and decoding client-side data. Encoding alone does not provide security.