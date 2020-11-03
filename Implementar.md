# Prototipo Frontend en React

https://learnwithus-a70yb1drk.vercel.app/

# Modelo entidad relación
![](https://1.bp.blogspot.com/-G8PNMeEi7aM/X1Q5jzs5BFI/AAAAAAAAPQw/EObnlQla_CU0jyr6KEOxuh7NnnQBQ20gQCLcBGAsYHQ/s16000/Ppi%2BModelo%2BEntidad%2BRelaci%25C3%25B3n.png)

# Servicios Backend a implementar

<html lang="es">
<body>
    <table>
        <tr>
            <td colspan="4">Nombre: Iniciar sesión</td>
        </tr>
        <tr>
            <td colspan="4">Objetivo: Si el usuario está registrado, tiene la oportunidad de ingresar al sistema para acceder a todo el contenido de la plataforma.</td>
        </tr>
        <tr>
            <td>Método</td>
            <td>Url</td>
            <td>Parámetros</td>
            <td>Datos</td>
        </tr>
        <tr>
            <td>GET</td>
            <td>/:usuario</td>
            <td><p>{</p>
                <p>“UserName”: String</p>
                <p>}</p>
                </td>
            <td><p>{</p>
                <p>“Nombre”: String,</p>
                <p>“Apellido”: String,</p>
                <p>“UserName”: "String,</p>
                <p>“Correo”: String,</p>
                <p>“Edad”: Int,</p>
                <p>“FechaN”: Date,</p>
                <p>“Sexo”: String,</p>
                <p>“Contraseña”: String,</p>
                <p>“Id”: Int,</p>
                <p>“Image”: String</p>
               <p>}</p>
               </td>
        </tr>
    </table>
</body>
</html>
<html lang="es">
<body>
    <table>
        <tr>
            <td colspan="4">Nombre: Actualización de estado.</td>
        </tr>
        <tr>
            <td colspan="4">Objetivo: Cuando el usuario inicia sesión o cierra sesión, se debe actualizar el estado para que así no pueda ingresar des otro dispositivo. </td>
        </tr>
        <tr>
            <td>Método</td>
            <td>Url</td>
            <td>Parámetros</td>
            <td>Datos</td>
        </tr>
        <tr>
            <td>PUT</td>
            <td>
                <p>/</p>
                <p>/Perfíl</p>
            </td>
            <td><p>{</p>
                <p>“Estado”: String</p>
                <p>}</p>
                </td>
            <td><p>{</p>
                <p>“Status”: string</p>
               <p>}</p>
               </td>
        </tr>
    </table>
</body>
</html>
<html lang="es">
<body>
    <table>
        <tr>
            <td colspan="4">Nombre: Registro</td>
        </tr>
        <tr>
            <td colspan="4">Objetivo: El usuario tiene la opción de Registrarse en la plataforma para hacer uso de los servicios del sistema.</td>
        </tr>
        <tr>
            <td>Método</td>
            <td>Url</td>
            <td>Parámetros</td>
            <td>Datos</td>
        </tr>
        <tr>
            <td>POST</td>
            <td>
                <p>/</p>
            </td>
            <td><p>{</p>
                <p>“Nombre": String</p>
                <p>“Apellido": String</p>
                <p>“UserName": String</p>
                <p>“Correo": String</p>
                <p>“Edad": Int</p>
                <p>“FechaN": Date</p>
                <p>“Sexo": String</p>
                <p>“Contraseña": String</p>
                <p>}</p>
                </td>
            <td><p>{</p>
                <p>“Status”: string</p>
               <p>}</p>
               </td>
        </tr>
    </table>
</body>
</html>