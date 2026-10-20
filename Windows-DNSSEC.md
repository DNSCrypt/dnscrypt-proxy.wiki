# DNSSEC on Windows

## What is DNSSEC?

[DNSSEC](https://en.wikipedia.org/wiki/Domain_Name_System_Security_Extensions) is a DNS extension that delivers digital signatures with DNS answers. By checking the digital signature, a DNS resolver can verify that the information is identical (i.e., unmodified and complete) to the information published by the zone owner and served by an authoritative DNS server.

DNSSEC does not provide confidentiality; DNS queries and responses are not encrypted. It uses a portion of the limited space in UDP DNS packets, increasing the probability of failure when the packet size exceeds the limit.

## Unfortunate limits

Windows does not support DNSSEC validation. It uses a "security-aware" stub resolver that can distinguish between secure and non-secure responses from a recursive name server.

Therefore, **Windows must use a trusted DNS server that supports DNSSEC validation to benefit from DNSSEC.**

Reference: https://en.wikipedia.org/wiki/Domain_Name_System_Security_Extensions#Tools. Even Windows Server 2012 supports DNSSEC only when acting as a server, not as a client.

## Configuration

1. Turn on the filter

    ```
    # Server must support DNS security extensions (DNSSEC)
    require_dnssec = true
    ```

2. If you use a [backup server](https://github.com/DNSCrypt/dnscrypt-proxy/wiki/Installation-Windows#optional-configure-a-backup-server), ensure that it also supports DNSSEC.

3. Some servers support DNSSEC but do not use it by default. They use it only when requested. Choose servers that use DNSSEC by default, or disable the ones that do not.

    ```
    # Server names chosen to use
    server_names = []

    # Server names to avoid even if they match all criteria
    disabled_server_names = []
    ```

    For some people, choosing specific servers is easier.

    How do you choose `disabled_server_names`? Take https://dnscheck.tools/ as an example:

    |  | ECDSA P-256 | ECDSA P-384 | Ed25519 |
    | - | - | - | - |
    | Valid | 12345678.test-alg13.dnscheck.tools | 12345678.test-alg14.dnscheck.tools | 12345678.test-alg15.dnscheck.tools |
    | Invalid | badsig-12345678.test-alg13.dnscheck.tools | badsig-12345678.test-alg14.dnscheck.tools | badsig-12345678.test-alg15.dnscheck.tools |
    | Expired | expiredsig-12345678.test-alg13.dnscheck.tools | expiredsig-12345678.test-alg14.dnscheck.tools | expiredsig-12345678.test-alg15.dnscheck.tools |
    | Missing | nosig-12345678.test-alg13.dnscheck.tools | nosig-12345678.test-alg14.dnscheck.tools | nosig-12345678.test-alg15.dnscheck.tools |

    `12345678` represents your client ID.

    Turn on your query log (`query_log` section), and then check the logs, to make sure:
    1. Queries for the first row pass. There must be one successful query for each column.
    2. Queries for all other rows fail. Disable any servers that pass but should fail.
