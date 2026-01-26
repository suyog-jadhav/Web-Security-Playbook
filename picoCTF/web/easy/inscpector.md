# Challenge Overview
This challenge required inspecting different client-side components of a webpage to reconstruct a flag split across multiple file types.

# Discovery
By viewing highlighting/inspecting the page source and linked resources, I found that different parts of the flag were hidden inside comments across HTML, CSS, and JavaScript files.

# Analysis

The HTML source contained a comment revealing the first part of the flag:
```
picoCTF{tru3_d3
```

The CSS file included a comment with the second part:
```
t3ct1ve_0r_ju5t

```
The JavaScript file contained a comment with the final part:
```
_lucky?302945a7}

```
Although these comments were not rendered on the webpage, they were still delivered to the browser and could be read by inspecting the source files.

# Flag Reconstruction
Combining the three parts in order produced the complete flag:
```
picoCTF{tru3_d3t3ct1ve_0r_ju5t_lucky?302945a7}

```
# Conclusion
This challenge highlights the importance of inspecting all client-side resources, not just visible page content. Sensitive information placed in comments within HTML, CSS, or JavaScript files can be easily discovered by anyone inspecting the source.