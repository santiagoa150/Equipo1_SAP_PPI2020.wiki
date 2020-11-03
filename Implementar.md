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
<html lang="es">
<body>
    <table>
        <tr>
            <td colspan="4">Nombre: Actualizar información de Usuario</td>
        </tr>
        <tr>
            <td colspan="4">Objetivo: Desde el perfil el usuario tiene la opción de actualizar la información que anteriormente había ingresado.</td>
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
                <p>/Perfíl</p>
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
        </tr>
    </table>
</body>
</html>
<html lang="es">
<body>
    <table>
        <tr>
            <td colspan="4">Nombre: Actualizar imagen de perfil	</td>
        </tr>
        <tr>
            <td colspan="4">Objetivo: Desde el perfil el usuario tiene la opción de cambiar su imagen de perfil.</td>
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
                <p>/Perfíl</p>
            </td>
            <td><p>{</p>
                <p>“Image”: String</p>
                <p>}</p>
                </td>
            <td><p>{</p>
                <p>“Status”: string</p>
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
            <td colspan="4">Nombre: Traer cursos</td>
        </tr>
        <tr>
            <td colspan="4">Objetivo: Se usa para mostrar todos los cursos de la página integrados y comunidad dependiendo de la categoría ingresada.</td>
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
                <p>/Integrados</p>
            </td>
            <td><p>{</p>
                <p>“categoria”: string,</p>
                <p>“materia”: string,</p>
                <p>“fecha_c”: date,</p>
                <p>“titulo”: string,</p>
                <p>}</p>
                </td>
            <td><p>{</p>
                <p>“id”: Int,</p>
                <p>“materia”: string,</p>
                <p>“tematica”: date,</p>
                <p>“titulo”: string,</p>
                <p>“logo”: string,</p>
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
            <td colspan="4">Nombre: Traer Curso</td>
        </tr>
        <tr>
            <td colspan="4">Objetivo: Se usa para mostrar el contenido de un curso sea integrado o de la comunidad.</td>
        </tr>
        <tr>
            <td>Método</td>
            <td>Url</td>
            <td>Parámetros</td>
            <td>Datos</td>
        </tr>
        <tr>
            <td>GET</td>
            <td>
                <p>/Curso/:id</p>
            </td>
            <td><p>{</p>
                <p>“id”: Int,</p>
                <p>}</p>
                </td>
            <td><p>{</p>
                <p>“id”: Int,</p>
                <p>“titulo”: string,</p>
                <p>“materia”: string,</p>
                <p>“tematica”: date,</p>
                <p>“logo”: string,</p>
                <p>“contenido_t”: string,</p>
                <p>“contenido_d”: string,</p>
                <p>“contenido_e”: string,</p>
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
            <td colspan="4">Nombre: Usuario inicia un curso.</td>
        </tr>
        <tr>
            <td colspan="4">Objetivo: Se usa para agregar en la base de datos cuando el usuario inicia un curso sea integrado o de la comunidad.</td>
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
                <p>/Curso/:id</p>
            </td>
            <td><p>{</p>
                <p>“id_usuario”: Int,</p>
                <p>“id_curso”: Int</p>
                <p>}</p>
                </td>
            <td><p>{</p>
                <p>“status”: string</p>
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
            <td colspan="4">Nombre: Guardar información de un curso.</td>
        </tr>
        <tr>
            <td colspan="4">Objetivo: Se usa para guardar los procesos de un curso iniciado.</td>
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
                <p>/misCursos/:id</p>
            </td>
            <td><p>{</p>
                <p>“id_usuario”: Int,</p>
                <p>“id_curso”: Int</p>
                <p>}</p>
                </td>
            <td><p>{</p>
                <p>“valoracion”: int</p>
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
            <td colspan="4">Nombre: Traer cursos iniciados.</td>
        </tr>
        <tr>
            <td colspan="4">Objetivo: Se usa para mostrar todos los cursos iniciados en la pantalla de mis cursos.</td>
        </tr>
        <tr>
            <td>Método</td>
            <td>Url</td>
            <td>Parámetros</td>
            <td>Datos</td>
        </tr>
        <tr>
            <td>GET</td>
            <td>
                <p>/misCursos</p>
            </td>
            <td><p>{</p>
                <p>“id_usuario”: Int,</p>
                <p>}</p>
                </td>
            <td><p>{</p>
                <p>“id_curso”: Int</p>
                <p>“titulo”: string</p>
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
            <td colspan="4">Nombre: Traer cursos creados.</td>
        </tr>
        <tr>
            <td colspan="4">Objetivo: Se usa para mostrar todos los cursos creados en la pantalla de mis cursos.</td>
        </tr>
        <tr>
            <td>Método</td>
            <td>Url</td>
            <td>Parámetros</td>
            <td>Datos</td>
        </tr>
        <tr>
            <td>GET</td>
            <td>
                <p>/misCursos</p>
            </td>
            <td><p>{</p>
                <p>“id_creador”: Int,</p>
                <p>}</p>
                </td>
            <td><p>{</p>
                <p>“id_curso”: Int</p>
                <p>“titulo”: string</p>
                <p>“tematica”: string</p>
                <p>“materia”: string</p>
                <p>“logo”: string</p>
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
            <td colspan="4">Nombre: Traer clases creadas.</td>
        </tr>
        <tr>
            <td colspan="4">Objetivo: Se usa para mostrar todos las clases que ha creado un usuario.</td>
        </tr>
        <tr>
            <td>Método</td>
            <td>Url</td>
            <td>Parámetros</td>
            <td>Datos</td>
        </tr>
        <tr>
            <td>GET</td>
            <td>
                <p>/Clases</p>
            </td>
            <td><p>{</p>
                <p>“id_creador”: Int,</p>
                <p>}</p>
                </td>
            <td><p>{</p>
                <p>“id_clase”: Int</p>
                <p>“titulo”: string</p>
                <p>“cont_usuarios”: Int</p>
                <p>“fecha_c”: date</p>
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
            <td colspan="4">Nombre: Traer clases en las que se participa.</td>
        </tr>
        <tr>
            <td colspan="4">Objetivo: Se usa para mostrar todos las clases que ha creado un usuario.</td>
        </tr>
        <tr>
            <td>Método</td>
            <td>Url</td>
            <td>Parámetros</td>
            <td>Datos</td>
        </tr>
        <tr>
            <td>GET</td>
            <td>
                <p>/Clases</p>
            </td>
            <td><p>{</p>
                <p>“id_usuario”: Int,</p>
                <p>}</p>
                </td>
            <td><p>{</p>
                <p>“id_clase”: Int</p>
                <p>“titulo”: string</p>
                <p>“cont_usuarios”: Int</p>
                <p>“fecha_c”: date</p>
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
            <td colspan="4">Nombre: Crear clase.</td>
        </tr>
        <tr>
            <td colspan="4">Objetivo: Se usa para crear una clase.</td>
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
                <p>/Clases</p>
            </td>
            <td><p>{</p>
                <p>“id_creador”: Int,</p>
                <p>“titulo”: String</p>
                <p>}</p>
                </td>
            <td><p>{</p>
                <p>“Status”: string,</p>
                <p>“id_clase”: Int</p>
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
            <td colspan="4">Nombre: Agregar usuarios de una clase.</td>
        </tr>
        <tr>
            <td colspan="4">Objetivo: Se usa para agregar usuarios a una clase, dependiendo de su Id.</td>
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
                <p>/Clases</p>
            </td>
            <td><p>{</p>
                <p>“id_usuario”: Int,</p>
                <p>“id_clase”: Int</p>
                <p>}</p>
                </td>
            <td><p>{</p>
                <p>“Status”: string,</p>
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
            <td colspan="4">Nombre: Crear un curso.</td>
        </tr>
        <tr>
            <td colspan="4">Objetivo: Se usa para crear un curso.</td>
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
                <p>/CrearCurso</p>
            </td>
            <td><p>{</p>
                <p>“id_creador”: Int,</p>
                <p>“id_clase”: Int</p>
                <p>“título”: string</p>
                <p>“tematica”: string</p>
                <p>“materia”: string</p>
                <p>“logo”: string</p>
                <p>“contenido_t”: string</p>
                <p>“contenido_d”: string</p>
                <p>“contenido_e”: string</p>
                <p>}</p>
                </td>
            <td><p>{</p>
                <p>“Status”: string,</p>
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
            <td colspan="4">Nombre: Actualizar información de un curso.</td>
        </tr>
        <tr>
            <td colspan="4">Objetivo: Se usa para actualizar la información de un curso creado.</td>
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
                <p>/CrearCurso</p>
            </td>
            <td><p>{</p>
                <p>“id_clase”: Int</p>
                <p>“título”: string</p>
                <p>“tematica”: string</p>
                <p>“materia”: string</p>
                <p>“logo”: string</p>
                <p>“contenido_t”: string</p>
                <p>“contenido_d”: string</p>
                <p>“contenido_e”: string</p>
                <p>}</p>
                </td>
            <td><p>{</p>
                <p>“Status”: string,</p>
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
            <td colspan="4">Nombre: Borrar un curso.</td>
        </tr>
        <tr>
            <td colspan="4">Objetivo: Se usa para borrar un curso creado.</td>
        </tr>
        <tr>
            <td>Método</td>
            <td>Url</td>
            <td>Parámetros</td>
            <td>Datos</td>
        </tr>
        <tr>
            <td>DELETE</td>
            <td>
                <p>/misCursos</p>
            </td>
            <td><p>{</p>
                <p>“id_curso”: Int</p>
                <p>}</p>
                </td>
            <td><p>{</p>
                <p>“Status”: string,</p>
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
            <td colspan="4">Nombre: Borrar un clase.</td>
        </tr>
        <tr>
            <td colspan="4">Objetivo: Se usa para borrar una clase creada.</td>
        </tr>
        <tr>
            <td>Método</td>
            <td>Url</td>
            <td>Parámetros</td>
            <td>Datos</td>
        </tr>
        <tr>
            <td>DELETE</td>
            <td>
                <p>/Clase/:id</p>
            </td>
            <td><p>{</p>
                <p>“id_curso”: Int</p>
                <p>“id_creador”: Int</p>
                <p>}</p>
                </td>
            <td><p>{</p>
                <p>“Status”: string,</p>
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
            <td colspan="4">Nombre: Información de una clase.</td>
        </tr>
        <tr>
            <td colspan="4">Objetivo: Se usa para mostrar la información de una clase dentro de la clase.</td>
        </tr>
        <tr>
            <td>Método</td>
            <td>Url</td>
            <td>Parámetros</td>
            <td>Datos</td>
        </tr>
        <tr>
            <td>GET</td>
            <td>
                <p>/Clase/:id</p>
            </td>
            <td><p>{</p>
                <p>“id_clase”: Int</p>
                <p>}</p>
                </td>
            <td><p>{</p>
                <p>“id_clase”: Int</p>
                <p>“titulo”: string</p>
                <p>“cant_participantes”: Int</p>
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
            <td colspan="4">Nombre: Mostrar participantes de una clase.</td>
        </tr>
        <tr>
            <td colspan="4">Objetivo: Se usa para mostrar todos los participantes de una clase.</td>
        </tr>
        <tr>
            <td>Método</td>
            <td>Url</td>
            <td>Parámetros</td>
            <td>Datos</td>
        </tr>
        <tr>
            <td>GET</td>
            <td>
                <p>/Clase/:id</p>
            </td>
            <td><p>{</p>
                <p>“id_clase”: Int</p>
                <p>}</p>
                </td>
            <td><p>{</p>
                <p>“id_usuario”: Int</p>
                <p>“nombre”: string</p>
                <p>“apellido”: string</p>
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
            <td colspan="4">Nombre: Mostrar cursos de una clase.</td>
        </tr>
        <tr>
            <td colspan="4">Objetivo: Se usa para mostrar todos los cursos de una clase.</td>
        </tr>
        <tr>
            <td>Método</td>
            <td>Url</td>
            <td>Parámetros</td>
            <td>Datos</td>
        </tr>
        <tr>
            <td>GET</td>
            <td>
                <p>/Clase/:id</p>
            </td>
            <td><p>{</p>
                <p>“id_clase”: Int</p>
                <p>}</p>
                </td>
            <td><p>{</p>
                <p>“id_curso”: Int</p>
                <p>“titulo”: string</p>
                <p>“tematica”: string</p>
                <p>“materia”: string</p>
                <p>“logo”: string</p>
               <p>}</p>
               </td>
        </tr>
    </table>
</body>
</html>