Este controlador es el encargado de manejar toda la lógica de los usuarios.

1. **/register**
1. **/user/login**
1. **/user/logout**

# Register
De la entidad del usuario los campos obligatorios son:
email, password, el resto de campos son opcionales.
`interface mUser {
    id: number;
    email: string;
    hash: string;
    salt: string;
    name: string;
    permissions: number;
    lastlogin: Date;
    fcreated: Date;
    fupdate: Date;
}`

# Login
Los campos requeridos son: email y password.

