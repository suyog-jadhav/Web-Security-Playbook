# Challenge Overview
This challenge was a web scavenger hunt where different parts of the flag were hidden across multiple locations on the web server. Each hint guided the search to a new place, requiring inspection of HTML, CSS, robots.txt, and server-specific files.

# Step 1: Inspecting the HTML Source
By viewing the page source, I found an HTML comment containing the first part of the flag:
```
picoCTF{t

```
This confirmed that the flag was being split and hidden in multiple places.

# Step 2: Checking the CSS File
The page loaded an external CSS file. Inspecting the CSS source revealed another comment that contained part 2 of the flag:
```
h4ts_4_l0
```

This showed that non-HTML resources could also contain flag fragments.

# Step 3: Examining robots.txt
Visiting the /robots.txt file revealed additional comments and a disallowed path. Inside the file, I found part 3 of the flag:
```
t_0f_pl4c
```

This reinforced that robots.txt is often used in CTFs to hide clues rather than restrict access.

# Step 4: macOS Hint and Hidden Files
A hint referencing macOS (“I love making websites on my Mac”) suggested checking for macOS-specific files. Accessing the .DS_Store file revealed part 4 of the flag:
```
3s_2_lO0k
```

This demonstrated how leftover development artifacts can leak sensitive information.

# Step 5: Apache Server Hint
Another hint suggested the server was running Apache. Checking common Apache-related files led to the discovery of the final part of the flag:
```
_9588550}

```
# Flag Reconstruction
Combining all parts in order produced the complete flag:
```
picoCTF{th4ts_4_l0t_0f_pl4c3s_2_lO0k_9588550}
```

# Conclusion
This challenge highlighted the importance of thoroughly inspecting all client-accessible resources, including HTML comments, CSS files, robots.txt, and hidden system files. It demonstrates how misconfigured or leftover files on a web server can unintentionally expose sensitive information.