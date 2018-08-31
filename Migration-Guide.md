## 4.4.0 to 5.0.0

### Client instantiation

```javascript
var apiconnector = require('@hexonet/ispapi-apiconnector');
var apiclient = new apiconnector.Client();
```
to

```javascript
const apiclient = new require('@hexonet/ispapi-apiconnector')();
```

### Client request (session-based)

#### login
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

to

```javascript
apiclient.useOTESystem(); // for entity "1234" otherwise LIVE System will be used by DEFAULT
//or apiclient.useLIVESystem(); // for entity "54cd"/LIVE System

apiclient.setCredentials("test.user", "test.passw0rd");
// or apiclient.setRoleCredentials("test.user", "<role user password>", "<role user id>")

// apiclient.setUserView("subuser_uid"); // for the user property

// apiclient.setRemoteIPAddress("1.2.3.4"); // to set your outgoing ip address (use in case of active ip filter setting)

const r = await apiclient.login();
// or const r = await apiclient.login("<otp code>"); // in case you have 2FA activated
```

You don't have to care any longer about reusing the returned `socketcfg` as this is now completely encapsulated and considered in the `APIClient` module itself.


### Removed Methods
* setMaxListeners

### Removed Modules
* Request Module (now covered by module `APIClient`, lot things changed in favor of module `request`)
* Removed HashResponse and ListResponse Module (now covered by module `Response`)