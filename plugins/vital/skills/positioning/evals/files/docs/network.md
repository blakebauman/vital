# Network

## Through the proxy

Ordinary sessions go from the engineer's laptop to the proxy, and from the proxy to the database. Open port 5432 or 3306 from the proxy's subnet to each database. Nothing else needs a route to the database.

## Direct connections

Some sessions go from the laptop to the database without passing through the proxy. Allow the VPN range to reach the database port, and install Latchkey's certificate authority on the database so that it accepts Latchkey's certificates:

- **Postgres:** add the authority to `ssl_ca_file` and a `hostssl … cert` line to `pg_hba.conf`.
- **MySQL:** set `ssl_ca` and create the emergency role with `REQUIRE ISSUER`.

Latchkey manages the certificates. Revoking one takes effect when the database next reloads its revocation list, every five minutes by default.

## Private endpoints

The proxy can reach databases through AWS PrivateLink, GCP Private Service Connect and Azure Private Link. Give the endpoint's hostname when you add the database.

## Ports

| From | To | Port | Why |
| --- | --- | --- | --- |
| Laptop | Proxy | 6432 | Sessions |
| Laptop | Control service | 443 | Requests, CLI |
| Proxy | Database | 5432, 3306 | Sessions |
| Proxy | Object storage | 443 | Recordings |
| VPN range | Database | 5432, 3306 | Direct connections |
