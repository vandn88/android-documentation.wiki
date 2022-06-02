## Securing Network Data
Follow best practices:
- Using HTTPS for network calls.
- Trusting a connection with certificate pinning.
- Verifying the integrity of transmitted data.

### Http vs Https
- URLs that start with **http**:// transmit data unprotected for anyone to view.
- **HTTPS** uses Transport Layer Security (TLS) to **encrypt** network data in transit, an important layer of protection.

### Using Perfect Forward Secrecy
While encrypted traffic is unreadable, IT companies can still store it. If attackers compromise the key encrypting your traffic, they can use it to read all the previously-stored traffic.
To prevent this vulnerability, Perfect Forward Secrecy **(PFS) generates a unique session key for each communication session**. If an attacker compromises the key for a specific session, it won’t affect data from other sessions.

### Enforcing TLS With Network Security Configuration
- To enforce TLS on Android N and higher, add `network_security_config.xml` --> you set `cleartextTrafficPermitted` to `false`, which blocks any network requests that do not use TLS, for specific domains that you specify.