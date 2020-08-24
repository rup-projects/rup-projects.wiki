[variaciones en interfaz cambio especificación](#duda1)

[Envio de menajes ente modelos](#duda2)

[colaboradores en diagramas de analisis](#duda3)

[Drag&Drop diagrama analisis](#duda4)

[subsecuencia OpenIteration VS showIteration](#duda5)


***


### duda1

* ¿Sigue siendo correcta la especificacion de caso de uso, respecto a las interfaces UI y el flujo del usuario si por ejemplo

en la especificacion de caso de uso CloseActivity tenemos:

<img src="https://user-images.githubusercontent.com/16058725/90982113-4dec2280-e565-11ea-8148-12798fcb0939.png" width="50%" height="50%" alt="some_text">

* Si al final el flujo del usuario para closeActivity

1. Posicionarse sobre la actividad a cerrar, click derecho sobre actividad
2. Seleccionar en el menu que aparece entre varias opciones CloseActivity
3. Aparece el dialogo para cerrar actividad

<img src="https://user-images.githubusercontent.com/16058725/90982534-e4214800-e567-11ea-8fd6-2363f44ba031.png" width="50%" height="50%" alt="some_text">

* ¿ Se puede conciderar como un nuevo estado, cuando se abre el menu con el click derecho desde el que permitimos diferentes acciones al usuario, que sin posicionarse en una actividad concreta no permitiamos? 

<img src="https://user-images.githubusercontent.com/16058725/90982705-2ac37200-e569-11ea-8ef7-0ac6e2bf74f5.png" width="35%" height="35%" alt="some_text">



***


### duda2

¿En los diagramas de colaboracion : ejemplo modelo **Discipline** recupera sus **Actividades**, seria 

![image](https://user-images.githubusercontent.com/16058725/91075129-e229b880-e63d-11ea-804c-55d151d2b4da.png)

![image](https://user-images.githubusercontent.com/16058725/91075513-7b58cf00-e63e-11ea-84ac-38cf668bd988.png)
![image](https://user-images.githubusercontent.com/16058725/91075520-7e53bf80-e63e-11ea-9929-d8e6dece6640.png)


En el ejemplo vemos que la vista quiere pintar los mensajes del chat, por eso mediante el modelo Chat accede a sus mensajes y hace un getMessages()

Chat.getMessages()
![image](https://user-images.githubusercontent.com/16058725/90978239-9e0abb00-e54c-11ea-9daa-0973e44a40a4.png)


Seria correcto que un Modelo Discipline lanzara mensajes a ActivityDAO para obtener las actividades? o Discpline --> ActivityDAO (siguiendo nuestro modelo de dominio)
![image](https://user-images.githubusercontent.com/16058725/90978263-dc07df00-e54c-11ea-811b-ea7676d452a5.png)

Mi forma de interpretarlo es que el modelo Iteración lanza un mensaje getDisciplines() para recuperar sus disciplines, y luego a cada Discipline le pediria los datos que necesitara. 

![image](https://user-images.githubusercontent.com/16058725/90978598-5174af00-e54f-11ea-8521-c0bf929b5555.png)



***


### duda3

¿En los diagramas de colaboracion : si un caso de uso tiene include otra subsecuencia, hay que especificar los mensajes que lanza esa subseccuencia?

Aqui se pone el colaborador y y ya esta
![image](https://user-images.githubusercontent.com/16058725/90978694-f0011000-e54f-11ea-9e70-e9479cc5efb3.png)

Mi idea es hacer algo similar : 
![image](https://user-images.githubusercontent.com/16058725/90978739-49693f00-e550-11ea-9483-00374d359d5b.png)



***


### duda4

* Si la vista conoce a la actividad que información obtiene de ella? 
* Tambien si pasamos el memberID al controlador en que momento se lo asignamos a la actividad, para posteriormente hacer el patch() 
* Si al controldador le pasamos el activityId, cuando recupera el modelo activity correspondiente a ese id, para poder pasarselo al patch()
![image](https://user-images.githubusercontent.com/16058725/90981810-5f342f80-e563-11ea-8883-ce2de0af9f4f.png)

* Propuesta donde la vista no conoce al modelo, reutilizando el assignActivityToMember() que trabaja con los IDs.
* Mi duda es siendo Drag&Drop, en este diagrama habria que añadir todos los mensajes que lanza la vista IterationView para poder pintar ese dashboard() ?
![image](https://user-images.githubusercontent.com/16058725/90981756-1b412a80-e563-11ea-818d-4a0d1b3e7d9e.png)

* Propuesta donde la vista si conoce el modelo, y me abstaigo de usar IDs. En la vista a Activity se le settea directamente el objeto miembro, y al controlador se le pasa ese objeto y este se encarga de actualizar esa actividad en la colección de Actividades. 

![image](https://user-images.githubusercontent.com/16058725/91072007-29617a80-e639-11ea-85de-c20710a735d3.png)
 

***


### duda5

Tenemos el caso de uso OpenIteration, que se encarga de preguntar al usuario que casos de uso quiere que tenga esa iteracion si se abre por primera vez, o mostrar la informacion de la iteración. 

<img src="https://user-images.githubusercontent.com/16058725/90983298-55172e80-e56d-11ea-89c5-4d8b68066c6b.png" width="50%" height="50%" alt="some_text">

<img src="https://user-images.githubusercontent.com/16058725/90983328-85f76380-e56d-11ea-817f-5040c473fab7.png" width="25%" height="25%" alt="some_text">

* Si despues de los casos de uso assignActivity, CloseActivity, SplitActivity, tenemos que volver a pintar la iteración al final. 
Si reutilizamos el caso de uso OpenIteration

<img src="https://user-images.githubusercontent.com/16058725/90983364-da9ade80-e56d-11ea-8da4-a8d17749cd5e.png" width="100%" height="100%" alt="some_text">

* Si reutilizamos el caso de uso OpenIteration, lo que me chiria un poco es que aun que la otra parte del caso de uso nunca se ejecutaria, sigue estando alli, y eso significa que el controlador OpenIteration() va a tener metodos relacionados con seleccionarCasos de uso para la iteración que solo se usen desde una de las vistas. 

* Si lo anterior es cierto, seria mejor crear una nueva subsecuencia que solo sea la parte de pintar la iteracion "showIteration" y que sea esa parte que se reutilice 

<img src="https://user-images.githubusercontent.com/16058725/90983482-de7b3080-e56e-11ea-910b-4b7f12328a43.png" width="40%" height="100%" alt="some_text">

<img src="https://user-images.githubusercontent.com/16058725/90983516-1a15fa80-e56f-11ea-8207-dfa5a67f435d.png" width="40%" height="40%" alt="some_text">
<img src="https://user-images.githubusercontent.com/16058725/90983520-1da98180-e56f-11ea-82a6-6f66b3a19d20.png" width="40%" height="40%" alt="some_text">

