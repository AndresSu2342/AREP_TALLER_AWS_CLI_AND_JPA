# Talleres AWS-CLI y JPA
Este repositorio contiene el código y la documentación para completar dos talleres: el taller de AWS-CLI para crear una instancia EC2 usando Infrastructure as Code, y el tutorial de Spring Data JPA para acceso a datos. El objetivo es demostrar la implementación de cada uno de manera independiente, como parte de una entrega para un laboratorio de patrones arquitecturales.

A continuación, se detalla la solución paso a paso para cada taller, basada en la ejecución realizada. Se incluyen placeholders para insertar los pantallazos tomados durante el proceso.

## Taller AWS-CLI: Infrastructure as Code con AWS CLI
Este taller enseña a crear una instancia EC2 usando comandos de AWS CLI. Se configuró AWS CLI con credenciales válidas y se usó la región `us-east-1`. Se obtuvieron IDs de VPC y subnet por defecto para la ejecución.
### Paso 1: Crea un Key Pair
Ejecutamos los comandos para generar un par de claves y verificar su creación.

![image](https://github.com/user-attachments/assets/4eb88183-4124-4fcc-aa81-46ba10a8af11)
![image](https://github.com/user-attachments/assets/1a7a2845-7bc7-4062-b299-2daf650642c8)

### Paso 2: Crea un Security Group y agrega reglas
Primero, creamos el grupo de seguridad en el VPC por defecto y agregamos reglas de ingreso para SSH y RDP.

![image](https://github.com/user-attachments/assets/bf2d2de2-82e3-44ba-9bcb-05eefe6e22d6)
![image](https://github.com/user-attachments/assets/67da823a-4c62-44ca-a066-16cbd3d8de39)
![image](https://github.com/user-attachments/assets/a8c1aded-ed79-450f-92a1-d38aed9727e4)
![image](https://github.com/user-attachments/assets/80e260b4-e1f8-49d7-979c-cb4116ab0b1)

### Paso 3: Lanza la instancia EC2
Buscamos un AMI actual y lanzamos una instancia t2.micro.

![image](https://github.com/user-attachments/assets/2a5a66e1-3e44-44ac-9675-fafa937bcce1)
![image](https://github.com/user-attachments/assets/3b6650d4-2b3c-4c24-973a-5f491cd74a3a)

### Paso 4: Conéctate a la instancia
Obtuvimos el DNS público y nos conectamos vía SSH.

![image](https://github.com/user-attachments/assets/0be0d3c2-05a7-4ba4-92ef-5505efd4a313)

### Paso 5: Lista instancias
Listamos las instancias t2.micro activas.

![image](https://github.com/user-attachments/assets/4bfb7c8c-b7bb-42a0-88dc-400bc5dd3d07)

## Paso 6: Limpia todo
Terminamos la instancia y borramos los recursos para evitar costos.

![image](https://github.com/user-attachments/assets/c2603e1a-2321-408d-bc8f-ff3cfb8a7ab0)
![image](https://github.com/user-attachments/assets/a0621680-8066-47da-b49f-cdbfb96d048a)

## Taller JPA: Acceso a Datos con Spring Data JPA
Este taller sigue el guía oficial de Spring. Se generó un proyecto con Spring Initializr usando Maven, Java, y dependencias para Spring Data JPA y H2 Database. Se crearon las clases de entidad (`Customer`), repositorio (`CustomerRepository`) y se modificó la aplicación principal para incluir un `CommandLineRunner` que inserta y consulta datos de prueba.

### Pasos realizados:

1. Generar el proyecto con Spring Initializr y descomprimirlo.
2. Crear la entidad `Customer` con campos ID, firstName y lastName.
3. Crear el interfaz `CustomerRepository` extendiendo `CrudRepository` con métodos personalizados.
4. Modificar `TallerJPAApplication` para agregar logs y el runner de demo.
5. Ejecutar la aplicación con `mvn spring-boot:run` para ver los resultados en consola.

![image](https://github.com/user-attachments/assets/8de0e5f4-feab-449e-ad56-938c534f57ba)