[Envio de menajes ente modelos](#duda2)

[colaboradores en diagramas de analisis](#duda3)


### duda2

¿En los diagramas de colaboracion : ejemplo modelo Discipline optione sus Actividades, seria Discipline --> ActivityDAO? o Discipline --> Activity  : getActivities()

En el ejemplo vemos que la vista quiere pintar los mensajes del chat, por eso mediante el modelo Chat accede a sus mensajes y hace un getMessages()

Chat.getMessages()
![image](https://user-images.githubusercontent.com/16058725/90978239-9e0abb00-e54c-11ea-9daa-0973e44a40a4.png)


Seria correcto que un Modelo Discipline lanzara mensajes a ActivityDAO para obtener las actividades? o Discpline --> ActivityDAO (siguiendo nuestro modelo de dominio)
![image](https://user-images.githubusercontent.com/16058725/90978263-dc07df00-e54c-11ea-811b-ea7676d452a5.png)

Mi forma de interpretarlo es que el modelo Iteración lanza un mensaje getDisciplines() para recuperar sus disciplines, y luego a cada Discipline le pediria los datos que necesitara. 

![image](https://user-images.githubusercontent.com/16058725/90978598-5174af00-e54f-11ea-8521-c0bf929b5555.png)


### duda3

¿En los diagramas de colaboracion : si un caso de uso tiene include otra subsecuencia, hay que especificar los mensajes que lanza esa subseccuencia?

Aqui se pone el colaborador y y ya esta
![image](https://user-images.githubusercontent.com/16058725/90978694-f0011000-e54f-11ea-9e70-e9479cc5efb3.png)

Mi idea es hacer algo similar : 
![image](https://user-images.githubusercontent.com/16058725/90978739-49693f00-e550-11ea-9483-00374d359d5b.png)



