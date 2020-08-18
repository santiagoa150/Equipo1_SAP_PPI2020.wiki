

## Prototipos
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
</head>
<body>
    <table>
       <tr style="font-size: 18px;  background-color: #8EA9DB;">
           <td style="border: solid black 1px;" colspan="3">Prototipos</td>
       </tr> 
       <tr>
           <td style="border: solid black 1px;">Baja fidelidad</td>
           <td style="border: solid black 1px;">Media fidelidad</td>
           <td style="border: solid black 1px;">Alta fidelidad</td>
       </tr>
       <tr>
           <td style="border: solid black 1px;"><a style="text-decoration: none; color: black;" href="https://marvelapp.com/prototype/efjjdj0">Clic para ver</a></td>
           <td style="border: solid black 1px;"><a style="text-decoration: none; color: black;"href="https://wireframe.cc/pro/pp/151d78c57362422">Clic para ver</a></td>
           <td style="border: solid black 1px;"><a style="text-decoration: none; color: black;"href="https://marvelapp.com/prototype/5c67gc8">Clic para ver</a></td>
       </tr>
    </table>
</body>
</html>

***
## Historias de Usuario y Criterios de Aceptación.
<html lang="es">

<head>
    <meta charset="UTF-8">
    <link rel="shortcut icon" href="https://image.shutterstock.com/image-photo/white-transparent-leaf-on-mirror-260nw-1029171697.jpg" type="image/x-icon">
</head> 

<body style="margin: 0px;">
    <table>
        <tr style="font-size: 18px;  background-color: #757171;">
            <td style="border: solid black 1px;" colspan="2">Enunciado de la Historia</td>
            <td style="border: solid black 1px;" colspan="5">Criterios de Aceptación</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px; background-color: #8EA9DB;">
            <td style="border: solid black 1px;">ID</td>
            <td  style="border: solid black 1px; ">Historia de usuario          </td>
            <td style="border: solid black 1px;">Escenario</td>
            <td style="border: solid black 1px;">Criterio de Aceptación</td>
            <td style="border: solid black 1px;">Contexto</td>
            <td style="border: solid black 1px;">Evento</td>
            <td style="border: solid black 1px;">Resultado / Comportamiento esperado</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px;">
            <td style="border: solid black 1px;" rowspan="2">1</td>
            <td  style="border: solid black 1px;" rowspan="2">Como un usuario nuevo en la aplicación quiero registrar mis datos personales para ser un usuario reconocido por el sistema.</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">Registro exitoso.</td>
            <td style="border: solid black 1px;">Cuando los datos están correctamente ingresados.</td>
            <td style="border: solid black 1px;">Al presionar el botón "Registrar" se validan los datos y son guardados en una base de datos.</td>
            <td style="border: solid black 1px;">El sistema da un mensaje de bienvenida y redirige al usuario a la página principal.</td>
        </tr>
        <tr style="font-size: 14px; order: solid black 1px;">
            <td style="border: solid black 1px;">2</td>
            <td style="border: solid black 1px;">Registro no exitoso.</td>
            <td style="border: solid black 1px;">Cuando los datos no están correctamente ingresados o faltan datos.</td>
            <td style="border: solid black 1px;">Al presionar el botón "Registrar" se validan los datos y se encuentran inconsistencias.</td>
            <td style="border: solid black 1px;">El sistema muestra una alerta en los campos con información errada o incompleta.</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px;">
            <td style="border: solid black 1px;" rowspan="2">2</td>
            <td style="border: solid black 1px;" rowspan="2">Como usuario quiero poder editar mi información personal para corregir datos mal ingresados.</td>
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
            <td style="border: solid black 1px;" rowspan="2">Como usuario quiero poder ingresar a un curso sea incrustado o de la comunidad para reforzar mis conocimientos o aprender temas nuevos.</td>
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
            <td style="border: solid black 1px;">Al presionar el curso no podrá ver el contenido de este.</td>
            <td style="border: solid black 1px;">El sistema advertirá de que debe terminar o salirse de un curso iniciado para poder comenzar uno nuevo.</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px;">
            <td style="border: solid black 1px;" rowspan="2">4</td>
            <td style="border: solid black 1px;" rowspan="2">Como usuario quiero subir cursos propios de manera pública para que cualquier usuario de la aplicación pueda acceder a mi contenido.</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">Los datos requeridos para publicar el curso están completos.</td>
            <td style="border: solid black 1px;">El usuario relleno los contenidos adecuadamente.</td>
            <td style="border: solid black 1px;">Al presionar el botón "Publicar" el contenido se guardara el sistema.</td>
            <td style="border: solid black 1px;">El sistema publicara el curso en la sección de comunidad y agregara un apartado en "Cursos creados."</td>
        </tr>
        <tr style="font-size: 14px; order: solid black 1px;">
            <td style="border: solid black 1px;">2</td>
            <td style="border: solid black 1px;">Los datos requeridos para publicar el cursos no están completos..</td>
            <td style="border: solid black 1px;">El usuario no relleno los contenidos adecuadamente.</td>
            <td style="border: solid black 1px;">Al presionar el botón publicar.</td>
            <td style="border: solid black 1px;">El sistema mostrara una alerta y no permitirá publicar el curso.</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px;">
            <td style="border: solid black 1px;">5</td>
            <td style="border: solid black 1px;">Como usuario quiero guardar como borrador un curso en proceso para una mayor comodidad a la hora de crearlo.</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">El borrador tíene como mínimo su título y la materia que enfoca.</td>
            <td style="border: solid black 1px;">El usuario ingresó correctamente los datos ya mencionados.</td>
            <td style="border: solid black 1px;">Al presionar el botón "Guardar como borrador"</td>
            <td style="border: solid black 1px;">El sistema guardara el curso como un borrador y no será publicado para los demás usuarios."</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px;">
            <td style="border: solid black 1px;" rowspan="2">6</td>
            <td style="border: solid black 1px;" rowspan="2">Como usuario quiero calificar cursos de la comunidad para dar legitimidad al contenido o lo contrario.</td>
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
            <td style="border: solid black 1px;" rowspan="2">Como usuario quiero poder solucionar ejercicios o practicas integradas o de la comunidad para un mejor desarrollo de mis capacidades.</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">El usuario inicio el curso.</td>
            <td style="border: solid black 1px;">El usuario comenzó o termino el curso del cual quiere resolver los ejercicios propuestos.</td>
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
            <td style="border: solid black 1px;" rowspan="2">Como usuario quiero poder crear una clase para que mis usuarios puedan ingresar a ella y controlar el proceso de los cursos de la clase.</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">El usuario tiene espacio para crear clases.</td>
            <td style="border: solid black 1px;">El usuario podrá crear la clase sin problemas.</td>
            <td style="border: solid black 1px;">Al presionar el botón "Crear clase".</td>
            <td style="border: solid black 1px;">El sistema redirigirá al usuario al editor de clases donde podrá "Editar, eliminar y publicar" los contenidos de está.</td>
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
            <td style="border: solid black 1px;">Como usuario quiero poder compartir el Id de mi clasepara que mis alumnos puedan entrar a ella.</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">Haber creado una clase.</td>
            <td style="border: solid black 1px;">El usuario quiere compartir el Id de una clase previamente creada.</td>
            <td style="border: solid black 1px;">Al presionar el icono de la Id.</td>
            <td style="border: solid black 1px;">El sistema copiara la Id en el porta papeles para ser compartido más tarde.</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px;">
            <td style="border: solid black 1px;">10</td>
            <td style="border: solid black 1px;">Como usuario quiero poder eliminar cursos o clases previamente creados para eliminar mi contenido de la página.</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">Haber creado un curso o una clase previamente.</td>
            <td style="border: solid black 1px;">El usuario quiere borrar un curso o una clase que haya creado.</td>
            <td style="border: solid black 1px;">Al presionar el botón eliminar</td>
            <td style="border: solid black 1px;">El curso o la clase será eliminado de la base de datos del sistema.</td>
        </tr>
        <tr style="font-size: 14px; border: solid black 1px;">
            <td style="border: solid black 1px;" rowspan="4">11</td>
            <td style="border: solid black 1px;" rowspan="4">Como usuario quiero poder editar el contenido de un curso o clase para actualizar mi información en la página.</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">El usuario tiene espacio para crear clases.La clase o curso que se desea editar es pública y se quiere guardar en borrador.</td>
            <td style="border: solid black 1px;">El usuario quiere editar una clase o curso que ya ha creado anterior mente y es pública.</td>
            <td style="border: solid black 1px;">Al presionar el botón "Guardar en borrador".</td>
            <td style="border: solid black 1px;">El sistema dará a escoger al usuario sobre si "Duplicarlo en borrador o eliminar el ya creado y guardarlo como borrador. "</td>
        </tr>
        <tr style="font-size: 14px; order: solid black 1px;">
            <td style="border: solid black 1px;">2</td>
            <td style="border: solid black 1px;">La clase o curso que se desea editar no es pública y se quiere guardar en borrador.</td>
            <td style="border: solid black 1px;">El usuario quiere editar una clase o curso que haya creado con anterioridad y no es pública</td>
            <td style="border: solid black 1px;">El presionar el botón el botón "Guardar en borrador".</td>
            <td style="border: solid black 1px;">El sistema sobrescribiera los datos.</td>
        </tr>
        <tr style="font-size: 14px; order: solid black 1px;">
            <td style="border: solid black 1px;">3</td>
            <td style="border: solid black 1px;">La clase o curso que se desea editar es pública y se quiere actualizar.</td>
            <td style="border: solid black 1px;">El usuario quiere editar una clase o curso que ya ha creado anterior mente y es pública.</td>
            <td style="border: solid black 1px;">Al presionar el botón "publicar".</td>
            <td style="border: solid black 1px;">El sistema sobrescribiera los datos.</td>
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
            <td style="border: solid black 1px;">Como usuario quiero poder guardar el proceso de un curso iniciado para una mayor comodidad a la hora de aprender.</td>
            <td style="border: solid black 1px;">1</td>
            <td style="border: solid black 1px;">Haber iniciado el curso.</td>
            <td style="border: solid black 1px;">Cuando el usuario este cansado como nosotros a las 11pm con hambre y sueño corrigiendo esta actividad y con un examen al día siguiente,otra actividad faltante de media técnica y más actividades pendientes y quiera guardar un curso iniciado.</td>
            <td style="border: solid black 1px;">Al presionar el botón "Guardar".</td>
            <td style="border: solid black 1px;">El sistema guardará el proceso del curso</td>
        </tr>
    </table>
</body>
</html>

## Mapa de Historia de Usuario.
<html lang="en">
<head>
    <meta charset="UTF-8">
</head>
<body>
   <img  width="3000px" src="https://1.bp.blogspot.com/-Coe6r_R-06g/XzLkzjPUMRI/AAAAAAAAO-0/Ro9C5s4ycMkERqGGDasGlYXmyyPoqs-7ACLcBGAsYHQ/d/Diapositiva1.PNG">
</body>
</html>

### Clic para ver la imagen
<!DOCTYPE html>
<html lang="en">

[Click aca para ver](https://1.bp.blogspot.com/-Coe6r_R-06g/XzLkzjPUMRI/AAAAAAAAO-0/Ro9C5s4ycMkERqGGDasGlYXmyyPoqs-7ACLcBGAsYHQ/d/Diapositiva1.PNG)

## Cuadro de objetos OOUX
<html lang="en">
<head>
    <meta charset="UTF-8">
</head>
<body>
   <img  width="3000px" src="https://1.bp.blogspot.com/-LiUo1ovEcU0/XzLqGBgXxvI/AAAAAAAAO_M/DK65OyIm25g1xTuJ94qZn6o2WynzCZcOwCLcBGAsYHQ/d/OOUX.png">
</body>
</html>

## Flujo de tareas.
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>

<body>
    <p>Como un usuario nuevo en la aplicación quiero registrar mis datos personales para ser un usuario reconocido por el sistema.</p>
    <img src="https://1.bp.blogspot.com/-x9aH6rgnb34/XzwlVkcTx8I/AAAAAAAAPEg/hSGoNEQn2GctRetctFxYF3WVcFXf1ooCwCLcBGAsYHQ/d/Diapositiva1.PNG">
    <p>Como usuario quiero poder editar mi información personal para corregir datos mal ingresados.</p>
    <img src="https://1.bp.blogspot.com/-mwvFTp-TGhs/XzwlWm38_0I/AAAAAAAAPEs/QiCNNT2DaJgM6aIeFNsjz_7xEt1gyuUjwCLcBGAsYHQ/d/Diapositiva2.PNG">
    <p>Como usuario quiero poder ingresar a un curso sea incrustado o de la comunidad para reforzar mis conocimientos o aprender temas nuevos.</p>
    <img src="https://1.bp.blogspot.com/-mwvFTp-TGhs/XzwlWm38_0I/AAAAAAAAPEs/QiCNNT2DaJgM6aIeFNsjz_7xEt1gyuUjwCLcBGAsYHQ/d/Diapositiva3.PNG">
    <p>Como usuario quiero subir cursos propios de manera pública para que cualquier usuario de la aplicación pueda acceder a mi contenido.</p>
    <img src="https://1.bp.blogspot.com/-mwvFTp-TGhs/XzwlWm38_0I/AAAAAAAAPEs/QiCNNT2DaJgM6aIeFNsjz_7xEt1gyuUjwCLcBGAsYHQ/d/Diapositiva4.PNG">
    <p>Como usuario quiero guardar como borrador un curso en proceso para una mayor comodidad a la hora de crearlo.</p>
    <img src="https://1.bp.blogspot.com/-mwvFTp-TGhs/XzwlWm38_0I/AAAAAAAAPEs/QiCNNT2DaJgM6aIeFNsjz_7xEt1gyuUjwCLcBGAsYHQ/d/Diapositiva5.PNG">
    <p>Como usuario quiero calificar cursos de la comunidad para dar legitimidad al contenido o lo contrario.</p>
    <img src="https://1.bp.blogspot.com/-mwvFTp-TGhs/XzwlWm38_0I/AAAAAAAAPEs/QiCNNT2DaJgM6aIeFNsjz_7xEt1gyuUjwCLcBGAsYHQ/d/Diapositiva6.PNG">
    <p>Como usuario quiero poder solucionar ejercicios o practicas integradas o de la comunidad para un mejor desarrollo de mis capacidades.</p>
    <img src="https://1.bp.blogspot.com/-mwvFTp-TGhs/XzwlWm38_0I/AAAAAAAAPEs/QiCNNT2DaJgM6aIeFNsjz_7xEt1gyuUjwCLcBGAsYHQ/d/Diapositiva7.PNG">
    <p>Como usuario quiero poder crear una clase para que mis usuarios puedan ingresar a ella y controlar el proceso de los cursos de la clase.</p>
    <img src="https://1.bp.blogspot.com/-mwvFTp-TGhs/XzwlWm38_0I/AAAAAAAAPEs/QiCNNT2DaJgM6aIeFNsjz_7xEt1gyuUjwCLcBGAsYHQ/d/Diapositiva8.PNG">
    <p>Como usuario quiero poder eliminar cursos o clases previamente creados para eliminar mi contenido de la página.</p>
    <img src="https://1.bp.blogspot.com/-mwvFTp-TGhs/XzwlWm38_0I/AAAAAAAAPEs/QiCNNT2DaJgM6aIeFNsjz_7xEt1gyuUjwCLcBGAsYHQ/d/Diapositiva9.PNG">
    <p>Como usuario quiero poder editar el contenido de un curso o clase para actualizar mi información en la página.</p>
    <img src="https://1.bp.blogspot.com/-mwvFTp-TGhs/XzwlWm38_0I/AAAAAAAAPEs/QiCNNT2DaJgM6aIeFNsjz_7xEt1gyuUjwCLcBGAsYHQ/d/Diapositiva10.PNG">
    <p>Como usuario quiero poder guardar el proceso de un curso iniciado para una mayor comodidad a la hora de aprender.</p>
    <img src="https://1.bp.blogspot.com/-mwvFTp-TGhs/XzwlWm38_0I/AAAAAAAAPEs/QiCNNT2DaJgM6aIeFNsjz_7xEt1gyuUjwCLcBGAsYHQ/d/Diapositiva11.PNG">
</body>

</html>

## Validación con 5 usuarios
<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
</head>

<body>
    <table>
        <tr style="font-size: 18px;  background-color: #8EA9DB;">
            <td style="text-align: center; border: solid black 1px;" colspan="5">Validación 1</td>
        </tr>
        <tr>
            <td style="border: solid black 1px;">Nombre del usuario</td>
            <td style="border: solid black 1px;">Cargo</td>
            <td style="border: solid black 1px;">¿Soluciona el problema de forma clara?</td>
            <td style="border: solid black 1px;">¿Que sugerencias tiene?¿Es fácil de usar?</td>
            <td style="border: solid black 1px;"> Firma</td>
        </tr>
        <tr>
            <td style="border: solid black 1px;">Raúl Granda</td>
            <td style="border: solid black 1px;">Docente</td>
            <td style="border: solid black 1px;">Si</td>
            <td style="border: solid black 1px;">Que lo lleven a cabo porque es muy interesante y se entendió muy bien.
            </td>
            <td style="border: solid black 1px;"><img style="width: 200px; height: 100px;"
                    src="https://1.bp.blogspot.com/-V7IhraLeNEU/XzLQoboj2FI/AAAAAAAAO-E/EbmkAMrnrHETTRllZR0l_fKoqP14NfYoACLcBGAsYHQ/s506/Screenshot_2020-08-11-12-01-46-912_cn.wps.xiaomi.abroad.lite.jpg">
            </td>
        </tr>
        <tr style="font-size: 18px;  background-color: #8EA9DB;">
            <td style="text-align: center; border: solid black 1px;" colspan="5">Validación 2</td>
        </tr>
        <tr>
            <td style="border: solid black 1px;">Nombre del usuario</td>
            <td style="border: solid black 1px;">Cargo</td>
            <td style="border: solid black 1px;">¿Soluciona el problema de forma clara?</td>
            <td style="border: solid black 1px;">¿Que sugerencias tiene?¿Es fácil de usar?</td>
            <td style="border: solid black 1px;"> Firma</td>
        </tr>
        <tr>
            <td style="border: solid black 1px;">Dora C. Álvarez Garcia</td>
            <td style="border: solid black 1px;">Docente</td>
            <td style="border: solid black 1px;">Mediante la exploracion del prototipo se puede destacar que es de facil
                acceso, se puede pasar de un sitio a otro teniendo una ruta clara la cual finalmente pretende solucionar
                la inquietud que se tenga o la informacion que se busque.</td>
            <td style="border: solid black 1px;">Es facil de usar, hasta el momento agradable a la vista, me imagino que
                al tener el resto de informacion, imágenes, videos, enlaces sera mucho mas completo y dfinitivamente
                util para las personas que puedan acceder a el.
            </td>
            <td style="border: solid black 1px;"><img style="width: 200px; height: 100px;"
                    src="https://1.bp.blogspot.com/-YWuV_LTlA1E/XzLSQ14ZDHI/AAAAAAAAO-Q/6PlG7rJcD9ACskPpAQF2aHsqqtYIFzq3QCLcBGAsYHQ/s640/Dora.jpg">
            </td>
        </tr>
        <tr style="font-size: 18px;  background-color: #8EA9DB;">
            <td style="text-align: center; border: solid black 1px;" colspan="5">Validación 3</td>
        </tr>
        <tr>
            <td style="border: solid black 1px;">Nombre del usuario</td>
            <td style="border: solid black 1px;">Cargo</td>
            <td style="border: solid black 1px;">¿Soluciona el problema de forma clara?</td>
            <td style="border: solid black 1px;">¿Que sugerencias tiene?¿Es fácil de usar?</td>
            <td style="border: solid black 1px;"> Firma</td>
        </tr>
        <tr>
            <td style="border: solid black 1px;">Luz Edie Ruiz</td>
            <td style="border: solid black 1px;">Tutora</td>
            <td style="border: solid black 1px;">La información es clara y sencilla, vi que tiene elementos basicos que ayudan a desarrollar información de los cursos.</td>
            <td style="border: solid black 1px;">Que el curso tenga un pequeño Quiz de lo aprendido del tema que se está desarrollando al final.
            </td>
            <td style="border: solid black 1px;"><img style="width: 200px; height: 100px;"
                    src="https://1.bp.blogspot.com/-4NIOTY2MDMY/XzL72rZiTKI/AAAAAAAAO_k/Fi_SfdAvKUsFTd4qYdqNJdsCjqLFrSYRACLcBGAsYHQ/s640/IMG_20200811_150506.jpg">
            </td>
        </tr>
        <tr style="font-size: 18px;  background-color: #8EA9DB;">
            <td style="text-align: center; border: solid black 1px;" colspan="5">Validación 4</td>
        </tr>
        <tr>
            <td style="border: solid black 1px;">Nombre del usuario</td>
            <td style="border: solid black 1px;">Cargo</td>
            <td style="border: solid black 1px;">¿Soluciona el problema de forma clara?</td>
            <td style="border: solid black 1px;">¿Que sugerencias tiene?¿Es fácil de usar?</td>
            <td style="border: solid black 1px;"> Firma</td>
        </tr>
        <tr>
            <td style="border: solid black 1px;">Sebastian Areiza Montaño</td>
            <td style="border: solid black 1px;">Estudiante de decimo grado</td>
            <td style="border: solid black 1px;">Llenar más la aplicación, en estos momentos está incompleta, pero se que se le agregaran algunas cosas más.</td>
            <td style="border: solid black 1px;">El prototipo está bien, es divertido e interactivo.
            </td>
            <td style="border: solid black 1px;"><img style="width: 200px; height: 100px;"
                    src="https://1.bp.blogspot.com/-051DIEajMXQ/XzMGGRDC_bI/AAAAAAAAO_8/2OuQl5tss8cNd01df68qDxhSi6VMYUMMQCLcBGAsYHQ/d/WhatsApp%2BImage%2B2020-08-11%2Bat%2B3.56.02%2BPM.jpeg">
            </td>
        </tr>
        <tr style="font-size: 18px;  background-color: #8EA9DB;">
            <td style="text-align: center; border: solid black 1px;" colspan="5">Validación 5</td>
        </tr>
        <tr>
            <td style="border: solid black 1px;">Nombre del usuario</td>
            <td style="border: solid black 1px;">Cargo</td>
            <td style="border: solid black 1px;">¿Soluciona el problema de forma clara?</td>
            <td style="border: solid black 1px;">¿Que sugerencias tiene?¿Es fácil de usar?</td>
            <td style="border: solid black 1px;"> Firma</td>
        </tr>
        <tr>
            <td style="border: solid black 1px;">Miguel Muñoz Gomez</td>
            <td style="border: solid black 1px;">Ingeniero de proyectos</td>
            <td style="border: solid black 1px;">Si.</td>
            <td style="border: solid black 1px;">Recopilar la mayor candidad de información y si es fácil de usar.
            </td>
            <td style="border: solid black 1px;"><img style="width: 200px; height: 100px;"
                    src="https://1.bp.blogspot.com/-tVn6SbY0phs/XzwXN7VBhWI/AAAAAAAAPEE/bFkAh59q3tshxz2H2nH4fwB5LYJgj-mCQCLcBGAsYHQ/d/Diapositiva1.PNG">
            </td>
        </tr>
    </table>
</body>

</html>