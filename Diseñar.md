## Prototipo sucio o de baja fidelidad.
https://marvelapp.com/prototype/efjjdj0

## Prototipo media fidelidad.
https://wireframe.cc/pro/pp/151d78c57362422

## Historias de Usuario y Criterios de Aceptación.
<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
</head>

<body>
    
    <table>
        <tr style="font-size: 18px;  background-color: #757171;">
            <td style="border: solid black 1px;" colspan="5">Enunciado de la Historia</td>
            <td style="border: solid black 1px;" colspan="4">Criterios de Aceptación</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px; background-color: #8EA9DB">
            <td style="border: solid black 1px;">ID</td>
            <td style="border: solid black 1px;">Rol</td>
            <td style="border: solid black 1px;">Característica / Funcionalidad</td>
            <td style="border: solid black 1px;">Razón / Resultado</td>
            <td style="border: solid black 1px;">Escenario</td>
            <td style="border: solid black 1px;">Criterio de Aceptación</td>
            <td style="border: solid black 1px;">Contexto</td>
            <td style="border: solid black 1px;">Evento</td>
            <td style="border: solid black 1px;">Resultado / Comportamiento esperado</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px;">
            <td style="border: solid black 1px;" rowspan="2">1</td>
            <td style="border: solid black 1px;" rowspan="2">Como un usuario nuevo en la aplicación.</td>
            <td style="border: solid black 1px;" rowspan="2">Quiero registrar mis datos personales.</td>
            <td style="border: solid black 1px;" rowspan="2">Para ser un usuario reconocido por el sistema.</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">Registro exitoso.</td>
            <td style="border: solid black 1px;">Cuando los datos estan correctamenta ingresados.</td>
            <td style="border: solid black 1px;">Al presionar el botón "Registrar" se validan los datos y son guardados en una base de datos.</td>
            <td style="border: solid black 1px;">El sistema da un mensaje de bienvenida y redirige al usuario a la página principal.</td>
        </tr>
        <tr style="font-size: 14px; order: solid black 1px;">
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">Registro no exitoso.</td>
            <td style="border: solid black 1px;">Cuando los datos no estan correctamenta ingresados o faltán datos.</td>
            <td style="border: solid black 1px;">Al presionar el botón "Registrar" se validan los datos y se encuentran inconsistencias.</td>
            <td style="border: solid black 1px;">El sistema muestra una alerta en los campos con información errada o incompleta.</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px;">
            <td style="border: solid black 1px;" rowspan="2">2</td>
            <td style="border: solid black 1px;" rowspan="2">Como usuario.</td>
            <td style="border: solid black 1px;" rowspan="2">Quiero poder editar mi información personal.</td>
            <td style="border: solid black 1px;" rowspan="2">Para corregír datos mal ingresados.</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">Dato por cambiar bien ingresado.</td>
            <td style="border: solid black 1px;">Cuando el campo editado cumple los requisitos del sistema.</td>
            <td style="border: solid black 1px;">Al presionar "guardar" el campo editara los datos</td>
            <td style="border: solid black 1px;">El sistema muestra los datos editados y actualiza la base de datos.</td>
        </tr>
        <tr style="font-size: 14px; order: solid black 1px;">
            <td style="border: solid black 1px;">2</td>
            <td style="border: solid black 1px;">Dato por cambiar mal ingresado.</td>
            <td style="border: solid black 1px;">Cuando el campo editado no cumple los requisitos del sistema.</td>
            <td style="border: solid black 1px;">Al presionar "guardar" el sistema no guardara los datos.</td>
            <td style="border: solid black 1px;">El sistema muestra una alerta en los campos con información errada o incompleta.</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px;">
            <td style="border: solid black 1px;" rowspan="2">3</td>
            <td style="border: solid black 1px;" rowspan="2">Como usuario.</td>
            <td style="border: solid black 1px;" rowspan="2">Quiero poder ingresar a un curso sea incrustado o de la comunidad.</td>
            <td style="border: solid black 1px;" rowspan="2">Para reforzar mis conocimientos o aprender temas nuevos.</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">El usuario tiene espacio de cursos iniciados.</td>
            <td style="border: solid black 1px;">El usuario podrá ingresar sin problemas.</td>
            <td style="border: solid black 1px;">Al Presionar en el curso para ver el contenido de este.</td>
            <td style="border: solid black 1px;">Puede entrar al curso sin inconvenientes.</td>
        </tr>
        <tr style="font-size: 14px; order: solid black 1px;">
            <td style="border: solid black 1px;">2</td>
            <td style="border: solid black 1px;">El usuario no tiene espacio para cursos..</td>
            <td style="border: solid black 1px;">El usuario no puede ingresar a un curso debido a que no tiene espacios.</td>
            <td style="border: solid black 1px;">Al presioar el curso no podrá ver el contenido de este.</td>
            <td style="border: solid black 1px;">El sistema advertira de que debe terminar o salirse de un curso iniciado para poder comenzar uno nuevo.</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px;">
            <td style="border: solid black 1px;" rowspan="2">4</td>
            <td style="border: solid black 1px;" rowspan="2">Como usuario.</td>
            <td style="border: solid black 1px;" rowspan="2">Quiero subir cursos propios de manera pública.</td>
            <td style="border: solid black 1px;" rowspan="2">Para que cualquier usuario de la aplicación pueda acceder a mi contenido.</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">Los datos requeridos para públicar el curso están completos.</td>
            <td style="border: solid black 1px;">El usuario relleno los contenidos adecuadamente.</td>
            <td style="border: solid black 1px;">Al presionar el botón "Publicar" el contenido se guardara el sistema.</td>
            <td style="border: solid black 1px;">El sistema publicara el curso en la sección de comunidad y agregara un apartado en "Cursos creados."</td>
        </tr>
        <tr style="font-size: 14px; order: solid black 1px;">
            <td style="border: solid black 1px;">2</td>
            <td style="border: solid black 1px;">Los datos requeridos para públicar el cursos no están completos..</td>
            <td style="border: solid black 1px;">El usuario no relleno los contenidos adecuadamente.</td>
            <td style="border: solid black 1px;">Al presionar el bóton publicar.</td>
            <td style="border: solid black 1px;">El sistema mostrara una alerta y no permitira públicar el curso.</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px;">
            <td style="border: solid black 1px;">5</td>
            <td style="border: solid black 1px;">Como usuario.</td>
            <td style="border: solid black 1px;">Quiero guardar como borrador un curso en proceso.</td>
            <td style="border: solid black 1px;">Para una mayor comodidad a la hora de crearlo.</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">El borrador tíene como mínimo su título y la materia que enfoca.</td>
            <td style="border: solid black 1px;">El usuario ingresó correctamente los datos ya mencionados.</td>
            <td style="border: solid black 1px;">Al presionar el botón "Guardar como borrador"</td>
            <td style="border: solid black 1px;">El sistema guardara el curso como un borrador y no será publicado para los demás usuarios."</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px;">
            <td style="border: solid black 1px;" rowspan="2">6</td>
            <td style="border: solid black 1px;" rowspan="2">Como usuario.</td>
            <td style="border: solid black 1px;" rowspan="2">Quiero calificar cursos de la comunidad.</td>
            <td style="border: solid black 1px;" rowspan="2">Para dar legitimidad al contenido o lo contrario</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">El usuario ya termino el curso.</td>
            <td style="border: solid black 1px;">El usuario terminó el curso que desea calificar.</td>
            <td style="border: solid black 1px;">Al presionar en "enviar calificación".".</td>
            <td style="border: solid black 1px;">El sistema enviará una alerta y no guardara el dato."</td>
        </tr>
        <tr style="font-size: 14px; order: solid black 1px;">
            <td style="border: solid black 1px;">2</td>
            <td style="border: solid black 1px;">El usuario no ha iniciado el curso.</td>
            <td style="border: solid black 1px;">El usuario no ha iniciado el curso que desea calificar.</td>
            <td style="border: solid black 1px;">Al presionar en "enviar calificación".</td>
            <td style="border: solid black 1px;">El sistema enviará una alerta y no guardara el dato.</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px;">
            <td style="border: solid black 1px;" rowspan="2">7</td>
            <td style="border: solid black 1px;" rowspan="2">Como usuario.</td>
            <td style="border: solid black 1px;" rowspan="2">Quiero poder solucionar ejercicios o practicas integradas o de la comunidad.</td>
            <td style="border: solid black 1px;" rowspan="2">Para un mejor desarrollo de mis capacidades.</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">El usuario inicio el curso.</td>
            <td style="border: solid black 1px;">El usuario comenzo o termino el curso del cual quiere resolver los ejercicios propuestos.</td>
            <td style="border: solid black 1px;">Al ingresar en los ejercicios propuestos.</td>
            <td style="border: solid black 1px;">El usuario mostrará la información y podrá solucionarlos correctamente.</td>
        </tr>
        <tr style="font-size: 14px; order: solid black 1px;">
            <td style="border: solid black 1px;">2</td>
            <td style="border: solid black 1px;">El usuario no ha iniciado el curso</td>
            <td style="border: solid black 1px;">El usuario no ha iniciado un curso del cual quiere resolver los ejercicios propuestos.</td>
            <td style="border: solid black 1px;">Al presionar "Ejercicios propuestos".</td>
            <td style="border: solid black 1px;">El sistema le indicará que debe comenzar el curso antes de realizar los ejercicios propuestos.</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px;">
            <td style="border: solid black 1px;" rowspan="2">8</td>
            <td style="border: solid black 1px;" rowspan="2">Como usuario.</td>
            <td style="border: solid black 1px;" rowspan="2">Quiero poder crear una clase.</td>
            <td style="border: solid black 1px;" rowspan="2">Para que mis usuarios puedan ingresar a ella y controlar el proceso de los cursos de la clase.</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">El usuario tiene espacio para crear clases.</td>
            <td style="border: solid black 1px;">El usuario podrá crear la clase sin problemas.</td>
            <td style="border: solid black 1px;">Al presionar el botón "Crear clase"..</td>
            <td style="border: solid black 1px;">El sistema redirigira al usuario al editor de clases donde podrá "Editar, eliminar y públicar" los contenidos de está.</td>
        </tr>
        <tr style="font-size: 14px; order: solid black 1px;">
            <td style="border: solid black 1px;">2</td>
            <td style="border: solid black 1px;">El usuario no tiene espacio para crear clases.</td>
            <td style="border: solid black 1px;">El usuario no podrá crear la clase.</td>
            <td style="border: solid black 1px;">Al presionar el botón "Crear clase".</td>
            <td style="border: solid black 1px;">El sistema enviará una alerta.</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px;">
            <td style="border: solid black 1px;">9</td>
            <td style="border: solid black 1px;">Como usuario.</td>
            <td style="border: solid black 1px;">Quiero poder compartir el Id de mi clase.</td>
            <td style="border: solid black 1px;">Para que mis alumnos puedan entrar a ella.</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">Haber creado una clase.</td>
            <td style="border: solid black 1px;">El usuario quiere compartir el Id de una clase previamente creada.</td>
            <td style="border: solid black 1px;">Al presionar el icono de la Id.</td>
            <td style="border: solid black 1px;">El sistema copiara la Id en el portapapeles para ser compartido más tarde.</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px;">
            <td style="border: solid black 1px;">10</td>
            <td style="border: solid black 1px;">Como usuario.</td>
            <td style="border: solid black 1px;">Quiero poder eliminir cursos o clases previamete creados.</td>
            <td style="border: solid black 1px;">Para eliminar mi contendio de la página</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">Haber creado un curso o una clase previamente.</td>
            <td style="border: solid black 1px;">El usuario quiere borrar un curso o una clase que haya creado.</td>
            <td style="border: solid black 1px;">Al presionar el botón eliminar</td>
            <td style="border: solid black 1px;">El curso o la clase será eliminado de la base de datos del sistema.</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px;">
            <td style="border: solid black 1px;" rowspan="4">11</td>
            <td style="border: solid black 1px;" rowspan="4">Como usuario.</td>
            <td style="border: solid black 1px;" rowspan="4">Quiero poder editar el contenido de un curso o clase</td>
            <td style="border: solid black 1px;" rowspan="4">Para actualizar mi información en la página.</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">El usuario tiene espacio para crear clases.La clase o curso que se desea editar es pública y se quiere guardar en borrador.</td>
            <td style="border: solid black 1px;">El usuario quiere editar una clase o curso que ya ha creado anterior mente y es pública.</td>
            <td style="border: solid black 1px;">Al presionar el botón "Guardar en borrador".</td>
            <td style="border: solid black 1px;">El sistema dara a escoger al usuario sobre si "Duplicarlo en borrador o eliminar el ya creado y guardarlo como borrador. "</td>
        </tr>
        <tr style="font-size: 14px; order: solid black 1px;">
            <td style="border: solid black 1px;">2</td>
            <td style="border: solid black 1px;">La clase o curso que se desea editar no es pública y se quiere guardar en borrador.</td>
            <td style="border: solid black 1px;">El usuario quiere editar una clase o curso que haya creado con anterioridad y no es pública</td>
            <td style="border: solid black 1px;">El presionar el bóton el botón "Guardar en borrador".</td>
            <td style="border: solid black 1px;">El sistema sobreescribira los datos.</td>
        </tr>
        <tr style="font-size: 14px; order: solid black 1px;">
            <td style="border: solid black 1px;">3</td>
            <td style="border: solid black 1px;">La clase o curso que se desea editar es pública y se quiere actualizar.</td>
            <td style="border: solid black 1px;">El usuario quiere editar una clase o curso que ya ha creado anterior mente y es pública.</td>
            <td style="border: solid black 1px;">Al presionar el botón "publicar".</td>
            <td style="border: solid black 1px;">El sistema sobreescribira los datos.</td>
        </tr>
        <tr style="font-size: 14px; order: solid black 1px;">
            <td style="border: solid black 1px;">4</td>
            <td style="border: solid black 1px;">La clase o curso que se desea editar no es pública y se quiere publicar.</td>
            <td style="border: solid black 1px;">El usuario quiere editar una clase o curso que haya creado con anterioridad y no es pública</td>
            <td style="border: solid black 1px;">Al presionar el botón "publicar"</td>
            <td style="border: solid black 1px;">El sistema cambiara el estado de la clase o curso a público.</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px;">
            <td style="border: solid black 1px;">12</td>
            <td style="border: solid black 1px;">Como usuario.</td>
            <td style="border: solid black 1px;">Quiero poder guardar el proceso de un curso iniciado.</td>
            <td style="border: solid black 1px;">Para una mayor comodidad a la hora de aprender.</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">Haber iniciado el curso.</td>
            <td style="border: solid black 1px;">Cuando el usuario este cansado como nosotros a las 11pm con hambre y sueño corregiendo esta actividad y con un examen al día siguiente,otra actividad faltante de media técnica y más actividades pendientes y quiera guardar un curso iniciado.</td>
            <td style="border: solid black 1px;">Al presionar el botón "Guarduar".</td>
            <td style="border: solid black 1px;">El sistema guardará el proceso del curso</td>
        </tr>

    </table>
</body>

</html><!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
</head>

<body>
    
    <table>
        <tr style="font-size: 18px;  background-color: #757171;">
            <td style="border: solid black 1px;" colspan="5">Enunciado de la Historia</td>
            <td style="border: solid black 1px;" colspan="4">Criterios de Aceptación</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px; background-color: #8EA9DB">
            <td style="border: solid black 1px;">ID</td>
            <td style="border: solid black 1px;">Rol</td>
            <td style="border: solid black 1px;">Característica / Funcionalidad</td>
            <td style="border: solid black 1px;">Razón / Resultado</td>
            <td style="border: solid black 1px;">Escenario</td>
            <td style="border: solid black 1px;">Criterio de Aceptación</td>
            <td style="border: solid black 1px;">Contexto</td>
            <td style="border: solid black 1px;">Evento</td>
            <td style="border: solid black 1px;">Resultado / Comportamiento esperado</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px;">
            <td style="border: solid black 1px;" rowspan="2">1</td>
            <td style="border: solid black 1px;" rowspan="2">Como un usuario nuevo en la aplicación.</td>
            <td style="border: solid black 1px;" rowspan="2">Quiero registrar mis datos personales.</td>
            <td style="border: solid black 1px;" rowspan="2">Para ser un usuario reconocido por el sistema.</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">Registro exitoso.</td>
            <td style="border: solid black 1px;">Cuando los datos estan correctamenta ingresados.</td>
            <td style="border: solid black 1px;">Al presionar el botón "Registrar" se validan los datos y son guardados en una base de datos.</td>
            <td style="border: solid black 1px;">El sistema da un mensaje de bienvenida y redirige al usuario a la página principal.</td>
        </tr>
        <tr style="font-size: 14px; order: solid black 1px;">
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">Registro no exitoso.</td>
            <td style="border: solid black 1px;">Cuando los datos no estan correctamenta ingresados o faltán datos.</td>
            <td style="border: solid black 1px;">Al presionar el botón "Registrar" se validan los datos y se encuentran inconsistencias.</td>
            <td style="border: solid black 1px;">El sistema muestra una alerta en los campos con información errada o incompleta.</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px;">
            <td style="border: solid black 1px;" rowspan="2">2</td>
            <td style="border: solid black 1px;" rowspan="2">Como usuario.</td>
            <td style="border: solid black 1px;" rowspan="2">Quiero poder editar mi información personal.</td>
            <td style="border: solid black 1px;" rowspan="2">Para corregír datos mal ingresados.</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">Dato por cambiar bien ingresado.</td>
            <td style="border: solid black 1px;">Cuando el campo editado cumple los requisitos del sistema.</td>
            <td style="border: solid black 1px;">Al presionar "guardar" el campo editara los datos</td>
            <td style="border: solid black 1px;">El sistema muestra los datos editados y actualiza la base de datos.</td>
        </tr>
        <tr style="font-size: 14px; order: solid black 1px;">
            <td style="border: solid black 1px;">2</td>
            <td style="border: solid black 1px;">Dato por cambiar mal ingresado.</td>
            <td style="border: solid black 1px;">Cuando el campo editado no cumple los requisitos del sistema.</td>
            <td style="border: solid black 1px;">Al presionar "guardar" el sistema no guardara los datos.</td>
            <td style="border: solid black 1px;">El sistema muestra una alerta en los campos con información errada o incompleta.</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px;">
            <td style="border: solid black 1px;" rowspan="2">3</td>
            <td style="border: solid black 1px;" rowspan="2">Como usuario.</td>
            <td style="border: solid black 1px;" rowspan="2">Quiero poder ingresar a un curso sea incrustado o de la comunidad.</td>
            <td style="border: solid black 1px;" rowspan="2">Para reforzar mis conocimientos o aprender temas nuevos.</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">El usuario tiene espacio de cursos iniciados.</td>
            <td style="border: solid black 1px;">El usuario podrá ingresar sin problemas.</td>
            <td style="border: solid black 1px;">Al Presionar en el curso para ver el contenido de este.</td>
            <td style="border: solid black 1px;">Puede entrar al curso sin inconvenientes.</td>
        </tr>
        <tr style="font-size: 14px; order: solid black 1px;">
            <td style="border: solid black 1px;">2</td>
            <td style="border: solid black 1px;">El usuario no tiene espacio para cursos..</td>
            <td style="border: solid black 1px;">El usuario no puede ingresar a un curso debido a que no tiene espacios.</td>
            <td style="border: solid black 1px;">Al presioar el curso no podrá ver el contenido de este.</td>
            <td style="border: solid black 1px;">El sistema advertira de que debe terminar o salirse de un curso iniciado para poder comenzar uno nuevo.</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px;">
            <td style="border: solid black 1px;" rowspan="2">4</td>
            <td style="border: solid black 1px;" rowspan="2">Como usuario.</td>
            <td style="border: solid black 1px;" rowspan="2">Quiero subir cursos propios de manera pública.</td>
            <td style="border: solid black 1px;" rowspan="2">Para que cualquier usuario de la aplicación pueda acceder a mi contenido.</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">Los datos requeridos para públicar el curso están completos.</td>
            <td style="border: solid black 1px;">El usuario relleno los contenidos adecuadamente.</td>
            <td style="border: solid black 1px;">Al presionar el botón "Publicar" el contenido se guardara el sistema.</td>
            <td style="border: solid black 1px;">El sistema publicara el curso en la sección de comunidad y agregara un apartado en "Cursos creados."</td>
        </tr>
        <tr style="font-size: 14px; order: solid black 1px;">
            <td style="border: solid black 1px;">2</td>
            <td style="border: solid black 1px;">Los datos requeridos para públicar el cursos no están completos..</td>
            <td style="border: solid black 1px;">El usuario no relleno los contenidos adecuadamente.</td>
            <td style="border: solid black 1px;">Al presionar el bóton publicar.</td>
            <td style="border: solid black 1px;">El sistema mostrara una alerta y no permitira públicar el curso.</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px;">
            <td style="border: solid black 1px;">5</td>
            <td style="border: solid black 1px;">Como usuario.</td>
            <td style="border: solid black 1px;">Quiero guardar como borrador un curso en proceso.</td>
            <td style="border: solid black 1px;">Para una mayor comodidad a la hora de crearlo.</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">El borrador tíene como mínimo su título y la materia que enfoca.</td>
            <td style="border: solid black 1px;">El usuario ingresó correctamente los datos ya mencionados.</td>
            <td style="border: solid black 1px;">Al presionar el botón "Guardar como borrador"</td>
            <td style="border: solid black 1px;">El sistema guardara el curso como un borrador y no será publicado para los demás usuarios."</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px;">
            <td style="border: solid black 1px;" rowspan="2">6</td>
            <td style="border: solid black 1px;" rowspan="2">Como usuario.</td>
            <td style="border: solid black 1px;" rowspan="2">Quiero calificar cursos de la comunidad.</td>
            <td style="border: solid black 1px;" rowspan="2">Para dar legitimidad al contenido o lo contrario</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">El usuario ya termino el curso.</td>
            <td style="border: solid black 1px;">El usuario terminó el curso que desea calificar.</td>
            <td style="border: solid black 1px;">Al presionar en "enviar calificación".".</td>
            <td style="border: solid black 1px;">El sistema enviará una alerta y no guardara el dato."</td>
        </tr>
        <tr style="font-size: 14px; order: solid black 1px;">
            <td style="border: solid black 1px;">2</td>
            <td style="border: solid black 1px;">El usuario no ha iniciado el curso.</td>
            <td style="border: solid black 1px;">El usuario no ha iniciado el curso que desea calificar.</td>
            <td style="border: solid black 1px;">Al presionar en "enviar calificación".</td>
            <td style="border: solid black 1px;">El sistema enviará una alerta y no guardara el dato.</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px;">
            <td style="border: solid black 1px;" rowspan="2">7</td>
            <td style="border: solid black 1px;" rowspan="2">Como usuario.</td>
            <td style="border: solid black 1px;" rowspan="2">Quiero poder solucionar ejercicios o practicas integradas o de la comunidad.</td>
            <td style="border: solid black 1px;" rowspan="2">Para un mejor desarrollo de mis capacidades.</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">El usuario inicio el curso.</td>
            <td style="border: solid black 1px;">El usuario comenzo o termino el curso del cual quiere resolver los ejercicios propuestos.</td>
            <td style="border: solid black 1px;">Al ingresar en los ejercicios propuestos.</td>
            <td style="border: solid black 1px;">El usuario mostrará la información y podrá solucionarlos correctamente.</td>
        </tr>
        <tr style="font-size: 14px; order: solid black 1px;">
            <td style="border: solid black 1px;">2</td>
            <td style="border: solid black 1px;">El usuario no ha iniciado el curso</td>
            <td style="border: solid black 1px;">El usuario no ha iniciado un curso del cual quiere resolver los ejercicios propuestos.</td>
            <td style="border: solid black 1px;">Al presionar "Ejercicios propuestos".</td>
            <td style="border: solid black 1px;">El sistema le indicará que debe comenzar el curso antes de realizar los ejercicios propuestos.</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px;">
            <td style="border: solid black 1px;" rowspan="2">8</td>
            <td style="border: solid black 1px;" rowspan="2">Como usuario.</td>
            <td style="border: solid black 1px;" rowspan="2">Quiero poder crear una clase.</td>
            <td style="border: solid black 1px;" rowspan="2">Para que mis usuarios puedan ingresar a ella y controlar el proceso de los cursos de la clase.</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">El usuario tiene espacio para crear clases.</td>
            <td style="border: solid black 1px;">El usuario podrá crear la clase sin problemas.</td>
            <td style="border: solid black 1px;">Al presionar el botón "Crear clase"..</td>
            <td style="border: solid black 1px;">El sistema redirigira al usuario al editor de clases donde podrá "Editar, eliminar y públicar" los contenidos de está.</td>
        </tr>
        <tr style="font-size: 14px; order: solid black 1px;">
            <td style="border: solid black 1px;">2</td>
            <td style="border: solid black 1px;">El usuario no tiene espacio para crear clases.</td>
            <td style="border: solid black 1px;">El usuario no podrá crear la clase.</td>
            <td style="border: solid black 1px;">Al presionar el botón "Crear clase".</td>
            <td style="border: solid black 1px;">El sistema enviará una alerta.</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px;">
            <td style="border: solid black 1px;">9</td>
            <td style="border: solid black 1px;">Como usuario.</td>
            <td style="border: solid black 1px;">Quiero poder compartir el Id de mi clase.</td>
            <td style="border: solid black 1px;">Para que mis alumnos puedan entrar a ella.</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">Haber creado una clase.</td>
            <td style="border: solid black 1px;">El usuario quiere compartir el Id de una clase previamente creada.</td>
            <td style="border: solid black 1px;">Al presionar el icono de la Id.</td>
            <td style="border: solid black 1px;">El sistema copiara la Id en el portapapeles para ser compartido más tarde.</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px;">
            <td style="border: solid black 1px;">10</td>
            <td style="border: solid black 1px;">Como usuario.</td>
            <td style="border: solid black 1px;">Quiero poder eliminir cursos o clases previamete creados.</td>
            <td style="border: solid black 1px;">Para eliminar mi contendio de la página</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">Haber creado un curso o una clase previamente.</td>
            <td style="border: solid black 1px;">El usuario quiere borrar un curso o una clase que haya creado.</td>
            <td style="border: solid black 1px;">Al presionar el botón eliminar</td>
            <td style="border: solid black 1px;">El curso o la clase será eliminado de la base de datos del sistema.</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px;">
            <td style="border: solid black 1px;" rowspan="4">11</td>
            <td style="border: solid black 1px;" rowspan="4">Como usuario.</td>
            <td style="border: solid black 1px;" rowspan="4">Quiero poder editar el contenido de un curso o clase</td>
            <td style="border: solid black 1px;" rowspan="4">Para actualizar mi información en la página.</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">El usuario tiene espacio para crear clases.La clase o curso que se desea editar es pública y se quiere guardar en borrador.</td>
            <td style="border: solid black 1px;">El usuario quiere editar una clase o curso que ya ha creado anterior mente y es pública.</td>
            <td style="border: solid black 1px;">Al presionar el botón "Guardar en borrador".</td>
            <td style="border: solid black 1px;">El sistema dara a escoger al usuario sobre si "Duplicarlo en borrador o eliminar el ya creado y guardarlo como borrador. "</td>
        </tr>
        <tr style="font-size: 14px; order: solid black 1px;">
            <td style="border: solid black 1px;">2</td>
            <td style="border: solid black 1px;">La clase o curso que se desea editar no es pública y se quiere guardar en borrador.</td>
            <td style="border: solid black 1px;">El usuario quiere editar una clase o curso que haya creado con anterioridad y no es pública</td>
            <td style="border: solid black 1px;">El presionar el bóton el botón "Guardar en borrador".</td>
            <td style="border: solid black 1px;">El sistema sobreescribira los datos.</td>
        </tr>
        <tr style="font-size: 14px; order: solid black 1px;">
            <td style="border: solid black 1px;">3</td>
            <td style="border: solid black 1px;">La clase o curso que se desea editar es pública y se quiere actualizar.</td>
            <td style="border: solid black 1px;">El usuario quiere editar una clase o curso que ya ha creado anterior mente y es pública.</td>
            <td style="border: solid black 1px;">Al presionar el botón "publicar".</td>
            <td style="border: solid black 1px;">El sistema sobreescribira los datos.</td>
        </tr>
        <tr style="font-size: 14px; order: solid black 1px;">
            <td style="border: solid black 1px;">4</td>
            <td style="border: solid black 1px;">La clase o curso que se desea editar no es pública y se quiere publicar.</td>
            <td style="border: solid black 1px;">El usuario quiere editar una clase o curso que haya creado con anterioridad y no es pública</td>
            <td style="border: solid black 1px;">Al presionar el botón "publicar"</td>
            <td style="border: solid black 1px;">El sistema cambiara el estado de la clase o curso a público.</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px;">
            <td style="border: solid black 1px;">12</td>
            <td style="border: solid black 1px;">Como usuario.</td>
            <td style="border: solid black 1px;">Quiero poder guardar el proceso de un curso iniciado.</td>
            <td style="border: solid black 1px;">Para una mayor comodidad a la hora de aprender.</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">Haber iniciado el curso.</td>
            <td style="border: solid black 1px;">Cuando el usuario este cansado como nosotros a las 11pm con hambre y sueño corregiendo esta actividad y con un examen al día siguiente,otra actividad faltante de media técnica y más actividades pendientes y quiera guardar un curso iniciado.</td>
            <td style="border: solid black 1px;">Al presionar el botón "Guarduar".</td>
            <td style="border: solid black 1px;">El sistema guardará el proceso del curso</td>
        </tr>

    </table>
</body>

</html>
## Mapa de Historia de Usuario.

## Prototipo de alta fidelidad.
https://marvelapp.com/prototype/5c67gc8
