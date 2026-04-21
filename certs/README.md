Place your Redis Insight HTTPS files in this folder:

- `certificate.cer`
- `certificate.key`

Important:

- Redis Insight expects the certificate in PEM format.
- The private key should match the certificate and also be PEM formatted.
- These files are mounted read-only into the container at `/certs`.
