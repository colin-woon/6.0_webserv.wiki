# Our Webserv Implementation

- cookies are tiny text files, for our implementation, its a random generated cryptographic session ID *(super secure, takes a quantum computer to break)*
- by default, http is `stateless`, cookies is made to make it `stateful`
- Types of cookies
  - `First-party` - necessary cookies for website functionality *(eg: remembering login, preferences)*
  - `Third-party` - usually advertiser cookies used to track your data, providing you highly specific ads

- server will respond with a `Set-Cookie` header first for the user first-time, there are some parameters that can be set for security purposes
```
Set-Cookie: sessionID=xyz123abc; Max-Age=3600; Path=/; HttpOnly; Secure; SameSite=Lax
```
| Parameter      | What It Does (The Vibe)                                      | Why It's **Essential**                                                                                                                                                                                                                                                                           |
| :------------- | :----------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`HttpOnly`** | **Blocks JavaScript access.**                                | Prevents **Cross-Site Scripting (XSS)** attacks. When the script runs, it tries to access `document.cookie`. Because the cookie was set with `HttpOnly`, this property returns an empty string to the script. The script can't see the crucial session token, so the session cannot be hijacked. |
| **`Secure`**   | **Only sends the cookie over HTTPS.**                        | Prevents **Man-in-the-Middle (MITM)** attacks. The cookie will *not* be sent over an unencrypted HTTP connection, keeping it safe during transit.                                                                                                                                                |
| **`SameSite`** | **Controls when the cookie is sent in cross-site requests.** | Prevents **Cross-Site Request Forgery (CSRF)** attacks. It has three main settings:                                                                                                                                                                                                              |
|                | - `Strict`                                                   | Only sends the cookie if the request originated from the exact same site. Most restrictive.                                                                                                                                                                                                      |
|                | - `Lax` (Default)                                            | Sends the cookie when the user navigates to the site via a link (top-level navigation), but not for embedded resources (like images or iframes). Good balance of security and usability.                                                                                                         |
|                | - `None`                                                     | Sends the cookie with all cross-site requests. **Requires `Secure`** to be set. This is typically only needed for genuine cross-site services like third-party analytics or embedded social widgets.                                                                                             |
- So the first level of defense is using `HttpOnly`, where it disable the attackers ability to access the cookie through javascript
- Next is `Secure`, where say if a webserver is already running, and you do like a curl to the server or a localhost that sends a request to the server, then `Secure` can ensure its only through https
- But say if the attacker already has an https website, and they try to embed another script so when the user loads the attackers website, it runs the script to the webserver url, which the browser stores the cookies based on it, and will send its cookies whenever it detects a request ot that url, so we need to use `SameSite` `Lax/Strict`
- client will take its value, and on every new request, will pass back the `Cookie` header as the same value, there can be multiple cookies
```
Cookie: sessionid=asd123; sessionid=fasdas123
```
