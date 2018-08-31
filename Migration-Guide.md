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

### Removed Methods
* setMaxListeners

### Removed Modules
* Request Module (now covered by module `APIClient`, lot things changed in favor of module `request`)
* Removed HashResponse and ListResponse Module (now covered by module `Response`)