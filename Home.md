# UNQUE Sistema para la asignación de cupos - Frontend

## Stack tecnológico
 [React](https://reactjs.org/)+ [TypeScript](https://www.typescriptlang.org/) + [Grommet](https://v2.grommet.io/)

## Páginas
### Inicio de sesión
![Screenshot 2022-05-06 at 17-06-53 React App](https://user-images.githubusercontent.com/12208934/167211767-e3c051ac-d329-49e7-aee8-3343cf89f896.png)

### Registro de Alumno
![Screenshot 2022-05-06 at 17-07-11 React App](https://user-images.githubusercontent.com/12208934/167211807-88b072be-764b-4fe2-bcf8-2157af8e28b1.png)
 En el registro se valida el DNI ingresado sea sólo numérico y un mínimo de 6 caracteres para usuario y contraseña.

_**IMPORTANTE:**_ El registro de administradores no está contemplado aún, ya que se necesita documentación valide la identidad para otorgar accesos elevados sobre la plataforma.

### Ver Solicitud
![Pantalla Ver Solicitud](https://user-images.githubusercontent.com/28201895/170772043-d388dd33-e02b-4d37-8e2d-50a61e271d8e.png)
Pantalla que muestra una solicitud, la utiliza un alumno para ver el estado de ella. Precondición: Alumno debe tener una solicitud.

### Crear Solicitud
![Pantalla Crear Solicitud](https://user-images.githubusercontent.com/28201895/170772063-290bc863-70d5-4dc9-95bb-a22a6dddcde7.png)
Pantalla con el formulario de una solicitud. El alumno elige las comisiones de las materia según la carrera. Al seleccionar una carrera, se muestran sus materias. Al clickear Solicitar se redirige a la pantalla Ver Solicitud, informando si la creación fue exitosa o no. Se completa el formulario exitosamente si se eligió al menos una comisión y no se eligieron mas de 6 materias.

## Responsiveness nativa
![Recording 2022-05-06 at 17 18 04](https://user-images.githubusercontent.com/12208934/167211092-cee73e6f-1396-4f21-a2d7-e4e7b904bc10.gif)
