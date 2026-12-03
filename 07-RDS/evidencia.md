# Evidencia de la actividad RDS con InventarioB

## Instancia RDS disponible

![Instancia inventario disponible en Amazon RDS](rds-disponible.png)

## Regla de entrada del grupo de seguridad de RDS

![Regla de entrada del grupo rds-ec2-1 en la consola de RDS](rds-regla-entrada.png)



## Conexión desde EC2 con psql


![Información de la conexión a inventario desde EC2](psql-conninfo.png)

## Registro consultado en RDS

![Consulta en RDS que devuelve la categoría](psql-categoria.png)

## Preguntas de reflexión

1. ¿Por qué la base de datos no tiene acceso público? ¿Quién puede conectarse a ella?
    
    R// El backend corre en EC2 y se comunica con RDS por la red privada de la VPC. La regla de `rds-ec2-1` permite el tráfico desde la EC2 que tiene asociado el grupo de origen. PostgreSQL también exige credenciales válidas.

2. ¿Qué diferencia hay entre tener PostgreSQL en un contenedor y tenerlo en RDS? 

    R// Con Docker, PostgreSQL corre en la EC2 y guarda sus datos en un volumen que administro. Con RDS, la base tiene su propio endpoint y almacenamiento administrado por AWS. Los datos siguen disponibles al recrear los contenedores del backend y del frontend.

3. ¿Qué hace AWS en RDS que en EC2 tendría que hacer yo?

    R// AWS administra la infraestructura, el mantenimiento de la plataforma, la aplicación de parches y los respaldos automáticos según la configuración. Yo sigo a cargo de los permisos de red, las cuentas de base de datos y los datos de la aplicación.

4. ¿Por qué la contraseña va en el `.env` del servidor y no en el código?   

    R// Docker Compose le pasa la contraseña al backend al iniciar. Mantener el `.env` fuera de Git evita exponer la contraseña en el repositorio y permite cambiarla sin editar el código.
    
5. ¿Por qué RDS exige SSL aunque la base de datos no sea pública?

    R// La red privada restringe el acceso y TLS cifra el tráfico que circula por ella, incluidas las credenciales, las consultas y sus resultados.
