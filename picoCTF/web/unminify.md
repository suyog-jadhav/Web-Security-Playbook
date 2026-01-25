# Overview
The challenge involved analyzing a heavily squished (minified) webpage where the flag was not visible when rendered normally in the browser.

# Discovery
Using View Page Source, I inspected the raw HTML instead of relying on what was visually displayed. While scrolling through the minified code, I noticed an empty <p> tag that contained an unusual class attribute.

# Analysis
The tag appeared as:

<p class="picoCTF{pr3tty_c0d3_b99eb82e}"></p>


Since HTML class attributes are not rendered as visible text and the <p> tag had no inner content, the flag was sent to the browser but hidden from view.

# This behavior was hinted at by a visible line on the page stating that the browser had successfully received the flag.

# Result
The flag was embedded directly inside the HTML source code rather than being displayed on the page.

# Flag
```
picoCTF{pr3tty_c0d3_b99eb82e}
```
# Conclusion
Nothing was wrong with the HTML itself; the challenge relied on hiding the flag inside an HTML attribute. Viewing the page source revealed the flag, demonstrating the importance of inspecting client-side code rather than relying solely on rendered output.