# Our Webserv Implementation
1. Static File Serving (Traditional Web)

2. File List API (Modern JSON)

3. Authenticated File Download (Secure Resource)
- Unable to do `inline` then view on browser because
  - Content-Disposition: inline is a browser-level header. If you fetch a file with **XHR/fetch**, the browser gives the response to **JavaScript (as a Blob/ArrayBuffer)**. The browser will not automatically "open inline" from JS just because the header said so.
  - If you want the file displayed after a fetch, your JavaScript must explicitly show it. Two common approaches:
  - **Blob + URL.createObjectURL**: convert the response to a Blob, make a temporary URL, set an `<img>` (or `<iframe>`) src to that URL.
  - **Direct navigation/link**: let the browser load the resource via a normal link/navigation (not fetch). That lets the browser honor Content-Disposition inline.
  - **Note**: an `<a download>` attribute forces a download and overrides Content-Disposition:inline.
Minimal example (display fetched image):

```js
fetch('/file.gif')
  .then(res => res.blob())
  .then(blob => {
    const url = URL.createObjectURL(blob);
    document.getElementById('img').src = url;
  });
```
