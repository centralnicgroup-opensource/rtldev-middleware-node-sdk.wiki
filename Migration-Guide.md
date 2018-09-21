## 4.4.0 to 5.0.0

### Client Module

#### Instantiation

```javascript
var apiconnector = require('@hexonet/ispapi-apiconnector');
var apiclient = new apiconnector.Client();
```
change it to

```javascript
const apiconnector = require('@hexonet/ispapi-apiconnector');
const apiclient = new apiconnector.APIClient();
```

#### API Communication (session-based)

##### login
```javascript
const socketparameters = {
  entity: "1234", //OT&E system, use "54cd" for LIVE system
  login: "test.user", //your user id, here: the OT&E demo user
  pw: "test.passw0rd", //your user password
  //user: "...",//can be used to work with a subuser account - optional
  remoteaddr: "1.2.3.4:80" //optional: provide your remote ip address (use for ip filter)
};

apiclient.login(socketparameters, function(r, socketcfg) {
  // your logic
});
```

change it to

```javascript
// replacement for the entity property
// for "1234"/OTE system
apiclient.useOTESystem();
// for "54cd"/LIVE system - BY DEFAULT ACTIVE!!!
// apiclient.useLIVESystem();

//replacement for the login and pw properties
apiclient.setCredentials("test.user", "test.passw0rd");

// replacement for the user property
// apiclient.setUserView("subuser_uid");

// replacement for the remoteaddr property
apiclient.setRemoteIPAddress("1.2.3.4:80");

// perform login (+create a api session)
const r = await apiclient.login();
// your logic
```

You don't have to care any longer about reusing the returned `socketcfg` as this is now completely encapsulated and considered in the `APIClient` module itself.

##### Reusing existing Session

In a nodejs app you have to be able to reuse APIClient's session after login to not have to login again on next request. Up to now you could have done something like this

```javascript
//callback method of login method provides socketcfg
req.session.socketcfg = socketcfg;
```

that could be reused later on by

```javascript
const apiclient = new apiconnector.Client();
apiclient.request(command, req.session.socketcfg, cbSuccess, cbError, type);

```

This can now be done by

```javascript
apiclient.saveSession(req.session);
```
and later reusing it by

```javascript
const apiclient = new apiconnector.Client();
apiclient.reuseSession(req.session);
const r = await apiclient.request(command);
const typedresponse = (type === "list") ? r.getListHash() : r.getHash();
```

##### login using a role user
```javascript
const socketparameters = {
  // ...
  login: "test.user!testrole", // your user id and role user id separated by `!`
  pw: "test.passw0rd", // password set for the role user
  // ...
};

apiclient.login(socketparameters, function(r, socketcfg) {
  // your logic
});
```

change it to

```javascript
// when using a role user (directly available under user `uid`)
// apiclient.setRoleCredentials("<uid>", "<role user id>", "<role user password>")

// in case of the above example
apiclient.setRoleCredentials("test.user", "testrole", "test.passw0rd")
const r = await apiclient.login();
```

##### login using 2FA
```javascript
const socketparameters = {
  // ...
  otp: "12345678", // your 2FA / otp code
  // ...
};

apiclient.login(socketparameters, function(r, socketcfg) {
  // your logic
});
```

change it to

```javascript
const r = await apiclient.login("12345678");
// your logic here
```

##### specifying another API URL endpoint

```javascript
// check definition of `socketparameters` in previous example
apiclient.login(socketparameters, function(r, socketcfg) {
  // your logic
}, "https://anotherapi.com/mypath");
```

change it to

```javascript
// check definition of `socketparameters` in previous example
apiclient.setURL("https://anotherapi.com/mypath");
const r = await apiclient.login();// or .request(...)
// your logic here
```

##### specifying further parameters to StartSession

Possible parameters are documented [here](https://github.com/hexonet/hexonet-api-documentation/blob/master/API/USER/SESSION/STARTSESSION.md)

```javascript
// check definition of `socketparameters` in previous example
apiclient.login(socketparameters, function(r, socketcfg) {
  // your logic
}, "https://coreapi.1api.net/call/call.cgi", {
    TIMEOUT: 60
});
```

change it to

```javascript
// check replacements for `socketparameters` in previous examples
// providing otp code -> optional, use it for 2FA
const r = await apiclient.loginExtended({ TIMEOUT: 60 }, "<otp code>");
// your logic here
```

##### request
```javascript
// NOTE: socketcfg provided by the login method callback
var callbackSuccess = function(r) {
    //your logic
};
var callbackError = function(r) {
    //your logic
};

apiclient.request({
    COMMAND: "StatusUser"
}, socketcfg, callbackSuccess, callbackError);
```

change it to

```javascript
const r = apiclient.request({
    COMMAND: "StatusUser"
})
// your logic here. success case and error case logic covered
// in that single request and returned as Response object
// accordingly
```

##### logout

```javascript
apiclient.logout(socketcfg, function(r) {
    //your logic
});
```

change it to

```javascript
const r = await apiclient.logout();
// your logic here
```

#### API Communication (sessionless)

##### simple request
```javascript
var socketparameters =  {
    params: {
      entity: '1234',
      remoteaddr: '1.2.3.4:80',
      login: 'test.user',
      pw: 'test.passw0rd'
    }
  };
 
var callbackSuccess = function(r) {
    // your logic
};
var callbackError = function(r) {
    // your logic
};
 
apiclient.request({
  COMMAND: "StatusAccount"
}, socketparameters, cb, cb);
```

change it to

```javascript
// covering the previous example code
// read the session-based section for details about
// all socket parameter replacements
apiclient.setCredentials("test.user", "test.passw0rd");
apiclient.useOTESystem();
apiclient.setRemoteIPAddress("1.2.3.4:80")
const r = await apiclient.request({
  COMMAND: "StatusAccount"
});
// your logic here
```

##### request with activated 2FA
```javascript
var socketparameters =  {
    params: {
      // ...
      otp: '12345678' // your 2FA / opt code here
    }
  };
 
var callbackSuccess = function(r) {
    // your logic
};
var callbackError = function(r) {
    // your logic
};
 
apiclient.request({
  COMMAND: "StatusAccount"
}, socketparameters, cb, cb);
```

change it to

```javascript
// covering the previous example code
// read the session-based section for details about
// all socket parameter replacements
// ...

// set the otp code. this has to be done for EVERY request
// therefore we suggest to switch to session-based API communication
// if you are using 2FA or if you plan to use it
apiclient.setOTP("12345678")
const r = await apiclient.request({
  COMMAND: "StatusAccount"
});
// your logic here
```

#### Further Request specifics

##### request w/ specific response type
```javascript
apiclient.request(command, socketcfg, callbackSuccess, callbackError, "list");
apiclient.request(command, socketcfg, callbackSuccess, callbackError, "hash");
```

change it to

```javascript
const r = await apiclient.request(command);
console.dir(r.getPlain()); // for plain API response
console.dir(r.getHash());  // for hash format
console.dir(r.getListHash()); // for list format
```

### Incompatibility Notice

Methods `login`, `logout` and `request` are no longer resulting in a specific response format.
The whole Response Class Instance is forwarded as result.
So, to make your code compatible, consider this:

```javascript
const response = await apiclient.request(command);
const r = response.getHash(); // or response.getListHash()
console.log(r.CODE);
```

Even though that this would make things easier when migrating, you could think about rewriting your code in direction of  using methods of the response object directly e.g.

```javascript
const response = await apiclient.request(command);
console.log(r.getCode());
```

### Renamed Modules

* `Client` module is now named `APIClient`.

### Removed Modules

* We no longer inherit from EventEmitter anywhere!
* Request Module (now covered by module `APIClient`, in favor of npm package [`request`](https://www.npmjs.com/package/request))

### Replaced Modules

We replaced the following Modules, migration steps added:

#### defaultresponses.js

Just in case someone is using this against my expectations:

```javascript
var defaultresponses = require("@hexonet/ispapi-apiconnector").Response.responses;
var tpl404 = defaultresponses["404"];
//or any other template than 404
```

change it to

```javascript
//singleton class
const rtm = require("@hexonet/ispapi-apiconnector").ResponseTemplateManager.getInstance();
const tpl404 = rtm.getTemplate("404").getPlain();
```

### Moved / Renamed Methods

We do not provide a migration guide for the following methods as they were thought for internal use or simply because the method has just to be renamed in source code.

#### Moved Methods in Class Response
* parse(plain) -> ResponseParser.parse(plain) // internal use only
* serialize(hash) -> ResponseParser.serialize(hash) // internal use only
* getTemplates() ->  ResponseTemplateManager.getInstance().getTemplates()
* getTemplate(tplid) ->  ResponseTemplateManager.getInstance().getTemplate(tplid) 
* isTemplateMatch(tpl, tplid) -> ResponseTemplateManager.getInstance().isTemplateMatchHash(tpl, tplid); see also `isTemplateMatchPlain` method for comparing a plain response with an response template.

#### Renamed Methods in Class APIClient
* command_encode -> getPOSTData // now private!

##### Renamed Methods in Class Response
* as_string() -> getPlain()
* as_hash() -> getHash()
* as_list() -> getListHash
* code() -> getCode()
* description() -> getDescription()
* columns() -> getColumnKeys() // NOTE: no longer filtered!
* count() -> getRecordsCount()
* current() -> getCurrentRecord()
* first() -> getFirstRecordIndex()
* hasNext() -> hasNextPage()
* hasPrevious() -> hasPreviousPage()
* is_success() -> isSuccess()
* is_tmp_error() -> isTmpError()
* is_error() -> isError()
* last() -> getLastRecordIndex()
* limit() -> getRecordsLimitation()
* next() -> getNextRecord()
* nextpage() -> getNextPageNumber()
* page() -> getCurrentPageNumber()
* pages() -> getNumberOfPages()
* previous() -> getPreviousRecord()
* prevpage() -> getPreviousPageNumber()
* queuetime() -> getQueuetime()
* rewind() -> rewindRecordList()
* runtime() -> getRuntime()
* total() -> getRecordsTotalCount()

### Removed Methods / Attributes

We removed the below methods as they are superfluous when using the new release:
* Client.setMaxListeners (we no longer inherit from EventEmitter)
* Client.getDefaultOptions (in favor of [`request`](https://www.npmjs.com/package/request))
* Client.prototype.createConnection (in favor of [`request`](https://www.npmjs.com/package/request))
* Response.pagerRegexp (we no longer filter for it)
* Response.prototype.useColumns (we no longer filter for it)
* Response.prototype.get (consider .getHash() for a rewrite)
* Response.prototype.properties (consider .getHash() for a rewrite)
* Response.prototype.applyCustomChanges (follow the following guide to cover this through a wrapper class)

As the intention of applyCustomChanges was to provide a simple way to manipulate the Response in a custom way, we have to wrap the request method accordingly.
NOTE: This method was also thought for internal use only, let us know if migrating your specific case does not work with the snippet below.

```javascript
import { APIClient } from "@hexonet/apiconnector"
import { Response } from "@hexonet/apiconnector"

export class CustomAPIClient extends APIClient {
    public async request(cmd: any): Promise<Response> {
        const r = await super.request(cmd)
        let manipulatedplain = r.getPlain()
        manipulatedplain = manipulatedplain.replace(/(\r\n)+EOF\r\n$/, "\r\nEOF\r\n")
        // or change it however you want
        return new Response(manipulatedplain);
    }
}
```

If you want to have the request method to return anything else than an Instance of class Response - this is also possible, but it has to be an instance of a class inheriting from class Response!
If this is what you need, you need also to override ALL other methods of the base class accordingly that are using the request method.

### FAQ

#### Is it necessary to use async/await?

No. If you do not want to use this, you have to deal with Promises accordingly.

#### Is it possible to use method chaining?

Yes. Check the typedoc docs (`npm run documentation`) in folder `/docs/typedoc` to see what is getting returned.
Or simply have an eye on the inline comments in source code.