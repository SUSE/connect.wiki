## Scope

This documents describes the behavior of the `/connect/organizations/systems` API endpoint,
which is used by **Registration Proxies** (namely **SMT** and **SUSE Manager**) to provide the information about systems they manage to the **Suse Customer Center** interface.

It is supposed to override the statements of our current [SCC API RFC](https://github.com/SUSE/connect/wiki/SCC-API-RFC-(Draft)), and is intended to be merged with that as soon as it's discussed and approved.


## Conventions

This document uses the standart RFC way of expressing modality:

- **must** denotes the requirement, something which is essential for the API to function properly
- **should** points to the recommended way of doing things, something one should try to follow while reasonable
- **may** stands for the optional things



# Overview

Our API *must* provide ability to [create](#create-or-update-systems), [update](#create-or-update-systems) and [delete](#delete-systems) information regarding individual systems under the Registration Proxy management.

That reporting process *must* only happen with batches of systems, and for individual system operations it *should* be possible to operate API with a batch containing a single item.


## Data formats

Both request and response *must* be valid JSON objects. Type headers *must* specify `application/json` MIME type for both requests and responses.


## Authentication and authorization

Authorization happens at the organization level. Registration proxies are authorized with that organization's **Mirroring credentials** using **HTTP Basic** authentication mechanism.

All requests to the `/connect/organizations/systems` API endpoint *must* be authenticated. Non-authorized requests *should* end with **401: Unauthorized** responses.


## Registration Proxy identification

***IMPORTANT!*** This section *should* be re-visited when we will move our Registration Proxies to work on top of <u>SLE 12</u>, as all the assumptions here *may* (and probably will) change.

Registration Proxy *must* provide it's UUID for identification. The UUID *must* be submitted as the only value of the `SMT` or `SMS` HTTP request header (depending on the type of the Registration Proxy). UUID *should* be a valid random-based UUIDv4, in either in compact (without hashes) or canonical form.

If no UUID provided in that header, or it is not a valid UUIDv4, SCC *should* respond with **422: Unprocessable entity** HTTP response code.


## Error handling

SCC *should* respond with a **201: Created** header and body containing valid JSON array of individual statuses, even if all the individual system creations failed. The only cause for an error code in HTTP response of the API *must* be some unrecoverable error in the request itself, e.g. authorization failure.

To provide necessary level of robustness to the SMT, SCC *should* try to avoid failures in systems creation. It *may* be suitable to deduce some missing or conflicting information on the API side, and then report that particular system's `"result"` as `"warning"`, with corresponding human-readable message.


## Create or update systems

As SMT servers *may not* distinguish between freshly-created and updated systems under their management, SCC API endpoint *should* treat those two situations equally (and we use verbs *create* and *update* interchangeably in this section).

To submit a batch of systems to the SCC, Registration Proxy *must* use a **POST** HTTP request to the `/connect/organizations/systems` endpoint. The request's payload *must* contain a JSON array of objects, each object *should* correspond a single system.

System representation object *must* contain all the following keys:

- `"login"` — string
- `"password"` — string
- `"products"` — array of activated products data for this system

System representation object *should* also contain the following keys:

- `"hostname"` — string, the system's hostname as reported to the Registration Proxy by connect (also *may* be a FQDN or an IP address; API *must* handle those cases in the same way)
- `"hwinfo"` — JSON object, as reported to the Registration Proxy by connect
- `"regcodes"` — array of regcodes (strings) this system has been associated with during its activation

#### `"products"`

`"products"` value *must* be an array of JSON objects. Those objects *should* contain the `"id"` key. This key *must* be an integer representing the product's id in the SCC database, as it is reported by SCC API.

This object *should* also contain the following keys:

- `"identifier"` — string, human-readable name of the product
- `"version"` — string, human-readable version of the product
- `"arch"` — string, architecture of the product

And also *may* contain `"release_type"` key, string (*may* be an empty one) which indicates the special build of a product.

Those reommended and optional keys *should* not be used in the API, and are intended for the debugging purposes.

#### `"hwinfo"`

`"hwinfo"` value *must* be a JSON object. That object *may* contain any of the following keys:

- `"uuid"` — string, RFC-formatted UUID of the host (typically obtained from system's `dmidecode` output)
- `"cpus"` — integer, number of CPUs in the system
- `"sockets"` — integer, number of CPU sockets in the system
- `"arch"` — string, architecture of the installed SUSE Linux
- `"hypervisor"` — string, type of hypervisor which is used to run this virtual system (it *must* be set to the `null` <u>JSON value</u> to indicate a physical system)

#### Example request payload

```json
[
  {
    "hostname": "starsky",
    "login": "dave_starsky",
    "password": "Purplemonkeys",
    "hwinfo": {
      "uuid": "ef2f2f2c-864a-40e5-b49b-f79ed3912805",
      "cpus": 2,
      "sockets": 4,
      "arch": "s390x",
      "hypervisor": null
    },
    "products": [
      {
        "id": 668,
        "identifier": "SUSE-Linux-Enterprise-Server",
        "version": "10",
        "arch": "s390x",
        "release_type": "HP_SPECIAL_BUILD"
      }, {
        "id": 1224,
        "identifier": "SUSE-Linux-Enterprise-SDK",
        "version": "10",
        "arch": "s390x"
      }
    ],
    "regcodes": [
      "DEAD4168BEEF",
      "BULLS4903EYE"
    ]
  }, {
    "hostname": "hutch",
    "login": "ken_hutchinson",
    "password": "DanceInvisibly",
    "hwinfo": {
      "uuid": "00000000-0000-0000-0000-000000000000",
      "cpus": 1,
      "sockets": 1,
      "arch": "x86_64",
      "hypervisor": "KVM"
    },
    "products": [
      {
       
        "id": 1335,
        "identifier": "SUSE-Linux-Enterprise-Server",
        "version": "10",
        "arch": "x86_64",
        "release_type": ""
      }
    ],
    "regcodes": [
      "GRATEFULDEAD"
    ]
  }
]
```


## Delete systems

To delete Registration Proxy-managed systems from SCC, one need to submit **DELETE** request to the same `/connect/organizations/systems` API endpoint.

The payload for such a request *must* be an array of JSOn objects, each representing a single system to delete from SCC.

That system object *must* have at least one of the following keys:

- `"login"` — string
- `"id"` — integer, identifying the id of the system in the SCC database

In case of one of the keys missing SCC *should* try to figure it out from the other one to proceed.

#### Example request payload

```json
[
  {
    "login": "justo_dieguez",
    "id": 317
  }
]
```


## SCC responses
*(Please also see the general section on [error handling](#error-handling))*

SCC *must* respond with an array of statuses for operations with individual systems.

The response *must* contain the following keys:

- `"login"` — string, the same as in the request
- `"status"` — string, indicating the result of this individual operation. *Must* be one of the following: `["ok", "info", "warning", "error"]`

Each requested system *must* have a corresponding record in the response, but their order *may* be different.

If at the moment of the response the system was still present in the database, system object *must* contain the key `"id"`, containing the id (integer) of corresponding system in the SCC database.

SCC *must* respond with **`"ok"`** status only for systems which have been processed without any incidents;  
**`"info"`** is used for successfull operations with some additional debug information, which *should not* be indicated to the end user (e.g. some assumptions taken by the API server to process the item, or non-critical data inconsistencies in the SCC database);  
**`"warning"`** denotes that some recoverable errors happened, which *should* be reported to the end user, but the operation itself succeeded; these *should* be some errors which will continue to occur without end user's intervention;  
**`"error"`** — only if the errors totally prevented the operation. _(Enumeration is in the increasing severity order.)_

If the status was `"info"`, `"warning"` or `"error"`, system object *must* contain the `"messages"` object. If the status was `"ok"`, no `"messages"` object should be present.

The `"messages"` object *should* contain the key, corresponding to the `"status"` value in plural (`["infos", "warnings", "errors"]`); that key's value *must* be a non-empty array of human-readable strings, describing one or more errors with that severity.

The `"messages"` object *may* also contain keys for severities lower than reported in `"status"`, but *must not* contain severities higher than that.

#### Example response

```json
[
  {
    "login": "dave_starsky",
    "id": 218,
    "status": "ok"
  },
  {
    "login": "ken_hutchinson",
    "status": "error",
    "messages": {
      "errors": [
        "System with login \"ken_hutchinson\" belongs to a different organization."
      ],
      "infos": [
        "Submitted password for system \"ken_hutchinson\" is incorrect; ignoring."
      ]
    }
  }
]
```