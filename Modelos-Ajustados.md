Sobre los modelos de arquitectura. Se plantean los siguientes cambios:


1. Tener solo un microservicio que actue como BFF. Con el objetivo de reducir la dificultad opererativa del sistema 
2. Se debe aplicar las tacticas de disponibilidad de healtcheck y monitor. En este caso se usara cloudwatch. Esto con el fin de lograr tener una mejor deteccion de fallas y en menor tiempo.
3. Se plantea usar una BD de DynamoDB, y dejar un modelo de datos desentralizado. Por lo que se va a mantener el mismo modelo de datos con la diferencia en que se denormalizara el esquema. Esto nos lleva a que el las operaciones que sean transaccionales se debe implementar un patron Saga. Para esto usaremos orquestracion desde el BFF 

![Diagrama en blanco - Página 2](https://github.com/user-attachments/assets/eb2d9dc8-8cad-4fc3-a55f-9d4c3efdfad1)
![Diagrama en blanco - Página 1](https://github.com/user-attachments/assets/f6839235-c22d-4483-b57c-30d5bc320ff2)
