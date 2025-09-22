```mermaid
sequenceDiagram
    participant User
    participant Browser
    participant Server

    User->>Browser: Navegar a https://studies.cs.helsinki.fi/exampleapp/spa

    Browser->>Server: GET /exampleapp/spa
    Server-->>Browser: Envía la página HTML principal
    Server-->>Browser: Envía el archivo JavaScript (spa.js)

    Note right of Browser: El navegador analiza el HTML y ejecuta spa.js.

    Browser->>Server: GET /exampleapp/data.json
    Note right of Browser: spa.js solicita las notas como datos JSON.

    Server-->>Browser: Envía datos JSON de las notas existentes

    Note right of Browser: spa.js usa la API del DOM para renderizar las notas en la página.
```