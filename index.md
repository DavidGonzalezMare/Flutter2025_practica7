![Union europea](./images/union_europea.jpeg)  ![Generalitat](./images/generalitat.jpeg) ![Mare Nostrum](./images/mare_nostrum.png)

<br>
<br>

# Práctica 7. Persistencia con Floor

En esta práctica vamos a realizar una evolución de la app que hemos desarrollado en la segunda parte del tema 7, aquella en la que mostramos, utilizando la librería **Floor** una lista de alumnos (students).

Debemos recordar que para poder utilizar **Floor** debemos ejecutar nuestra aplicación en un dispositivo Android, o bien en un emulador.

<br>

## Comienzo de la aplicación

Os recomiendo, antes de empezar la práctica, realizar también los pasos que se detallan en el tema para desarrollar la aplicación de planetas y comenzar de esa manera a entender los conceptos relacionados con la librería Floor (entidad, DAO, creación de la BD...).

Para empezar nuestra práctica debemos seguir los pasos que se detallan en el apartado 6 del tema en el que desarrollamos la aplicación de estudiantes:

- Configurar dependencias.
- Crear la entidad Student.
- Crear el DAO.
- Crear la BD.
- Generar el código.
- Crear el repositorio.
- Crear el provider.
- Crear la interfaz.

Tendremos como resultado una aplicación en la que podremos ir introduciendo alumnos con su nombre y su edad:

![App inicial](./images/imagen01.png)

<br>

## Editar datos de estudiante

A continuación,  en la práctica, se pide al alumno que amplie la aplicación para permitir editar los datos de un estudiante.

Al hacer click sobre uno de los estudiantes (podemos envolver con el widget `GestureDetector`):

![Click](./images/imagen02.png)

pasaremos a una nueva pantalla donde tendremos un formulario que nos permitirá editar los valores del nombre y la edad del estudiante:

![Editar 1](./images/imagen03.png)

Si pulsamos **Cancelar**, lógicamente volveremos a la pantalla inicial sin hacer ningún cambio.

En el botón **Aceptar**, en primer lugar debemos comprobar si hay algún error en los datos:

![Editar 2](./images/imagen04.png)

![Editar 3](./images/imagen05.png)

Cuando los datos sean correctos, al pulsar **Aceptar**, actualizaremos los datos del estudiante en la base de datos, y volveremos a la pantalla inicial:

![Editar 4](./images/imagen06.png)

![Inicial](./images/imagen07.png)

<br>

## Indicaciones para realizar el apartado anterior

A continuación os doy alguna indicación de código que os puede ayudar a la hora de realizar lo pedido.

- Método `copyWith` en `student_entity`:

Vamos a añadir un nuevo método en `student_entity` llamado `copyWith` que nos permitirá crear un nuevo objeto de tipo `Student` cuando lo necesitemos que será una copia cambiando únicamente los miembros que queramos.

En `student_entity` añadimos:

```dart
  // Esto lo añadimos para poder hacer la copia al editar
  Student copyWith({
    int? id, // ¡no lo cambies al editar!
    String? name,
    int? age,
  }) {
    return Student(
      id: id ?? this.id,
      name: name ?? this.name,
      age: age ?? this.age,
    );
  }
```

De esta manera si en algún momento necesitamos crear un nuevo estudiante en el que únicamente cambie el nombre y la edad, pero mantenga el id, haremos:

```dart
Student newStudent = student.copyWith(name: nombre, age: edad);
```

- Añadimos el actualizar en el DAO

En la clase `StudentDao` añadiremos el método que nos permitirá actualizar un estudiante.

```dart
  @update
  Future<int> updateStudent(Student student);
```

Para actualizar le pasaremos un objeto de tipo estudiante con el mismo id (clave principal) y los nuevos datos.

Lógicamente, al igual que con el resto de métodos del DAO, tendremos que poner el método correspondiente en el **repositorio** y en el **provider**.

<br>

Realizando la práctica hasta este punto **ya estaría aprobada**.

<br>

## Trabajando con imágenes. Llamamos al navegador

Vamos a modificar nuestra aplicación para que cada estudiante pueda tener una **imagen asociada**.

La idea es que cuando elijamos para editar nuestro estudiante, aparezca una imagen dentro de un contenedor, así como la url correspondiente a esa imagen dentro de un `TextField`, que podremos nosotros cambiar abriendo el navegador, eligiendo la url de una imagen y copiándola a nuestro `TextField`.

![Editar1](./images/imagen08.png)

Vamos a ver los **pasos** para poder realizar esta ampliación.

En primer lugar os recomiendo que "desinstaléis" la app que hemos hecho en el apartado anterior, ya que nuestra tabla de estudiantes va a cambiar al tener un campo más. Al desinstalar empezamos con una BD nueva y nos evitamos el problema de tener que migrar.

### Añadir el nuevo campo a la entidad.

En la clase Student añadimos el nuevo campo donde guardaremos la url de la imagen:

```dart
  ...

  @ColumnInfo(name: 'urlImage')
  final String? urlImage;   // Podemos no tener imagen

  // También lo añaidmos al constructor.
  const Student({this.id, required this.name, required this.age, this.urlImage});

  ...

```

Es posible que necesitemos cambiar también el `copyWith`.

### Volvemos a generar el archivo floor `app_database.g.dart`.

Lo hacemos volviendo a ejecutar en el terminal:

```
dart run build_runner build
```

o bien regenerando:

```
dart run build_runner watch
```

### Modificación de la interfaz (pantalla edición estudiante)

**El alumno debe modificar** la pantalla donde tenemos el formulario de edición de datos para que tenga una apariencia similar a la siguiente:

![Editar Modificado](./images/imagen09.png)

Para la imagen podemos utilizar un `Container` del tamaño que nos apetezca con un `decoration: BoxDecoration` en el que pongamos una imagen que tendrá la imagen de la url que tenga el estudiante, o bien una imagen genérica si el estudiante no tiene imagen (null o ""). También con un SizeBox con una imagen dentro, a la manera como hicimos con las comarcas.

También podéis utilizar para la imagen un `CircleAvatar`.

Además nuestro formulario tendrá un `TextField` (o `TextFormField`) en el que aparecerá, si lo tiene, la dirección url de la imagen, y que después podremos rellenar "a mano" con la url que elijamos.

### Abrir el navegador para elegir la imagen.

A la hora de elegir la url para la imagen, tenéis dos opciones: abrir como usuario el navegador en otra pantalla en el dispositivo en el que ejecutéis la app, o bien abrir ese mismo navegador desde nuestro código.

Una vez elegida la imagen, copiaremos como usuario (copy-paste) su url y la pegaremos en el TextField de nuestra app.

Para poder **abrir el navegador desde nuestra aplicación** instalaremos el paquete `url_launcher`:

```
flutter pub get url_launcher
```

El widget imagen que tenemos lo rodearemos con un GestureDetector, de manera que cuando el usuario haga click en la imagen llamaremos al navegador con la siguiente función:

```dart
  // Abrir google en el navegador.
  // Necesitamos instalar el paquete url_launcher
  Future<void> _abrirNavegador() async {
    final uri = Uri.parse("https://www.google.com/");

    await launchUrl(uri, mode: LaunchMode.externalApplication);
  }
```

Cuando el usuario haya abierto el navegador web buscará la imagen que le apetezca, copiará su url y "a mano" la pegará en el TextField de la aplicación.

En ese momento aparecerá la imagen en el Container de la pantalla y cuando guardemos los datos del estudiante se guardará la url en la tabla de la BD.

<br>

## Posibles mejoras

### Imagen en la lista

Una mejora que podemos implementar fácilmente es mostrar en nuestra lista de estudiantes la imagen perteneciente a cada uno de ellos:

![Lista con imágenes](./images/imagen10.png)

<br>

### Eliminar estudiante desde edición

Podemos añadir un IconButton en la ventana de edición que nos permita borrar un estudiante, preguntando si estamos seguros.

![Lista con imágenes](./images/imagen11.png)

### Mejorar Cancelar Edición

Si el usuario pulsa Cancelar en la pantalla de Edición y ha habido cambios respecto al estudiante en la BD, le avisaremos y podrá volver a edición o bien descartar esos cambios.

![Descartar](./images/imagen12.png)

<hr>

## Entrega de la práctica

Recordad hacer `flutter clean` para la entrega.

![Rubrica](./images/imagen13.png)




