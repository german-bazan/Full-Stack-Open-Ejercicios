```mermaid
sequenceDiagram
participant browser
participant server

browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/spa
activate server
server-->>browser: HTML document
deactivate server

browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.css
activate server
server-->>browser: the css file
deactivate server

browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/spa.js
activate server
server-->>browser: the JavaScript file (SPA logic)
deactivate server

Note right of browser: El navegador comienza a ejecutar el JavaScript<br/>que solicita los datos JSON.

browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/data.json
activate server
server-->>browser: [{ "content": "SPA is fun!", "date": "2025-09-22" }, ... ]
deactivate server

Note right of browser: El navegador ejecuta la función que renderiza las notas<br/>en la página sin recargarla.

Note right of browser: El usuario puede crear una nueva nota. El código JS<br/>maneja el envío del formulario.

browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa
activate server
Note left of server: El servidor recibe la nota en formato JSON<br/>y la guarda.
server-->>browser: 201 Created
deactivate server

Note right of browser: El navegador no recarga la página.<br/>El código JavaScript agrega la nueva nota a la vista.
```