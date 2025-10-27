# MIME type (Multipurpose Internet Mail Extensions)

`type`/`subtype`

`type` (Category):
* `text` (e.g., plain text , HTML)
* `image` (e.g., JPEG, PNG)
* `audio` (e.g., MP3, WAV)
* `video` (e.g., MP4, MOV)
* `application` (e.g., PDFs, binary data, executable files, ZIP archives)

subtype (Specific Format): This is the specific format within that category.

Examples:
`text/html`
`image/jpeg`
`application/json`
`application/pdf`

## These are where Content-Types come from in the request headers from the client browser
`Content-Type: <MIME-TYPE>`

`application/octet-stream` is usually the default MIME-type, its raw, arbitrary binary data. Browsers default to downloading the file instead of rendering in window to prevent incorrect renders.


# Our Webserv Implementation

## LIMITED TO ONLY `multipart`/`form-data`
- for large video files and images, designed to handle the entire form submission—files and text fields
- there usually is a random generated boundary string
`Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWgGfPeSL6zM`
- seperates the file metadata/headers and its actual content

| Form Input Type | How it Appears in the Request Body | Number of Parts |
| :--- | :--- | :--- |
| **File Upload (e.g., `image.jpg`)** | A single part that contains its own mini-headers (`Content-Disposition` with `filename`, and `Content-Type`), followed by the raw binary data. | 1 Part |
| **Text Field (e.g., `username`)** | A single part that contains a mini-header (`Content-Disposition` with `name`), followed by the text value. | 1 Part |
| **Hidden Field (e.g., `csrf_token`)** | A single part with its header and value. | 1 Part |

"Text Field (e.g., username)","A single part that contains a mini-header (Content-Disposition with name), followed by the text value.",1 Part
"Hidden Field (e.g., csrf_token)",A single part with its header and value.,1 Part


- all boundaries are prefixed with `--`, another `--` at the end marks the end of the body
```
Example:
------WebKitFormBoundary7MA4YWgGfPeSL6zM  <-- Starting boundary
Content-Disposition: form-data; name="username"

John Doe
------WebKitFormBoundary7MA4YWgGfPeSL6zM
Content-Disposition: form-data; name="email"
...

Gigachad
------WebKitFormBoundary7MA4YWgGfPeSL6zM  <-- Next boundary
Content-Disposition: form-data; name="profile_pic"; filename="selfie.jpg"
Content-Type: image/jpeg                <-- Crucial: This part gets its own MIME type!

... [Binary data of selfie.jpg] ...
------WebKitFormBoundary7MA4YWgGfPeSL6zM-- <-- Ending boundary (note the extra "--")
```
- `Content-Disposition` header is important, gives you information about the filename and content type when downloading, typically used by the browser to name your files when downloading, content type can be parsed from the server so it can load

