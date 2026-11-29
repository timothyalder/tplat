# DNS

Week 7 covered DNS — zones, domains and delegation — and resolving a name by hand from the root with `dig`.

## Zones and domains

A domain is a delegated chunk of the DNS namespace. A zone is the set of resource records actually served by one set of name servers — it can cover a whole domain or only part of it, with the rest delegated to other zones.

## Reading an FQDN

In `www.anu.edu.au.`, `.au` is the country-code TLD and `edu` is a second-level domain — generic, but not top-level. In `www.gov.`, `.gov` is a generic TLD. You can't tell from the name alone which label is the hostname. `www` is the obvious guess, but the way to know is to look up an A record — if a name has an address, it's a host you can connect to.

A name like `cbs.anu.edu.au` can be both a host and a domain at once: it can have its own A record and also have names registered beneath it.

## Resolving from the root

Normally your computer asks a recursive resolver, which does the whole walk for you and caches the results. Authoritative name servers won't recurse — they only answer one level down. To resolve a name yourself:

1. Get the address of a root server from the root hints file. The root `.` has its own 13 named name servers.
1. Ask a root server for the `au` name servers, without recursion:

    ```
    dig @<root-server-ip> +norecurse +tcp au ns
    ```

1. The answer lists the `.au` name servers, and the additional section carries glue records with their IP addresses.
1. Swap in one of those addresses and ask for the next level (`edu.au`), then `anu.edu.au`, and so on until you reach the name you want.

`nslookup` is the quick way to just get the final IPv4 or IPv6 address.
