* Modelo: Cliente/Servidor

* Frontend: Angular

* Backend: FastAPI

* Base de datos: PostgreSQL / MySQL

* Seguridad: JWT + control de roles

# Modelo de datos
![Modelo de datos PNG](https://github.com/user-attachments/assets/5f90f236-45b4-4dc5-afd8-f7754438eb1f)

[Modelo de datos inicial](https://lucid.app/lucidchart/e5380d4f-4420-4944-8c22-8ad072210a38/edit?viewport_loc=-1863%2C86%2C4391%2C2032%2C0_0&invitationId=inv_5a98ddf6-f51d-420c-a47b-68657abb3cf0)
* Diagramas ERD (Lucidchart)

* Descripción de tablas principales

* Relaciones clave (1:N, N:M)

* Validaciones y claves foráneas



# Arquitectura incial Backend

![INFRA BACKEND](https://github.com/user-attachments/assets/65e282b1-9e75-42a3-9165-4ea103015085)

| Componente                     | Descripción                                                                                   | Función en el sistema                                                        |
|-------------------------------|-----------------------------------------------------------------------------------------------|------------------------------------------------------------------------------|
| **Amazon API Gateway**        | Servicio administrado para crear, publicar y mantener APIs                                    | Recibe las solicitudes HTTP desde el cliente y las dirige a la Lambda API   |
| **AWS Lambda - API REST**     | Función sin servidor que ejecuta código cuando es invocada                                    | Lógica de negocio principal: procesa la solicitud, guarda datos, publica en SQS |
| **Amazon RDS**                | Servicio de base de datos relacional administrado (PostgreSQL, MySQL, etc.)                   | Almacena la información persistente del sistema                             |
| **Amazon S3**                 | Servicio de almacenamiento de objetos                                                         | Guarda archivos adjuntos como órdenes de trabajo, reportes, etc.            |
| **Amazon SQS**                | Cola de mensajes desacoplada                                                                  | Almacena mensajes que requieren procesamiento asíncrono (como correos)      |
| **Amazon SNS**                | Sistema de notificaciones (push, email, Lambda, etc.)                                         | Difunde eventos o mensajes a múltiples suscriptores                         |
| **AWS Lambda - Emails**       | Función sin servidor encargada del envío de correos                                           | Lee mensajes de SNS y ejecuta el envío de correos con contenido personalizado |
| **Amazon SES**                | Servicio de envío de correos electrónicos seguro y escalable                                 | Envía los correos generados por la Lambda de correos                        |

