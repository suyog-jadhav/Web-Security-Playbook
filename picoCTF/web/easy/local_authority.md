# Overview
This challenge involved bypassing a login mechanism implemented entirely in client-side JavaScript.

# Discovery
By viewing the page source, I observed that the authentication logic was handled in JavaScript rather than on the server. The username and password were hardcoded, and the decision to grant access was made in the browser.

Additionally, a hidden form targeting admin.php was present, along with a predefined hash value that was automatically submitted upon a successful login.

# Exploitation
Since client-side JavaScript can be modified or bypassed, I skipped the login logic entirely. By directly submitting the hidden form (either through the browser console or by crafting a request with the correct hash value), I was able to access the admin page without valid credentials.

# Result
The admin page revealed the flag:
```
picoCTF{j5_15_7r4n5p4r3n7_b0c2c9cb}
```
# Conclusion
The vulnerability was a client-side authentication bypass. Sensitive logic and credentials were exposed in JavaScript, allowing direct access to protected functionality. This demonstrates why authentication must always be enforced server-side.