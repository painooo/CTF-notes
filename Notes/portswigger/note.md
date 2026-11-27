# Notes
- WebSockets
    - Initiated over HTTP and provide long-term connections w/ async communication in both directions
    - Used for all kinds of purpose (any web security vuln can arise in websockets)
    - Burpsuite can intercept & modify WS messages, replay & generate new WS messages, or manipulate connections
        - Intercept & modify:
            1. Go to Burpsuite "Proxy" tab
            2. Enable intercept
            3. Intercepted WS messages will be displayed for viewing or modifications
        - Replay & generate:
            1. Send intercepted message to "Repeater" tab
            2. Message can be modified and replayed
        - Manipulate connections:
            1. Send intercepted message to "Repeater" tab
            2. Click on pencil icon next to URL
                - Opens a wizard allowing user to attach to existing connection, clone a connection, or reconnect a connection
                - If picked clone:
                    - Wizard will dispay details about the WS handshake request
                    - Click connect to proceed with the configured details and establish a connection
    - Exploiting WS through manipulating message
        - Ex) Lab: Manipulating WebSocket messages to exploit vulnerabilities
            1. Head to /chat
            2. Capture the message sent (a WS request)
            3. Replace data in message with `<img src=x onerror=alert(1)>`
            4. Send the message
    - Exploiting WS through tampering with handshake headers
        - No example -- simply tamper/add headers
    - Cross-site WebSocket (CSRF vuln within WS handshake)
        - An attacker can establish a websocket connection w/ their own domain then send arbitrary messages w/ response
        - Successful execution will often result in impersonation as a user or ability to retrieve sensitive information
        - > `Sec-WebSocket-Key` header is used to prevent caching errors from proxies. Typically contains a random value
        - First step is always to review handshakes & determine if the vulnerability exists (ie. look for handshake messages reliant solely on HTTP cookies for session handling)
    - Securing:
        - Use `wss://` (WebSocket over TLS)
        - Hardcode WebSocket endpoints & don't incorporate user-controllable data
        - Protect handshake against CSRF
        - Treat data as untrusted from both directions
- SSRF (Server Side Request Forgery)
    - A vulnerability which allows the attacker to make the server send requests to unintended locations
        - Typically an attacker will use SSRF to connect to internal systems and leak sensitive information
    - Successful SSRF will result in unauthorized actions or access to data within an organization
        - Sometimes SSRF can also lead to RCE
        - These attacks may appear to originate from the vulnerable service
    - SSRF often attacks trust relationships (ie. SSRF attacks the lack of security between internal services because no one is expected to get there)
    - Bypassing blacklist-based filter:
        - Use alternative IP representation of `127.0.0.1` like `2130706433`, `017700000001`, or `127.1`
        - Register own domain which resolves to `127.0.0.1`
        - Provide a controlled URL
        - Switching from http to https *may* bypass some filters
    - Bypassing whitelist-based filter:
        - Embedding credentials within the URL: `http://expected-host:pass@evil-host/` (expected-host is now treated as a username)
        - Using `#` to create a URL fragment: `http://evil-host#expected-host`
        - Leveraging DNS naming hierarchy to input a FQDN: `http://expected-host.evil-host.com`
    - Bypass via open redirect -> Basically on the vulnable application you can openly specify a redirect location which'll bypass checks by the application we want to attack
    - Blind SSRF:
        - Less impactful because it's more difficult than normal SSRF
        - Most reliable way to detect is via out-of-band techniques to trigger a request to an external service
    - Certain SSRF are harder to locate:
        - Partial URLs
        - Referer headers (analytical software will often track referer urls and may visit them)
- CSRF (Cross Site Request Forgery)
    - A vulnerability which makes the user perform an action on the attackers behalf (partially bypassing SOP)
    - Successful CSRF will cause the victim to perform unintended actions such as changing their email address, changing their password, deleting their account, etc
    - Works when..
        1. There is an action to induce as the victim (ie. An endpoint exists)
        2. Sessions relies solely on cookies
        3. There is no unpredictable parameters (Ex. An "Change Password" endpoint is not vulnerable if it requires the previous password from the user)
    - ```
        <form action="https://test.com/change-email" method="POST">
            <input value="test2@test.com" name="email" />
        </form>
        <script>document.forms[0].submit()</script>
        ```
    - Works by...
        1. Attacker page triggers an HTTP request (through redirction not fetch) to vulnerable service
        2. When the victim visits the page w/ sesion cookies the vulnerable service will process the request as if made by the victim 
    - Common defenses:
        1. CSRF Tokens -> unique, unpredictable values which is generated by the server; the user must have the correct CSRF token in order to perform any sensitive actions
        2. SameSite Cookies -> only requests originating from itself allows the cookie to be included in the request
        3. Referer-based validation -> verifying the request originated from itself
    - CSRF token validation flaws:
        - Servers may overlook certain methods (ie. The server may validate csrf for POST, but not for GET)
        - Servers may skip validating CSRF tokens because it doesn't exist
        - Servers may fail to connect CSRF tokens to certain sessions (get own CSRF token -> use in CSRF request)
            - Some servers do connect CSRF tokens to a cookie, but not the same as one for handling sessions (cookie used to identify current user)
            - Some servers don't even bother - CSRF token is simply duplicated for the check
    - Bypassing SameSite cookies:
        - The site referes to TLD+1 or the scheme+domain(1)+TLD
        - Orgin V. Site: origins talks about the entire URL while site is the TLD+1
        - > SameSite = Lax is currently default
        - Strict -> **no** cookies won't be sent cross-site
        - Lax -> cookies are sent cross-site if request is GET and resulted from user action
            - Even if GET isn't allowed on a route -- some frameworks allow overriding the method (so you can send a GET request within the browser, but override it as a POST within the framework)
        - None -> ocokies are sent cross-site
            - Typically when SameSite=None the browser will also add Secure (makes sure cookie is only sent over HTTPS)
    - Bypassing Referer header: 
        - Servers may simply skip validation because it's not there
            - `<meta name="referrer" content="never">` -> Causes the page to drop the referer header
        - Can easily be circumvented depending on implementation
- Prototype Pollution
    - A Javascript vulnerability which allows an attacker to add arbitrary properties to a global object prototypes that is possibly then inherited by children objects
    - > **Isn't exploitable by itself**, only if application handles the property in an unsafe way
    - Javascript objects are a collection of `key:value` pairs also known as "properties"
        - Objects can be accessed using either dot or bracket notation `object.key` or `object['key']`
        - Values may be functions/methods
        - An object *literal* is an object created with curly brace syntax explicitly stating their properties
        - > In Javascript nearly everything is an object
    - Javascript prototypes link objects together in some way/form
        - Javascript, by default, assigns new objects its own builtin prototypes
            - Ex) Strings ("") are automatically assigned `String.prototype`
            - Ex) Objects ({}) are automatically assigned `Object.prototype`
            - Ex) Arrays ([]) are automatically assigned `Array.prototype`
            - Ex) Nubmers (1) are automatically assigned `Number.prototype`
            - Note: Objects (all of ^) inherit all properties of their assigned prototype
        - > When referencing a property, Javascript engine looks at the object itself then its prototype
        - Each prototype has its own prototype until the top level which is `Object.prototype`, whose prototype is just `null`
            - Objects inherit properties all the way up the chain "prototype chain"
        - `__proto__` is a special property which allows access to its prototype
        - > It is possible to modify prototypes as any other object, though considered bad practice
            - This modification is then passed on to children objects through prototypal inheritance
    - This type of vulnerability typically arises when a function merges objects with user controlled properties with an existing object
    - "Prototype pollution source" - Any input which allows poisoning of prototype objects with arbitrary properties
        - URL - `?__proto__[object]=value`
        - `JSON.parse()` - `JSON.parse({"__proto__":{"object":"value"}})`
    - "Sink" - Javascript function/DOM element which allows arbitrary code execution
    - "Exploitable gadget" - Any property passed through the sink w/o proper filtering or sanitization
    - **Finding client-side protoype pollution gadgets** (I personally don't use this)
        - It is reccomended by Portswigger to use DOM Invader, but can still be done manually
        1. Sift through source code for properties used by the application or library it imports
        2. Debug the script/pause execution through devtools
        3. Enter this into the console & replace `YOUR-PROPERTY` with the property identified in step 1 

    ```
    Object.defineProperty(Object.prototype, 'YOUR-PROPERTY', {
        get() {
            console.trace();
            return 'polluted';
        }
    })
    ```
        4. Let the executation continue
        5. Look for stack trace in the console
        6. Follow the trace & identify whether the property is passed to a sink
        7. Repeat for any other possible properties
    - Prototype Pollution via constructor
        - > Every Javascript object also has a `constructor` property
            - References the function used to create the object
            - > Every function has a `prototype` property
                - References the prototype assigned
        - `.constructor.prototype` == `.__proto__`
    - **Server-Side** Prototype Pollution
        - Is more difficult to detect because of lack of source code, tools, and may be destructive to the web server
        - Note: `for ... in` iterates all of an object's enumerable properties, this includes inherited properties from the prototype chain
        - > Sometimes the polluted property may be reflected
        - > Other times use techniques like status code override, JSON spaces override, or Charset override
            - Status code override
                - Certain servers may issue generic HTTP status, but their body reports the actual error
                - We can attempt to pollute (depending on the framework) the `status` property to see if we're able to write properties 
                - Note: For Node choose a status code between 400-599 else it defaults to 500
                - Properties: `status`, `statusCode`
            - JSON spaces override
                - Certain frameworks allow the configuration of amount of JSON spaces used for indentation, many developers may leave this default
                - (Same as status code override - 1. override code 2. see if it works)
                - Properties `json spaces`
            - Charset override
                - Certain frameworks (specifically Express) either derive the encoding type to use from the request or defaults to UTF-8
                - If we were to send the server UTF-7 text then modify the encoding with prototype injection to where the UTF-7 text is readable (e.g UTF-7: `+AGYAbwBv-`, UTF-8: `foo`) then prototype pollution exists
            - > Central idea is simply look for other ways to reflect the prototype pollution in order the verify that it's working
    - **RCE** via Prototype Pollution
        - Node has many sinks, mainly in `child_process` module
            - `child_process.fork` takes an options object of which `execArgv` is a property that can be modified
            - `child_process.execSync` takes a string and executes it as a system command
        - If the environment variable `NODE_OPTIONS` (property in `env` object) is undefined one may possible be able to control the values
            - `--eval` is an option allowing arbitrary execution of Javascript code
    - **Prevention**
        1. Sanitize property keys
        2. Prevent changes to prototype objects
            - `Object.freeze(Object.prototype);`
        3. Prevent objects from inheriting properties
            - `let myObject = Object.create(null);`
        4. Use better alternatives (e.g `Map` or `Set`)
