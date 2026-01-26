# Challenge Name: Cookies


# Overview
This challenge focused on understanding how client-side cookies can influence server-side logic. The goal was to identify the correct cookie value that would trigger the application to reveal the flag.

# Initial Observation
The website provides a cookie search feature with a default value of snickerdoodle. Submitting this value resulted in a response stating that the cookie was “not very special.” After submission, the URL changed to /check, indicating further server-side processing.

# Traffic Analysis
Using Burp Suite to intercept the HTTP request revealed that the application uses a cookie named name:

Cookie: name=-1


This cookie appeared to control the application’s behavior, making it a prime target for manipulation.

# Manual Testing
Changing the cookie value from -1 to 0 resulted in a similar response, suggesting that the server was processing numeric cookie values. Incrementing the value manually showed consistent behavior, indicating that the flag was likely hidden behind a specific numeric value.

# Automation with Burp Intruder
Since manually testing each value would be inefficient, the request was sent to Burp Intruder.
The cookie value was marked as a payload position:

Cookie: name=§0§


A payload list containing numbers from 0 to 50 was generated and loaded into Intruder.

# Attack Execution
Burp Intruder sequentially tested each cookie value and recorded the responses. While most responses had a similar length, one response stood out due to a significantly different (shorter) length.

# Flag Discovery
Inspecting the response corresponding to that anomalous cookie value revealed the flag embedded in the HTML:
```
picoCTF{3v3ry1_l0v3s_c00k135_a4dadb49}

```
# Conclusion
The vulnerability stemmed from trusting a client-controlled cookie to determine application behavior. By automating cookie value manipulation with Burp Intruder and identifying anomalous responses, the correct value was discovered and the flag extracted.

# Key Takeaway
Client-side state (such as cookies) should never be trusted for sensitive logic. Automated testing tools like Burp Intruder are highly effective for discovering logic flaws in web applications.