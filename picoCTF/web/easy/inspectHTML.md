# Overview
This challenge required inspecting the HTML source of a webpage to find hidden information.

# Discovery
Using the browser’s Inspect / View Source feature, I examined the HTML code instead of relying on the rendered page. While reviewing the source, I noticed a comment that contained a string in the picoCTF flag format.

# Exploitation
HTML comments are not displayed on the webpage but are still sent to the browser. By reading through the comments in the source code, the hidden flag was revealed.

# Result
The flag found in the HTML comment was:
```
picoCTF{1n5p3t0r_0f_h7ml_1fd8425b}
```
# Conclusion
The challenge demonstrates that sensitive information hidden in client-side HTML comments can still be easily accessed. Inspecting page source is a fundamental step in web security challenges.