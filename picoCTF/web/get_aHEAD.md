# Challenge Overview
This challenge tested understanding of HTTP request methods and how servers may respond differently based on the method used.

# Discovery
While interacting with the web application, I noticed that normal GET requests did not reveal any useful information or the flag. The challenge hint suggested looking at the request handling more closely rather than the page content itself.

# Exploitation
Instead of using a GET request, I sent a HEAD request to the same endpoint. A HEAD request retrieves only the HTTP headers without the response body.

When the request method was changed to HEAD, the server responded with additional information in the headers that was not visible during a standard GET request. The flag was exposed directly in the response headers.

This demonstrated that the server handled request methods inconsistently and leaked sensitive data when processing HEAD requests.

# Result
The flag obtained from the response was:
```
picoCTF{r3j3ct_th3_du4l1ty_8b13f07}
```
# Conclusion
The vulnerability was caused by improper handling of different HTTP methods. Sensitive information should never be exposed through headers or alternate request methods. This challenge highlights the importance of testing all HTTP verbs during web security assessments.