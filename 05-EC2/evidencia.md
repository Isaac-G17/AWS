# Capturas de los pasos

## paso 12 - Mostrar reglas del security group

```
aws ec2 describe-security-groups --group-ids sg-0877bc6c75f583a27 --query "SecurityGroups[].IpPermissions[].[FromPort,IpRanges[0].CidrIp]" --output table
-----------------------------
|  DescribeSecurityGroups   |
+----+----------------------+
|  80|  0.0.0.0/0           |
|  22|  190.71.177.60/32    |
+----+----------------------+
```
## paso 16 - IP pública de la instancia

```
aws ec2 describe-instances --instance-ids i-030d9b05cbaa22bcf --query "Reservations[0].Instances[0].PublicIpAddress" --output text 
18.188.97.158   

```

## Paso 17 - Probar el servidor web

![Servidor web](Captura-del-servidor.png)


## Paso 20 - Identidad que trabaja dentro de la instancia
```
[ec2-user@ip-172-31-26-38 ~]$ aws sts get-caller-identity
{
    "UserId": "AROA4ZLBTY3JWFRV32NT2:i-0dad444a5508612f3",
    "Account": "879062402771",
    "Arn": "arn:aws:sts::879062402771:assumed-role/ec2-lector-s3/i-0dad444a5508612f3"
}
```


## Paso 21 - Mostrar contenido de reporte
```
[ec2-user@ip-172-31-26-38 ~]$ aws s3 cp s3://reportes-isaac-1726/reporte.txt -

reporte 
```

## Paso 22 - Intentar listar el contenido del bucket
```
[ec2-user@ip-172-31-26-38 ~]$ aws s3 ls s3://reportes-isaac-1726/

aws: [ERROR]: An error occurred (AccessDenied) when calling the ListObjectsV2 operation: User: arn:aws:sts::879062402771:assumed-role/ec2-lector-s3/i-0dad444a5508612f3 is not authorized to perform: s3:ListBucket on resource: "arn:aws:s3:::reportes-isaac-1726" because no identity-based policy allows the s3:ListBucket action
```

## Paso 23 - Intentar listar los usuarios de IAM
```
[ec2-user@ip-172-31-26-38 ~]$ aws iam list-users

aws: [ERROR]: An error occurred (AccessDenied) when calling the ListUsers operation: User: arn:aws:sts::879062402771:assumed-role/ec2-lector-s3/i-0dad444a5508612f3 is not authorized to perform: iam:ListUsers on resource: arn:aws:iam::879062402771:user/ because no identity-based policy allows the iam:ListUsers action. Go to https://us-east-1.console.aws.amazon.com/iam/home?region=us-east-1#/authorization-details/b5n3bn0sqpp5umxqaj5byvja7 for complete details, or call the GetRequestAuthorizationDetails API with the following authorization id: b5n3bn0sqpp5umxqaj5byvja7
```

## Paso 27 - Comparar Ip publicas despues de encerder la instancia nuevamente 
```
Primera IP publica = 18.188.14.183

Nueva IP publica =  18.217.168.223
```

## Paso 31 - Listar instancias ninguna en estado running ni stopped
```
aws ec2 describe-instances --query "Reservations[].Instances[].[InstanceId,State.Name,InstanceType,PublicIpAddress]" --output table

-----------------------------------------------------------
|                    DescribeInstances                    |
+----------------------+-------------+-----------+--------+
|  i-0dad444a5508612f3 |  terminated |  t3.micro |  None  |
|  i-00b8294c33ba72ddd |  terminated |  t3.micro |  None  |
+----------------------+-------------+-----------+--------+
```

## Preguntas de reflexión

1. En el paso 20, la instancia responde con un rol y no con un usuario. ¿De dónde sacó esas credenciales si nunca corriste `aws configure`?

    R// La instancia recibe las credenciales temporales a través del rol que tiene asociado mediante un perfil de instancia. 

2. ¿Por qué el puerto 80 puede estar abierto a todo internet y el 22 no?

    R// El puerto 80 puede estar abierto ya que corresponde al protocolo HTTP, que permite a los usuarios acceder al contenido de un sitio web público. El puerto 22 corresponde al protocolo SSH, que permite acceder al servidor de forma remota. Por seguridad, solo se da acceso a las IP autorizadas.

3. La instancia pudo leer `reporte.txt` pero no listar el bucket. ¿Dónde se decidió eso?

    R// Esto se decidió al momento de darle los permisos al rol de la instancia. En las cuales solo se le dio permisos de leer y descargar el archivo. 

4. ¿Por qué cambió la IP pública al apagar y encender? ¿Qué problema traería eso en un sitio web real?

    R// 
    - La dirección IP pública es asignada automáticamente a la instancia. Cuando se detiene la instancia, AWS libera esa dirección IP y, al iniciarla nuevamente, le asigna otra.
    
    - En un sitio web real, esto podría ocasionar problemas de disponibilidad, ya que el dominio podría seguir apuntando a la dirección IP anterior, impidiendo que los usuarios accedan al sitio web. 

5. EC2 es infraestructura como servicio (IaaS). En esta práctica, ¿qué fue responsabilidad tuya y qué fue responsabilidad de AWS?

    R// Según el modelo de responsabilidad compartida de AWS, las responsabilidades se dividieron de la siguiente manera:
    
    Mi responsabilidad	fueron configurar los Security Groups, crear el par de llaves, lanzar la instancia, crear el rol,perfil de instancia, los permisos y el bucket.

6. Para tener este mismo servidor en una oficina, sin la nube, ¿qué habrías tenido que comprar y configurar?

    R// Habría tenido que adquirir y configurar diferentes recursos físicos y tecnológicos, entre ellos:

    - Un servidor físico con procesador, memoria RAM y almacenamiento.
    - Equipos de red, como routers, switches y firewalls.
    - Una conexión a internet estable, preferiblemente con una IP pública fija.
    - Un sistema de refrigeración y ventilación.
    - Sistemas de seguridad, monitoreo y copias de respaldo.
