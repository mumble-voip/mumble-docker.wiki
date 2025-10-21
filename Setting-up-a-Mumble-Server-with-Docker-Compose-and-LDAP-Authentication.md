- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [1. Environment Configuration (`.env`)](#1-environment-configuration-env)
- [2. Docker Compose File (`compose.yaml`)](#2-docker-compose-file-composeyaml)
- [3. LDAP Plugin Container (`mumble-ldap/`)](#3-ldap-plugin-container-mumble-ldap)
  - [`Dockerfile`](#dockerfile)
  - [`entrypoint.sh`](#entrypointsh)
  - [`LDAPauth-template.ini`](#ldapauth-templateini)
  - [`LDAPauth.py`](#ldapauthpy)
  - [`MumbleServer.ice`](#mumbleserverice)
- [4. Running the Stack](#4-running-the-stack)
- [5. Persistent Data](#5-persistent-data)
- [6. Verifying LDAP Authentication](#6-verifying-ldap-authentication)

This guide explains how to deploy a **Mumble Server** using **Docker Compose**, configured with **LDAP authentication** for centralized user management. The setup assumes a project directory structure as follows:

```
mumble/
├── mumble-data/
├── mumble-ldap/
│   ├── Dockerfile
│   ├── entrypoint.sh
│   ├── LDAPauth-template.ini
│   ├── LDAPauth.py
│   ├── MumbleServer.ice
├── .env
└── compose.yaml
```

## Overview

This configuration uses:

- **MumbleServer** running in a container.
- A **custom LDAP authentication plugin** container built from the `mumble-ldap` directory.
- A shared volume for persistent Mumble data.
- Environment variables (from `.env`) to configure runtime options such as the server password, LDAP URL, and bind credentials.

## Prerequisites

Before proceeding, ensure you have a working LDAP instance available to handle user authentication.
You can use any LDAP-compatible directory service, such as OpenLDAP or authentik.

For example, see the [authentik LDAP outpost setup guide](https://docs.goauthentik.io/add-secure-apps/providers/ldap/generic_setup/) for instructions on deploying an LDAP provider.

## 1. Environment Configuration (`.env`)

The `.env` file stores environment variables used by Docker Compose and the LDAP plugin. Use this example and adapt it to your LDAP setup:

```env
MUMBLE_CONFIG_ICE=tcp -h 127.0.0.1 -p 6502
MUMBLE_CONFIG_ICESECRETWRITE=***
MUMBLE_CONFIG_PORT=64738
MUMBLE_CONFIG_TIMEOUT=30
MUMBLE_CONFIG_USERS=100
MUMBLE_CONFIG_CHANNELNAME='[ \\-=\\w\\#\\[\\]\\{\\}\\(\\)\\@\\|]+'
MUMBLE_CONFIG_USERNAME='[-=\\w\\[\\]\\{\\}\\(\\)\\@\\|\\.]+'
MUMBLE_CONFIG_REMEMBERCHANNEL=true
MUMBLE_CONFIG_ALLOWHTML=true

ICE_SECRET=${MUMBLE_CONFIG_ICESECRETWRITE}

LDAP_URI='ldap://***:389'
LDAP_BIND_DN='cn=ldapservice,ou=users,dc=ldap,dc=goauthentik,dc=io'
LDAP_BIND_PASSWORD='***'
LDAP_USERS_DN='ou=users,dc=ldap,dc=goauthentik,dc=io'
LDAP_ATTR_USERNAME='cn'
LDAP_ATTR_ROOM_NUMBER='uidNumber'
LDAP_ATTR_DISPLAY='displayName'

LDAP_PROVIDE_INFO=True
LDAP_ATTR_MAIL=mail
```

These variables are automatically loaded into the containers at runtime.

## 2. Docker Compose File (`compose.yaml`)

The `compose.yaml` defines both the Mumble server and the LDAP authentication service:

```yaml
name: mumble

services:
  mumble-server:
    container_name: mumble-server
    image: mumblevoip/mumble-server
    restart: unless-stopped
    env_file:
      - .env
    volumes:
      - ./mumble-data:/data
    ports:
      - 64738:64738/tcp
      - 64738:64738/udp

  mumble-ldap:
    container_name: mumble-ldap
    build: ./mumble-ldap
    restart: unless-stopped
    env_file:
      - .env
    network_mode : "service:mumble-server"
    depends_on:
      - mumble-server
```

## 3. LDAP Plugin Container (`mumble-ldap/`)

The `mumble-ldap` directory builds a custom image with the Python-based LDAP authentication script from the [mumble-scripts](https://github.com/mumble-voip/mumble-scripts/) repo.

### `Dockerfile`

This file installs dependencies and sets up the plugin environment.
It is built on the `debian:stable-slim` image and includes Python, `python-ldap`, and Ice bindings for Mumble.

```Dockerfile
FROM debian:stable-slim
RUN export DEBIAN_FRONTEND=noninteractive && \
    apt-get update && \
    apt-get -y install \
        gettext \
        python3 \
        python3-ldap \
        python3-zeroc-ice \
        zeroc-ice-slice && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /opt

COPY entrypoint.sh /opt
COPY LDAPauth.py /opt
COPY LDAPauth-template.ini /opt
COPY MumbleServer.ice /opt/MumbleServer.ice

RUN chmod +x /opt/entrypoint.sh
RUN chmod +x /opt/LDAPauth.py   

ENTRYPOINT ["/opt/entrypoint.sh"]
```

### `entrypoint.sh`

An initialization script that:

- Substitutes environment variables into the `LDAPauth-template.ini`
- Starts the LDAP plugin service

```bash
#!/bin/bash

export ICE_HOST=${ICE_HOST:-127.0.0.1}
export ICE_PORT=${ICE_PORT:-6502}
export ICE_WATCHDOG=${ICE_WATCHDOG:-30}

export DISCOVER_DN=${LDAP_DISCOVER_DN:-false}
export LDAP_ATTR_USERNAME=${LDAP_ATTR_USERNAME:-uid}
export LDAP_ATTR_ROOM_NUMBER=${LDAP_ATTR_ROOM_NUMBER:-roomNumber}
export LDAP_ATTR_DISPLAY=${LDAP_ATTR_DISPLAY:-displayName}
export LDAP_ATTR_GROUP=${LDAP_ATTR_GROUP:-uniqueMember}
export LDAP_ATTR_MAIL=${LDAP_ATTR_MAIL:-mail}

export LDAP_PROVIDE_INFO=${LDAP_PROVIDE_INFO:-false}
export LDAP_PROVIDE_USERS=${LDAP_PROVIDE_USERS:-false}

envsubst < LDAPauth-template.ini > LDAPauth.ini
exec /opt/LDAPauth.py --app -i LDAPauth.ini
```

### `LDAPauth-template.ini`

Template configuration file for the LDAP authentication script. It is populated dynamically by `entrypoint.sh`.

```ini
[user]
id_offset = 1000000000
; Reject users if the authenticator experiences an internal error during authentication
reject_on_error = True
; Reject users that are not found when bind_dn is used with non-user credentials.
; Setting this to False will cause a fall-through when the user is not found in LDAP.
reject_on_miss = True

; Ice configuration
[ice]
host = ${ICE_HOST}
port = ${ICE_PORT}
secret = ${ICE_SECRET}
slice = MumbleServer.ice
watchdog = ${ICE_WATCHDOG}

; LDAP specific configuration
[ldap]
; Use bind_dn and bind_pass if you use non-user credentials for searches.
bind_dn = ${LDAP_BIND_DN}
bind_pass = ${LDAP_BIND_PASSWORD}
; Use discover_dn to find the user DN by searching
discover_dn = ${LDAP_DISCOVER_DN}
display_attr = ${LDAP_ATTR_DISPLAY}
group_attr = ${LDAP_ATTR_GROUP}
group_dn = ${LDAP_GROUP_DN}
ldap_uri = ${LDAP_URI}
mail_attr = ${LDAP_ATTR_MAIL}
number_attr = ${LDAP_ATTR_ROOM_NUMBER}
; Uncomment and set below to provide more info from LDAP
provide_info = ${LDAP_PROVIDE_INFO}
; Uncomment to provide list of registered users from LDAP
provide_users = ${LDAP_PROVIDE_USERS}
username_attr = ${LDAP_ATTR_USERNAME}
users_dn = ${LDAP_USERS_DN}

; Uncomment to use StartTLS without cert check
; use_start_tls = True
; Murmur configuration
[murmur]
; List of virtual server IDs, empty = all
servers = 

; Logging configuration
[log]
file = 
; Available loglevels: 10 = DEBUG (default) | 20 = INFO | 30 = WARNING | 40 = ERROR
level = 

[iceraw]
Ice.ThreadPool.Server.Size = 5
```

### `LDAPauth.py`

The main Python script that handles LDAP binding and user authentication requests from MurMur using the Ice RPC interface.

> [!NOTE]
> You can either use the *current* version or the *veryfied* version of this file, where *current* means the latest version from `master` and *veryfied* is whatever version of the file was veryfied working in the writing of this guide. Get them from the [mumble-scripts repo](https://github.com/mumble-voip/mumble-scripts/):
>
> - [*current* version `LDAPauth.py`](https://github.com/mumble-voip/mumble-scripts/blob/master/Authenticators/LDAP/LDAPauth.py)
> - [*veryfied* version `LDAPauth.py`](https://github.com/mumble-voip/mumble-scripts/blob/d9feea6565210ca915b129745009ce7bf26f9fc4/Authenticators/LDAP/LDAPauth.py)

### `MumbleServer.ice`

The Ice interface definition used to communicate with MurMur.

> [!NOTE]
> You can either use the *current* version or the *veryfied* version of this file, where *current* means the latest version from `master` and *veryfied* is whatever version of the file was veryfied working in the writing of this guide. Get them from the [mumble repo](https://github.com/mumble-voip/mumble/):
>
> - [*current* version `MumbleServer.ice`](https://github.com/mumble-voip/mumble/blob/master/src/murmur/MumbleServer.ice)
> - [*veryfied* version `MumbleServer.ice`](https://github.com/mumble-voip/mumble/blob/d274b732f1ac68c67ec19355c076554830ba93ae/src/murmur/MumbleServer.ice)

## 4. Running the Stack

From the root `mumble/` directory, build and start the containers:

```bash
docker compose up -d
```

You can check logs with:

```bash
docker compose logs -f
```

## 5. Persistent Data

The `mumble-data` folder stores MurMur’s database and configuration.
It is mapped to `/data` inside the container, ensuring user data and settings persist across restarts.

## 6. Verifying LDAP Authentication

### Testing the LDAP configuration with `ldapsearch`

You can run `ldapsearch` against the server to see how you have to adapt the environment variables like so (from the [authentik docs](https://docs.goauthentik.io/add-secure-apps/providers/ldap/generic_setup/)):

```
ldapsearch \
  -x \
  -H ldap://<LDAP Outpost IP address>:<Port number 389> \
  -D 'cn=ldapservice,ou=users,DC=ldap,DC=goauthentik,DC=io' \
  -w '<ldapuserpassword>' \
  -b 'DC=ldap,DC=goauthentik,DC=io' \
  '(objectClass=user)'
```

### Once the stack is running

1. Connect to the Mumble server using a Mumble client.
2. Attempt login using an LDAP username and password.
3. Successful authentication confirms that the LDAP plugin is communicating correctly with the directory.
