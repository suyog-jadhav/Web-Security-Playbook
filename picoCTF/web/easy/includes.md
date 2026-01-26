# Overview
The challenge required inspecting all client-side resources loaded by a webpage, not just the main HTML file.

# Discovery
Using the browser’s Inspect / Developer Tools, I examined the page source and noticed that it loaded external files such as style.css and script.js. Upon opening these files, I found suspicious comments embedded in both.

# Analysis
In style.css, a comment contained the first part of the flag:

picoCTF{1nclu51v17y_1of2_


In script.js, another comment contained the second part:

f7w_2of2_b8f4b022}


Although these comments were not rendered on the webpage, they were still sent to the browser and accessible through the source files.

# Exploitation
By combining the two parts found in the separate files, the complete flag was reconstructed.

# Flag
```
picoCTF{1nclu51v17y_1of2_f7w_2of2_b8f4b022}
```
# Conclusion
This challenge demonstrates that sensitive data hidden in comments across multiple client-side files can still be easily discovered. Inspecting all linked resources is essential during web security analysis.