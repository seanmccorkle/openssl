
# Create Self-Signed Certificate with CA

```
1) openssl genrsa -out rootCA.key 4096
2) openssl req -x509 -new -nodes -key rootCA.key -sha256 -days 3650 -out rootCA.crt
3) openssl genrsa -out server.key 2048
4) openssl req -new -key server.key -out server.csr
5) openssl x509 -req -in server.csr -CA rootCA.crt -CAkey rootCA.key -CAcreateserial -out server.crt -days 365 -sha256
```
