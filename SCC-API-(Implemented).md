[SCC](https://scc.suse.com) provides a RESTful API interface. This essentially means that you can
send an HTTP request (`GET`, `PUT/PATCH`, `POST`, or `DELETE`) to an endpoint,
and you'll get back a JSON representation of the resource(s) (including
children) in return.


## Levels of Authentication
There are various resources which can be queried through the API. Most of them
require identification through HTTP basic authentication (login / password) or
token authentication. Read the respective sections for further instructions.

These several levels of authentication also act as scopes on the queried
resources. Naturally, resource listings on one level will resemble subsets of
the same listings on a higher level.

## ToC: 

  - [Organizations](#organizations)
    - [list products](#list-of-products-available-for-organization)
    - [list repositories](#list-of-repositories-available-for-organization)
    - [list subscriptions](#list-of-subscriptions-available-for-organization)
    - [list systems](#list-of-systems-known-by-organization)
    - [show system](#show-system-of-organization)
    - [destroy system](#destroy-system-of-organization)
    - [create system](#create-system-for-organization)
  - [Subscriptions](#subscriptions)
    - [announce system](#announce-system)
  - [Systems](#systems)
    - [products](#products)
    - [activate product](#activate-product)
  - [Public](#public)

***
***

### <a id="organizations">Organizations</a>
For all endpoints on this level of the organization credentials are used (basic auth)
where webcompanyid is an username and credentials is the password.
All calls will return the list of resources as they are available through the
scope of the specified organization.

  - [list products](#list-of-products-available-for-organization)
  - [list repositories](#list-of-repositories-available-for-organization)
  - [list subscriptions](#list-of-subscriptions-available-for-organization)
  - [list systems](#list-of-systems-known-by-organization)
  - [show system](#show-system-of-organization)
  - [destroy system](#destroy-system-of-organization)
  - [create system](#create-system-for-organization)
 
##### <a id="list-of-products-available-for-organization">List of Products available for organization</a>
List all available products. This includes a list of all repositories
for each product.
```
GET /connect/organizations/products
```
###### Parameters
`TODO:`
  - optional:
    - `type` ( *String* ): Type of product. Valid values: `add-on`, `base`.

###### Response
```
Status: 200 OK
```
```json
[
  {
    "id": 42,
    "zypper_name": "SUSE_SLES",
    "zypper_version": "11",
    "release_type": "GA",
    "arch": "x86_64",
    "friendly_name": "SUSE Linux Enterprise Server 11 x86_64",
    "enabled_repositories": [1150],
    "product_class": "7261",
    "cpe":"cpe:/o:suse:sled-addon:12.0",
    "free":false,
    "repos":
      [
        {
          "id": 1150,
          "name": "SLES12-Pool",
          "distro_target": "sle-12-x86_64",
          "format": "zypp",
          "description": "description",
          "url": "https://nu.novell.com/suse/x86_64/update/SLE-SERVER/12-POOL",
          "autorefresh"=>true
        }
      ]
  }
]
```

##### <a id="organizations-repositories">List of Repositories available for organization</a>
By given credentials determine the organization of interest and output all repositories available for that organization. Available repositories means - all the repositories you have access on a ground of bought subscription.

```
GET /connect/organizations/repositories
```

###### Curl
```
curl -u '<webcompanyid>:<credentials>' https://scc.suse.com/connect/organizations/repositories -H 'Accept: application/json'
```

###### Response
The response will contain array of repositories.

```
Status: 200 OK
```
```json
[
  {
    "id": 15,
    "name": "Product 2 12 Base",
    "distro_target": "i586",
    "format": "zypp",
    "description": "Product 2 12 Base for i586",
    "url": "https://nu.novell.com/suse/yyprc",
    "tags": ["enabled", "autorefresh"]
  }
]
```

***

##### <a >List of Systems known by organization</a>
By given credentials determine the organization of interest and output all systems for that organization. 

```
GET /connect/organizations/systems
```

###### Curl
```
curl -u '<webcompanyid>:<credentials>' https://scc.suse.com/connect/organizations/systems -H 'Accept: application/json'
```

###### Response
The response will contain array of systems.

```
Status: 200 OK
```
```json
[
  { 
    "id": 14,
    "login": "SCC_28445cf5f3a84bfdaa44d4a5e499b4fd"
  }  
]
```

***

##### <a >Show System of Organization</a>
By given credentials determine the organization of interest and output requested system by id. 

```
GET /connect/organizations/systems/<id>
```

###### Curl
```
curl -u '<webcompanyid>:<credentials>' https://scc.suse.com/connect/organizations/systems/<id> -H 'Accept: application/json'
```

###### Parameters
  - required
    - `id` - id of the System

###### Response
The response will contain system object.

```
Status: 200 OK
```

```json
{ 
  "id": 14,
  "login": "SCC_28445cf5f3a84bfdaa44d4a5e499b4fd"
}  
```

***

##### <a >Create System for Organization</a>
By given credentials determine the organization of interest and consume subscription and create system by given parameters. 

```
POST /connect/organizations/systems
```

###### Curl
```
curl -u '<webcompanyid>:<credentials>' -X 'POST' https://scc.suse.com/connect/organizations/systems -H 'Accept: application/json'
```

###### Parameters
  - required
    - system
      - login `login which should be assigned to the system`
      - password `password which should be assigned to the system`
      - registration_proxy_uuid `uuid of the system forwarded registration`
    - product
     - zypper_name `zypper name of product`
     - zypper_version `zypper version of product`
     - release_type `release type e.g. GA`
     - arch `arch of the product required`

###### Response
The response will contain system object.

```
Status: 202 Accepted
```

***

##### <a >Destroy System of Organization</a>
By given credentials determine the organization of interest and destroy requested system by id.

```
DELETE /connect/organizations/systems/<id>
```

###### Curl
```
curl -u '<webcompanyid>:<credentials>' -X 'DELETE' https://scc.suse.com/connect/organizations/systems/<id> -H 'Accept: application/json'
```

###### Parameters
  - required
    - `id` - id of the System

###### Response
The response will not contain any content

```
Status: 204 No Content
```

##### <a id="organizations-subscriptions">List of Subscriptions available for organization</a>
By given credentials determine the organization of interest and output all subscriptions available for that organization.

```
GET /connect/organizations/subscriptions
```

###### Curl
```
curl -u '<webcompanyid>:<credentials>' https://scc.suse.com/connect/organizations/subscriptions -H 'Accept: application/json'
```

###### Response
The response will contain array of subscriptions with systems nested.
```
Status: 200 OK
```
```json
[
  {
    "id": 1,
    "regcode": "631dc51f",
    "name": "Subscription 1",
    "type": "FULL",
    "status": "EXPIRED",
    "starts_at": null,
    "expires_at": "2014-03-14T13:10:21.164Z",
    "system_limit": 6,
    "systems_count": 1,
    "virtual_count": null,
    "product_classes": ["SLES"],
    "systems": [{ "id": 1, "login": "login1" }]
  }
]
```

***
### <a id="subscriptions">Subscriptions</a>
For all endpoints on this level of the subscription's token (= registration
code) is used for authentication. This should be sent as an authorization header
like:
```
Authorization: Token token="00ff00111abc"
```
All calls will return the list of resources as they are available through the
scope of the specified subscription.

  - [announce system](#sub_sys_create)

[^^](#home)
***
##### <a id="sub_sys_create">Announce System</a>
Announce a system to SCC. This is the typical first
contact of any system with SCC, which triggers a couple of processes:
  - Register the system with SCC, thereby creating and returning the system's
  credentials (`identifier` and `secret`) for further access to this API and
  update repositories.
  - Store the system's information from the payload in SCC to be able to provide
  proper counting and additional functionality through SCC's web page.
  - Validate subscription specified by the `regcode`. E.g. check for expiry date,
  system limit, hardware requirements, etc. Note that this does not consume a `regcode` from that subscription, but only uses the `regcode` to authenticate the caller of this method
  - Associate the system inside SCC with the subscription.

```
POST /connect/subscriptions/systems
```
###### Parameters
  - required:
    - Currently requires the HTTP 'Accept' header to be set to 'application/json' for request validation.  This will be removed when the SUSEConnect gem is integrated into YaST.
  - optional:
    - `hostname` ( *String* ): The system's `hostname` can be arbitrary and does
     not have to be unique. It will show up in SCC and serves as a human
     readable identifier to the user.
    - `hwinfo` ( *String* ): Hardware information used to evaluate a
    subscription's potential business requirements (e.g. counting `sockets`) and
    to provide additional help (e.g. vendor specific repositories).
    - `email` ( *String* ): The user's email address to ensure he will be able
    to see his this system, when he logs into SCC's web frontend.
    - `parent` ( *String* ): UID of the parent system which can either hold a
    system's SCC identifier or any arbitrary name to group it with other
    virtualized systems in SCC.

###### Payload
```json
{
  "hostname": "virtual-system.domain.net",
  "hwinfo": {
    "sockets": 2,
    "graphics": "nvidia"
  }
}
```

###### Curl
```
curl http://10.122.166.25:3000/connect/subscriptions/systems -H 'Authorization: Token token="04de2262"' -H 'Accept: application/json' -d '{"hostname": "testsled2"}'
```

###### Response
The response will contain the system credentials (login/password) that will get
stored on the system in `/etc/zypp/credentials.d/NCCcredentials` to authenticate
any subsequent calls to SCC from this system.
```
Status: 200 OK
```
```json
{
  "login" : "SCC_3b336b126db1503a9513a14e92a6a62e",
  "password" : "24f057b7941e80f9cf2d51e16e8af2d6",
}
```

***
### <a id="systems">Systems</a>
To access this level of authentication's endpoints the system credentials
(former NCC credentials) are used as login and password for HTTP basic
authentication.
All calls will return the list of resources as they are available through the
scope of the specified system.

The typical use cases to access the API on this level
are checking available resources for the system or updating hardware
information.

  - [products](#system_products)

##### <a id="system_products">Products</a>
Get the list of products that can extend the specified base product.

```
GET /connect/systems/products
```
###### Parameters (Payloads)

  - required:
    - Currently requires the HTTP 'Accept' header to be set to 'application/json' for request validation.  This will be removed when the SUSEConnect gem is integrated into YaST.
    - `product_id` ( *String* ): opaque string belonging to a subscription

To receive translated messages, set the HTTP Accept-Language header to the user's preferred language(s), comma-separated list if multiple.

###### Curl:
```
curl https://scc.suse.com/connect/systems/products?product_ident=SLES -H 'Content-Type: application/json' -H 'Accept-Language: de' -H 'Accept: application/json' -u<username>:<password>
```

###### Response:
Only name, zypper_name, cpe and free are relevant, the rest are figments of our database and will be removed soon.
```json
[
  {
    "id":1144,
    "name":"SUSE Linux Enterprise Desktop Addon",
    "created_at":"2014-04-02T14:58:50.775Z",
    "updated_at":"2014-042T14:58:50.775Z",
    "productdataid":null,
    "nnw_product_data":null,
    "edition_id":109,
    "architecture_id":34,
    "zypper_name":"SLED-ADDON",
    "zypper_version:"12",
    "arch":"x86_64,
    "release_type":null,
    "cpe":"cpe:/o:suse:sled-addon:12.0",
    "product_class":null,
    "free":false
  },
  {
    "id":1147,
    "name":"SUSE Linux Enterprise Software Development Kit",
    "created_at":"2014-04-02T14:58:57.200Z",
    "updated_at":"2014-04-02T14:58:57.200Z",
    "productdataid":null,
    "nnw_product_data":null,
    "edition_id":109,
    "architecture_id":34,
    "zypper_name":"sle-sdk",
    "zypper_version:"12",
    "arch":"x86_64,
    "release_type":null,"cpe":"cpe:/o:suse:sle-sdk:12.0",
    "product_class":null,
    "free":true
  },
  {"id":1150,
    "name":"Legacy Module",
    "created_at":"2014-04-02T14:59:02.477Z",
    "updated_at":"2014-04-02T14:59:02.477Z",
    "productdataid":null,
    "nnw_product_data":null,
    "edition_id":109,
    "architecture_id":34,
    "zypper_name":"sle-module-legacy",
    "zypper_version:"12",
    "arch":"x86_64,
    "release_type":null,
    "cpe":"cpe:/o:suse:sle-module-legacy:12.0",
    "product_class":null,
    "free":true
  },
  {
    "id":1153,
    "name":"Web and Scripting Module",
    "created_at":"2014-04-02T14:59:07.769Z",
    "updated_at":"2014-04-02T14:59:07.769Z",
    "productdataid":null,
    "nnw_product_data":null,
    "edition_id":109,
    "architecture_id":34,
    "zypper_name":"sle-module-web-scripting",
    "zypper_version:"12",
    "arch":"x86_64,
    "release_type":null,
    "cpe":"cpe:/o:suse:sle-module-web-scripting:12.0",
    "product_class":null,
    "free":true
  },
  {
    "id":1155,
    "name":"SUSE Linux Enterprise High Availability Extension",
    "created_at":"2014-04-02T14:59:11.460Z",
    "updated_at":"2014-04-02T14:59:11.460Z",
    "productdataid":null,
    "nnw_product_data":null,
    "edition_id":109,
    "architecture_id":34,
    "zypper_name":"sle-hae",
    "zypper_version:"12",
    "arch":"x86_64,
    "release_type":null,
    "cpe":"cpe:/o:suse:sle-hae:12.0",
    "product_class":null,
    "free":false
  }
]
```

##### Errors:
422: "No product specified"
[](empty array): No base product active for system

  - [activate product](#sys_prod_create)

##### <a id="sys_prod_create">Activate product</a>
Activate a product and receive the services list, consuming a regcode.
  - Find and return the correct service and the service credentials, and the subscription status (conformant with https://wiki.innerweb.novell.com/index.php/Registration, with the addition of the NOTACTIVATED subscription status for the development phase) for this system's combination of subscription, installed product, and architecture.

```
POST /connect/systems/products
```
###### Parameters (Payloads)

  - required:
    - Currently requires the HTTP 'Accept' header to be set to 'application/json' for request validation.  This will be removed when the SUSEConnect gem is integrated into YaST.
    - `token (regcode)` ( *String* ): opaque string belonging to a subscription
    - `product_ident` ( *String* ): Product name, e.g. `SLES11`.
    - `product_version` ( *String* ): Product version e.g. `SP11`.
    - `arch` ( *String* ): System architecture, e.g. `x86_64`.

  - optional:
    - 'email' ( *String* ): The user of this email will be added to the
    organization if it is known in SCC. (The organization will be evaluated by
    the given token.). Otherwise the user will receive an email that explains
    how to proceed.

To receive translated messages, set the HTTP Accept-Language header to the user's preferred language(s), comma-separated list if multiple.

###### Curl
```
curl http://10.122.166.25:3000/connect/systems/products -H 'Accept: application/json' -u<username>:<password> -d '{"product_ident": "SLES", "product_version": "11-SP2", "arch": "x86_64", "token": "<token>" }'

curl http://10.122.166.25:3000/connect/systems/products -H 'Content-Type: application/json' -H 'Accept-Language: de'  -u<username>:<password> -d '{"product_ident": "SLES", "product_version": "11-SP2", "arch": "x86_64", "token": "<token>" }'
```

###### Response
```
Status: 200 OK
```
```json
{
  "sources": {
    "SUSE_Linux_Enterprise_Server_for_x86_AMD64_Intel64_Activation_Code": "http://10.122.166.25:3000/service?credentials=SUSE_Linux_Enterprise_Server_for_x86_AMD64_Intel64_Activation_Code_credentials"
  },
  "login": "<service login>",
  "password": "<service password>",
  "norefresh": [
    "SLES11-SP2-Extension-Store", "SLES10-SP2-Pool"
  ],
  "enabled": [
    "SLE11-SP2-Debuginfo-Core",
    "SLES10-SP4-Online",
    "SLE11-WebYaST-SP1-Updates",
    "SLE10-SP3-Debuginfo-Updates",
    "SLE10-SP4-Debuginfo-Updates",
    "SLE11-Debuginfo-Pool",
    "SLES11-Updates",
    "SLES11-SP1-Updates",
    "SLE10-SP3-Debuginfo-Pool",
    "SLE10-SP4-Debuginfo-Pool",
    "SLES11-SP2-Core",
    "SLE11-WebYaST-SP1-Pool",
    "SLES10-SP2-Updates",
    "SLE11-SP3-Debuginfo-Updates",
    "SLES11-SP2-Core"
  ],
  "subscription": { "status": "NOTACTIVATED", "type:" "FULL", "expires_at":null}
}
```

##### Errors:

422: "No product specified"
422: "No token specified"
422: "No valid subscription found"
422: "No repositories found for product"

[^](#systems)
***

### <a id="public">Public</a>
For all endpoints on this level there is no authentication needed. They are
publicly available. Of course, that means that only publicly available resources
will be listed. 

Currently the SCC API has no publicly available endpoints. 

