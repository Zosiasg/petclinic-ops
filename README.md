# petclinic-ops

## Architektura ruchu (Reverse Proxy)

Droga żądania HTTP:
`przeglądarka` -> `port 8091 (127.0.0.1:8091)` -> `Nginx (burger-proxy:80)` -> `burger-petclinic:8080`
