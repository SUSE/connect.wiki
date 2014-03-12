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

  - [Subscriptions](#subscriptions)
    - [announce system](#sub_sys_create)
  - [Systems](#systems)
    - [activate product](#sys_prod_create)
  - [Public](#public)
    - [list products](#prod_list)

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

  - [announce system](#sub_sys_create)

[^^](#home)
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

  - [show system](#sys_show)
  - [update system](#sys_update)
  - [list products](#sys_prod_list)
  - [activate product](#sys_prod_create)
  - [list services](#sys_service_list)
  - [list repositories](#sys_repo_list)

##### <a id="sub_sys_create">Announce System</a>
Announce a system to SCC. This is the typical first
contact of any system with SCC, which triggers a couple of processes:
  - Register the system with SCC, thereby creating and returning the system's
  credentials (`identifier` and `secret`) for further access to this API and
  update repositories.
  - Store the system's information from the payload in SCC to be able to provide
  proper counting and additional functionality through SCC's web page.
  - Validate subscription specified by the `token`. E.g. check for expiry date,
  system limit, hardware requirements, etc. Note that this does not consume a `regcode` from that subscription, but only uses the `regcode` to authenticate the caller of this method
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