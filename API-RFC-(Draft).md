<a id="home"></a>
SCC provides a RESTful API interface. This essentially means that you can
send an HTTP request (`GET`, `PUT/PATCH`, `POST`, or `DELETE`) to an endpoint,
and you'll get back a JSON representation of the resource(s) (including
children) in return.
The Connect API is located at `https://scc.suse.com/connect`. There was a
discussion about whether we use the same path for API as for web UI or a
separate sub-path like `/connect` or `/api`. However, due to the fact that we
are not completely stateless in the web UI, we lean towards the approach with
separate paths.

## Versioning
To be able to serve different versions of this API we will use the
`content-type` attribute to determine the correct version.

## Levels of Authentication
There are various resources which can be queried through the API. Most of them
require identification through HTTP basic authentication (login / password) or
token authentication. Read the respective sections for further instructions.

These several levels of authentication also act as scopes on the queried
resources. Naturally, resource listings on one level will resemble subsets of
the same listings on a higher level. E.g. an endpoint for "list repositories" is
available on all levels.

  - [Organizations](#organizations)
    - [show organization](#org_show)
    - [list subscriptions](#org_sub_list)
    - [list systems](#org_sys_list)
    - [list products](#org_prod_list)
    - [list services](#org_service_list)
    - [list repositories](#org_repo_list)
  - [Subscriptions](#subscriptions)
    - [show subscription](#sub_show)
    - [list systems](#sub_sys_list)
    - [announce system](#sub_sys_create)
    - [remove system](#sub_sys_destroy)
    - [list products](#sub_prod_list)
    - [list services](#sub_service_list)
    - [list repositories](#sub_repo_list)
  - [Systems](#systems)
    - [show system](#sys_show)
    - [update system](#sys_update)
    - [list products](#sys_prod_list)
    - [activate product](#sys_prod_create)
    - [list services](#sys_service_list)
    - [list repositories](#sys_repo_list)
  - [Public](#public)
    - [list products](#prod_list)
    - [list services](#service_list)
    - [list repositories](#repo_list)

***
***


### <a id="organizations">Organizations</a>
API endpoints in this section form the top-level of authentication, which is
based on the organization's mirroring credentials used as login and password for
HTTP basic authentication. All calls will return the list of resources as they
are available through the scope of the specified organization.

The typical use case to access the API on this level is through
[SMT](Requirements-Connect#smt).

  - [show organization](#org_show)
  - [list subscriptions](#org_sub_list)
  - [list systems](#org_sys_list)
  - [list products](#org_prod_list)
  - [list services](#org_service_list)
  - [list repositories](#org_repo_list)

[^^](#home)
***

##### <a id="org_show">Show Organization</a>
Shows the organization's details. This includes attributes and ID. Additionally,
a list of all subscriptions, systems, products, and repositories for this
organization.
```
GET /connect/organizations
```
[^](#organizations)
***

##### <a id="org_sub_list">List Subscriptions</a>
List all subscriptions for the organization. This includes a list of all
systems, products, and repositories for each subscription.
```
GET /connect/organizations/subscriptions
```
[^](#organizations)
***

##### <a id="org_sys_list">List Systems</a>
List all systems for the organization. This includes a list of all products and
repositories for each system.
```
GET /connect/organizations/systems
```
[^](#organizations)
***

##### <a id="org_prod_list">List Products</a>
List all products for the organization. This includes a list of all repositories
for each product.
```
GET /connect/organizations/products
```
###### Parameters
  - optional:
    - `type` ( *String* ): Type of product. Valid values: `add-on`, `base`.

[^](#organizations)
***

##### <a id="org_service_list">List Services</a>
List all services for the organization.
```
GET /connect/organizations/services
```
###### Parameters
  - optional:
    - `product_id` ( *Integer* ): Product ID.

[^](#organizations)
***

##### <a id="org_repo_list">List Repositories</a>
List all repositories for the organization.
```
GET /connect/organizations/repos
```
###### Parameters
  - optional:
    - `product_id` ( *Integer* ): Product ID.

[^](#organizations)
***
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

The typical [use cases](Requirements-Connect) to access the API on this level
stretch from setting up new systems to SMT forwarding system registrations.

  - [show subscriptions](#sub_show)
  - [list systems](#sub_sys_list)
  - [announce system](#sub_sys_create)
  - [remove system](#sub_sys_destroy)
  - [list products](#sub_prod_list)
  - [list services](#sub_service_list)
  - [list repositories](#sub_repo_list)

[^^](#home)
***

##### <a id="sub_show">Show Subscription</a>
Show subscription details. This includes a list of all systems, products, and
repositories.
```
GET /connect/subscriptions
```
[^](#subscriptions)
***

##### <a id="sub_sys_list">List Systems</a>
List all systems for the subscription. This includes a list of all products and
repositories for each system.
```
GET /connect/subscriptions/systems
```
[^](#subscriptions)
***

##### <a id="sub_sys_create">Announce System</a>
Announce a system to SCC. This is the typical first
contact of any system with SCC, which triggers a couple of processes:
  - Register the system with SCC, thereby creating and returning the system's
  credentials (`identifier` and `secret`) for further access to this API and
  update repositories.
  - Store the system's information from the payload in SCC to be able to provide
  proper counting and  additional functionality through SCC's web page.
  - Validate subscription specified by the `token`. E.g. check for expiry date,
  system limit, hardware requirements, etc. Note that this does not consume a regcode from that subscription, but only uses the regcode to authenticate the caller of this method
  - Associate the system inside SCC with the subscription.

```
POST /connect/subscriptions/systems
```
###### Parameters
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
curl http://10.122.166.25:3000/connect/subscriptions/systems -H 'Authorization: Token token="04de2262"' -H 'Content-Type: application/json' -d '{"hostname": "testsled2"}'
```

###### Response
The response will contain the system credentials (login/password) that will get
stored on the system in `/etc/zypp/credentials.d/SCCcredentials` to authenticate
any subsequent calls to SCC from this system.
```
Status: 200 OK
```
```json
{
  "login":"SCC_3b336b126db1503a9513a14e92a6a62e",
  "password":"24f057b7941e80f9cf2d51e16e8af2d6",
}
```

[^](#subscriptions)
***

##### <a id="sub_sys_destroy">Remove System</a>
Remove a system from the associated subscription.
```
DELETE /connect/subscriptions/systems
```
###### Parameters
  - required:
    - `system_id` ( *Integer* ): System ID.

[^](#subscriptions)
***

##### <a id="sub_prod_list">List Products</a>
List all Products for the subscription. This includes a list of all repositories
for each product.
```
GET /connect/subscriptions/products
```
###### Parameters
  - optional:
    - `type` ( *String* ): Type of product. Valid values: `add-on`, `base`.

[^](#subscriptions)
***

##### <a id="sub_service_list">List Services</a>
List all services for the subscription.
```
GET /connect/subscriptions/services
```
###### Parameters
  - optional:
    - `product_id` ( *Integer* ): Product ID.

[^](#subscriptions)
***


##### <a id="sub_repo_list">List Repositories</a>
List all repositories for the subscription.
```
GET /connect/subscriptions/repos
```
###### Parameters
  - optional:
    - `product_id` ( *Integer* ): Product ID.

[^](#subscriptions)
***
***


### <a id="systems">Systems</a>
To access this level of authentication's endpoints the system credentials
(former NCC credentials) are used as login and password for HTTP basic
authentication.
All calls will return the list of resources as they are available through the
scope of the specified system.

The typical [use cases](Requirements-Connect) to access the API on this level
are checking available resources for the system or updating hardware
information.

  - [show system](#sys_show)
  - [update system](#sys_update)
  - [list products](#sys_prod_list)
  - [activate product](#sys_prod_create)
  - [list services](#sys_service_list)
  - [list repositories](#sys_repo_list)

[^^](#home)
***

##### <a id="sys_show">Show System</a>
Show system details. This includes a list of all products and repositories.
```
GET /connect/systems
```

###### Response
```
Status: 200 OK
```
```json
[
  {
    "identifier": "a1b2c3d4e5f6g7h8",
    "name": "virtual-system.domain.net",
    "parent": "physical-host.domain.net",
    "hardware": {
      "sockets": 2,
      "graphics": "nvidia"
    },
    "products": [
      {
        "product_id": 42,
        "name": "SUSE_SLES",
        "type": "base",
        "editions": [
          {
            "version": "12.1",
            "arch": "i686",
            "repos": [
              {
                "name": "SLE12-SP1-Pool",
                "archs": [
                  "x86_64"
                ],
                "url": "https://download.suse.com/repo/SLE12-SP1-Pool/sles-12-x86_64",
                "target distribution": "sles-12-x86_64",
                "tags": [
                  "enabled",
                  "autorefresh"
                ]
              }
            ]
          }
        ]
      }
    ]
  }
]
```
[^](#systems)
***

##### <a id="sys_update">Update System</a>
Update the system's attributes.
```
PATCH/PUT /connect/systems
```
[^](#systems)
***

##### <a id="sys_prod_list">List Products</a>
List all products for the system. This includes a list of all repositories
for each product.
```
GET /connect/systems/products
```
###### Parameters
  - optional:
    - `product_id` ( *String* ): Zypper CPE product identifier
    - `type` ( *String* ): Type of product. Valid values: `extension`, `base`. [Not implemented]

###### Response
```
Status: 200 OK
```
```json
[

    {
        "id": 293,
        "name": "Extension",
        "created_at": "2014-03-07T12:55:54.829Z",
        "updated_at": "2014-03-07T12:55:54.829Z",
        "productdataid": 77238,
        "nnw_product_data": "ab12cdff6532",
        "edition_id": 37,
        "architecture_id": 12,
        "zypper_name": "Zypper Product Name 1",
        "release_type": null
    }

]
```
[^](#systems)
***


##### <a id="sys_prod_create">Activate product</a>
Activate a product and receive the services list, consuming a regcode.
  - Find and return the correct service and the service credentials for this system's combination of subscription, installed product, and architecture.

```
POST /connect/systems/products
```
###### Parameters (Payloads)

  - required:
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
curl http://10.122.166.25:3000/connect/systems/products -H 'Content-Type: application/json' -u<username>:<password> -d '{"product_ident": "SLES", "product_version": "11-SP2", "arch": "x86_64", "token": "<token>" }'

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
  ]
}
```

##### Errors:

422: "No product specified"
422: "No token specified"
422: "No valid subscription found"
422: "No repositories found for product"

[^](#systems)
***


##### <a id="sys_service_list">List Services</a>
List all services for the system.
```
GET /connect/systems/services
```
###### Parameters
  - optional:
    - `product_id` ( *Integer* ): Product ID.

###### Response
```
Status: 200 OK
```
```json
[
  {
    "repositories": [
                      {
                      "name": "SLE12-SP1-Pool",
                      "archs": [
                        "x86_64"
                       ],
                      "url": "https://download.suse.com/repo/SLE12-SP1-Pool/sles-12-x86_64",
                      "target distribution": "sles-12-x86_64",
                      "tags": [
                        "enabled",
                        "autorefresh"
                      ]
                     },
                    ...
                    ]
  }
]
```
[^](#systems)
***


##### <a id="sys_repo_list">List Repositories</a>
List all repositories for the system.
```
GET /connect/systems/repos
```
###### Parameters
  - optional:
    - `product_id` ( *Integer* ): Product ID.

###### Response
```
Status: 200 OK
```
```json
[
  {
    "name": "SLE12-SP1-Pool",
    "archs": [
      "x86_64"
     ],
    "url": "https://download.suse.com/repo/SLE12-SP1-Pool/sles-12-x86_64",
    "target distribution": "sles-12-x86_64",
    "tags": [
      "enabled",
      "autorefresh"
    ]
  }
]
```
[^](#systems)
***
***


### <a id="public">Public</a>
For all endpoints on this level there is no authentication needed. They are
publicly available. Of course, that means that only publicly available resources
will be listed.

The typical use case for these calls is the
[SLE installer](Requirement-Connect#installer).

  - [list products](#prod_list)
  - [list services](#service_list)
  - [list repositories](#repo_list)

[^^](#home)
***


##### <a id="prod_list">List Products</a>
List all publicly available products. This includes a list of all repositories
for each product.
```
GET /connect/products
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
    "release": "GA",
    "arch": "x86_64",
    "friendly_name": "SUSE Linux Enterprise Server 11 x86_64",
    "product_class": "7261"
    "repos":
      [
        {
          "id": 1150,
          "name": "SLES12-Pool",
          "distro_target": "sle-12-x86_64",
          "description": "description",
          "url": "https://nu.novell.com/suse/x86_64/update/SLE-SERVER/12-POOL",
          "tags": ["enabled", "autorefresh"]
        }
      ]
  }
]
```
[^](#public)
***

##### <a id="service_list">List Services</a>
List all publicly available services.
```
GET /connect/services
```
###### Parameters
  - optional:
    - `product_id` ( *Integer* ): Product ID.

[^](#public)
***


##### <a id="repo_list">List Repositories</a>
List all publicly available repositories.
```
GET /connect/repos
```
###### Parameters
  - optional:
    - `product_id` ( *Integer* ): Product ID.

###### Response
```
Status: 200 OK
```
```json
[
  {
    "name": "SLE12-SP1-Pool",
    "archs": [
      "x86_64"
     ],
    "url": "https://download.suse.com/repo/SLE12-SP1-Pool/sles-12-x86_64",
    "target distribution": "sles-12-x86_64",
    "tags": [
      "enabled",
      "autorefresh"
    ]
  }
]
```
[^](#public)
***
***
