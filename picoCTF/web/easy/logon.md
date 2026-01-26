# Challenge Overview
This challenge involved accessing a protected /flag endpoint that was intended to be available only to authenticated admin users.

# Initial Observation
Intercepting the request to /flag showed that access control relied entirely on client-side cookies. The server was using cookies named username, password, and admin to determine user privileges.

# Discovery
By default, normal users could not access the /flag endpoint. However, inspecting the request revealed that the application trusted the value of the admin cookie without proper server-side verification.

# Exploitation
I modified the request cookies and set the admin flag manually:
```
Cookie: username=123; password=123; admin=True
```

After sending the request with admin=True, the server granted access to the /flag endpoint and returned the flag in the response body.

# Result
The flag revealed was:
```
picoCTF{th3_c0nsp1r4cy_l1v3s_4d184b0d}
```

# Conclusion
The vulnerability was caused by trusting client-controlled cookies to enforce authorization. Since cookies can be freely modified by the client, this resulted in an authentication and authorization bypass.

# Key Takeaway
Authorization decisions must always be enforced server-side. Client-side values such as cookies should never be trusted to determine admin privileges.