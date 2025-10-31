# Our Webserv Implementation
1. **Static File Serving (Traditional Web)**
- Have to ensure `Content-Type` is dynamic, check file extension and set accordingly so the client can render properly

2. **File List API (Modern JSON)**
- json only stores the hashed filename and the original file name
- the index.html stores the hashed filename to be used when deletion, there is another filename with the hashed filename as key, that stores all file metadata information
- this function is made to fetch file details to render the file entries
```
Example:
{
	"sessionId":"23dfb4c058e3e161c2d5ad8cadd36ab4",
	"files": [
		{
			"hash":"87e5796fc2165b76.pdf",
			"original_filename":"Confirmation_slip_24795393.pdf"
		},
		{
			"hash":"bdc663a2e5044e51.pdf",
			"original_filename":"Swim Champ Cup 2025 Event Categories (1).pdf"
		}
			]
}
```

3. **Authenticated File Download (Secure Resource)**
- Must open the file in `ifstream`, in `binary` mode, so no byte to text formatting happens (eg: converting CRLF to a normal line terminator `\n`)
- use stringstream as buffer, and use `rdbuf()` to access the `std::streambuf` object inside the `std::ifstream` as a pointer
- then use overloaded `<<` operator to copy entire raw bytes from the `std::streambuf` pointer to the file EOF without any formatting
- `Content-Disposition` **response** header must be set to `attachment` to trigger a client download
- Another option is `inline` then view on browser, but unable to do because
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
