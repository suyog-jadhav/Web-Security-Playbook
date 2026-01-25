# Overview
This challenge focused on using the browser’s Web Inspector to uncover hidden information within the website.

# Discovery
By opening the Web Inspector and navigating through the site files, I manually checked all available .html files loaded by the page. One of the HTML files contained an encoded string:

cGljb0NURnt3ZWJfc3VjYzNzc2Z1bGx5X2QzYzBkZWRfMDdiOTFjNzl9


# Analysis
The string format indicated Base64 encoding. Decoding it revealed the flag.

# Decoding
After Base64 decoding, the result was:
```
picoCTF{web_succ3ssfully_d3c0ded_07b91c79}
```

# Conclusion
The flag was hidden within the website’s HTML files and could be discovered by inspecting page resources and decoding an encoded string, highlighting the importance of examining client-side content using browser developer tools.