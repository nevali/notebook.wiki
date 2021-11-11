# Introduction

Increasingly, it is becoming more useful to be able to locate a host providing a service given a public key, than it is from a human-readable name.

This document describes a system whereby a host holding a private and public key may provision dynamic DNS records advertising the services it provides, such that other hosts in possessing only its public key may locate and use those DNS records.

# Overview

The typical arrangement is shown in the below illustration:

```

 +--------+     +------+     +----------+     +-------+     +-------+     +--------+
 | Host A |---->| P.S. |---->| Database |<----| A-DNS |<----| C-DNS |<----| Host B |
 +--------+     +------+     +----------+     +-------+     +-------+     +--------+

 Key:

    P.S = Provisioning server
  A-DNS = Authoritative DNS server
  C-DNS = Customer (ISP) DNS server
```

In the above diagram, "Host A" is the host advertising services, whilst "Host B" is the host wishing to contact Host A.

Host A contacts the provisioning server using the [ACME Protocol](https://datatracker.ietf.org/doc/html/rfc8555), requesting a certificate for itself. In order to request a certificate, it must generate an asymmetric key-pair; the certificate request sent to the provision server contains the public key, and is signed by the private key (proving possession of both public and private keys).

The provisioning server generates a fully-qualified DNS name from the public key using a predictable algorithm (see below), and updates the database to create the initial DNS records, which must include a TXT record containing the base64-encoded public key. A certificate is then issued for that name, signed by the provisioning server's CA key, and returned to host A.

Host A makes a further request to the provisioning protocol, using HTTPS but not an ACME request. This request uses the certificate issued by the provisioning server for client authentication, and submits a JSON payload containing information about services to advertise. The provisioning server processes the JSON and updates the database with SRV, A, AAAA, TXT, and other records records within the domain the certificate was issued for. DNS records can only be updated by the holder of the private key, and only for the domain matching that key (and as a consequence, the certificate).

Subsequently, host B obtains the public key for host A. This could be from an e-mail, a web page, a QR code, embedded in a URL, or even typed out from paper. Host B constructs a fully-qualified DNS name from the public key using the method described below, and, once confirming the public key matches that published in DNS, can then can perform a standard (DNSSEC-validating) requests for records within that domain to locate specific services.

# Fully-qualified DNS name generation algorithm

The details of the approach used to generate a DNS name from a key depends upon the type of key. In each case, the result is one or more dot-separated DNS labels, to which a fixed, well-known, domain name (e.g., SERVICES.ARPA), ideally supported by a well-maintained selection of anycast nodes, is appended.

For elliptic curve keys, *strongly preferred* the public key is short enough to fit entirely into a DNS label when appropriately-encoded, and this is identical to approach used in [Tor v3 addresses](https://blog.torproject.org/v3-onion-services-usage). This means that the TXT record published by the provisioning server is superfluous (because there is nothing in the record not already within the DNS label) but this is of little consequence.

# Service registration payload format

A single service can be registered alone:

```json
{
  "name": "https",
  "proto": "tcp",
  "port": 9033
}
```

The provisioning server will generate an A or AAAA record automatically (depending upon whether the request was received via IPv4 or IPv6).

Alternatively, a set of services can be registered together:

```json
[
  {
    "name": "https",
    "proto": "tcp",
    "port": 9033
  },
  {
    "name": "kdc",
    "proto": "tcp",
    "port": 88
  },
  {
    "name": "kdc",
    "proto": "udp",
    "port": 88
  }
]
```

Under normal circumstances, all requests to the registration endpoint will result in a JSON response. If the request could be processed (even if not all of the records could be created), the server returns an array of response objects, matching submission order. If the request could not be processed, for example due to a parse error, an internal error, a network failure, or other critical error condition, the response will be an error condition object. In extreme circumstances, the server may return a non-JSON response, which should always considered an error.

```json
[
  {
    "name": "https",
    "proto": "tcp",
    "port": 9033,
    "status": "created",
    "fqdn": "_https._tcp.xzzbvutoahhfo7gxi52ignamxcuy5agh7xshkgtgzcswmwk4y6l7cgyd.x25519.SERVICES.ARPA."
  },
  {
    "name": "kdc",
    "proto": "tcp",
    "port": 88,
    "status": "created",
    "fqdn": "_kdc._tcp.xzzbvutoahhfo7gxi52ignamxcuy5agh7xshkgtgzcswmwk4y6l7cgyd.x25519.SERVICES.ARPA."
  },
  {
    "name": "kdc",
    "proto": "tcp",
    "port": 88,
    "status": "created",
    "fqdn": "_kdc._udp.xzzbvutoahhfo7gxi52ignamxcuy5agh7xshkgtgzcswmwk4y6l7cgyd.x25519.SERVICES.ARPA."
  }
]
```

# Security considerations

* Certificate lifetime
* DNS RR lifetime
* DNSSEC validation is mandatory
* Always check the TXT record to resist clashes
