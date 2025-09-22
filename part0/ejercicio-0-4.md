```mermaid
sequenceDiagram
participant browser
participant server

Note right of browser: El usuario escribe una nota y hace clic en "Save".
browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note
activate server
Note left of server: El servidor recibe los datos del formulario<br/>(contenido de la nota).
server-->>browser: 302 Found (Redirección a /notes)
deactivate server

Note right of browser: El navegador sigue la redirección<br/>y vuelve a cargar la página de notas.

browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/notes
activate server
server-->>browser: HTML document
deactivate server

browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.css
activate server
server-->>browser: the css file
deactivate server

browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.js
activate server
server-->>browser: the JavaScript file
deactivate server

Note right of browser: El navegador comienza a ejecutar el JavaScript<br/>que solicita los datos JSON.

browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/data.json
activate server
server-->>browser: [{ "content": "La nueva nota", "date": "2025-09-22" }, ... ]
deactivate server

Note right of browser: El navegador ejecuta la función que renderiza las notas, <br/>incluyendo la nueva nota.
```