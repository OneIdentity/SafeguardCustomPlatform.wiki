The following table list the various scripting commands with a short description and an example usage. 

Click on a command name to show full details of the command and its parameters. 

A command parameter can be of a fixed type (e.g. string, boolean) or of type 'Value'. A 'Value' can contain a variable, and the actual type will depend on the type of the variable. If the actual type does not match the expected resolved type defined for the parameter, then an error will occur. For more details about resolving variables see [Variable Reference](https://github.com/OneIdentity/SafeguardCustomPlatform/wiki/Variables)        

Command | Description
--------- | -------------------
[BaseAddress](BaseAddress) | Set the base address for future HTTP requests
[ClearCookie](ClearCookie) | Clear a cookie from the cookie storage to eliminate it from future requests
[Comment](Comment) | A comment placeholder in the script.
[ComparePasswordHash](ComparePasswordHash) | Compare a password hash obtained from a remote system with a hash generated from a password locally.
[Condition](Condition) | Runs logic based on evaluation of an expression.
[Connect](Connect) | Connect to a remote host.
[Disconnect](Disconnect) | Disconnect from a remote host.
[DiscoverSshHostKey](DiscoverSshHostKey) | Gets the host key of a remote host.
[CryptMd5](https://github.com/OneIdentity/SafeguardCustomPlatform/wiki/CryptMd5) | MD5 encrypt a string
[Eval](Eval) | Evaluate/Execute an in-line expression.
[ExecuteCommand](ExecuteCommand) | Execute a command on the remote host
[ExtractFormData](ExtractFormData) | Extract form inputs from an HTML page
[ExtractJsonObject](ExtractJsonObject) | Convert a JSON text string into a JSON object
[For](For) | Create a for loop.
[ForEach](ForEach) | Executes a block of commands on each element in a collection of items.
[Function](Function) | Execute a function. 
[GetCookie](GetCookie) | Get the value of a cookie
[GetFormValue](GetFormValue) | Get the value of a form input from a form object
[Headers](Headers) | Add or edit HTTP request headers
[HttpAuth](HttpAuth) | Define the authentication method to use with an HTTP request
[Log](Log) | Write a message to the operation debug log.
[NewHttpRequest](NewHttpRequest) | Create a new HTTP request object.
[Receive](Receive) | Receive data via SSH or TN3270 from a remote host.
[Request](Request) | Issue an HTTP request.
[Return](Return) | The value to return from a function or operation. 
[Send](Send) | Send data via SSH or TN3270 to a remote host. 
[SetCookie](SetCookie) | Add or update a cookie
[SetItem](SetItem) | Create or update a variable and its value.
[SetFormValue](SetFormValue) | Set the value of a form input
[Split](Split) | Splits the string contents of a variable or a string into substrings based on the delimiter characters supplied. 
[Status](Status) | Publish a progress status message via the framework. 
[Switch](Switch) | This switch statement allows the contents of a variable to be tested for a match against a list of values. Each value is called a case and the variable being switched on is checked for each case. If defined, the DefaultCase is executed if no match is found.
[Throw](Throw) | The throw command logs the associated message and bubbles execution up to a try catch finally block. If the exception is not handled within the script, the code invoking the operation handles it and the operation is considered to have failed. 
[Try](Try) | A try block is used to encapsulate commands. If any command throws within that try block, it will be handled by the corresponding catch. The finally block allows contained commands to execute regardless of any throws in the try block. 
[UrlDecode](UrlDecode) | Convert a URL-encoded string into a decoded string
[UrlEncode](UrlEncode) | Convert a text string into a URL-encoded string
[Wait](Wait) | Pause execution of the script for the indicated number of seconds. 
[WriteDiscoveredAccount](WriteDiscoveredAccount) | A mechanism for the script to return account discovery information to the client. 
[WriteResponseObject](WriteResponseObject) | A mechanism for the script to return arbitrary data to the client. 
[WriteDiscoveredService](https://github.com/OneIdentity/SafeguardCustomPlatform/wiki/WriteDiscoveredService)|A mechanism for the script to return service discovery information to the client. 
[WriteDiscoveredSshKey](https://github.com/OneIdentity/SafeguardCustomPlatform/wiki/WriteDiscoveredSshKey) | A mechanism for the script to return discovered authorized key information to the client.