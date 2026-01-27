# Challenge Type: Web Exploitation (SSTI)


# Overview
The application reflected user input into a server-side template. Although the developer attempted to sanitize input by blacklisting “dangerous” characters, the input was still evaluated by the template engine.

# Vulnerability
The backend used Flask with Jinja2 and rendered user input directly as a template. Character blacklisting was applied, but template logic was still executable, resulting in a filtered Server-Side Template Injection (SSTI) vulnerability.

# Exploitation

SSTI was confirmed using {{7*7}}.

Direct object introspection (__class__) was blocked, but filters could be bypassed.

Using Jinja2’s attr() filter and hex-encoded dunder names (\x5f\x5f), I accessed Python builtins and imported the os module.

This allowed execution of system commands via os.popen().

# Flag Retrieval
After gaining command execution, I enumerated the filesystem and found the flag stored at:

/challenge/flag


Reading this file revealed the flag.
# Flag
```
picoCTF{sst1_f1lt3r_byp4ss_afa6aa72}
```
# Conclusion
Blacklisting characters is ineffective against SSTI. Even with filters in place, template logic can be abused to achieve code execution and data disclosure. Proper mitigation requires never rendering untrusted input as a template.

https://github.com/swisskyrepo/PayloadsAllTheThings/blob/master/Server%20Side%20Template%20Injection/Python.md#jinja2---basic-injection