# Capturas de los pasos

## paso 3 - Consultar region del bucket

```
aws s3api get-bucket-location --bucket practica-isaac-1726
{                                                       
    "LocationConstraint": "us-east-2"
}
```
## paso 7 - Listar el contenido del bucket con tamaños legibles y el total

```
aws s3 ls s3://practica-isaac-1726/ --recursive --human-readable --summarize 
2026-11-24 20:26:12   24 Bytes notas.txt
2026-11-24 20:21:15   17 Bytes pendientes.txt
2026-11-24 20:12:51   17 Bytes secreto.txt

Total Objects: 3
   Total Size: 58 Bytes
```

## Paso 13 - Mostrar contenido de notas desde el bucket

```
aws s3 cp s3://practica-isaac-1726/notas.txt -   
Practicando AWS 
bucket
```

## Paso 16 - Expiracion de enlace temporatal
```
This XML file does not appear to have any style information associated with it. The document tree is shown below.

<Error>
    <Code>NoSuchKey</Code>
    <Message>The specified key does not exist.</Message>
    <Key>.notas.txt</Key>
    <RequestId>PKDJQH0CPT0WD1XP</RequestId>
    <HostId>X/J6cFiaUY5jJis8cwkcvFEeDZFIk5o+nLo8KxQh055bxRTUbozndgPf9c/hdUaujz6SkOwc/1FNqmpm30WCphipHosxBM+X</HostId>
</Error>
```


## Paso 21 - Con el perfil ver el conetido de un archivo del bucket
```
aws s3 cp s3://practica-isaac-1726/notas.txt - --profile lector-s3-isaac
Practicando AWS 
bucket
```

## Paso 22 - Listar contenido del bucket con el perfil lector-s3-isaac
```
aws s3 ls s3://practica-isaac-1726/ --profile lector-s3-isaac

aws: [ERROR]: An error occurred (AccessDenied) when calling the ListObjectsV2 operation: User: arn:aws:iam::879062402771:user/lector-s3-isaac is not authorized to perform: s3:ListBucket on resource: "arn:aws:s3:::practica-isaac-1726" because no identity-based policy allows the s3:ListBucket action

```

## Paso 23 - Intentar eliminar un archivo con el perfil lector-s3-isaac
```
aws s3 rm s3://practica-isaac-1726/secreto.txt --profile lector-s3-isaac
delete failed: s3://practica-isaac-1726/secreto.txt An error occurred (AccessDenied) when calling the DeleteObject operation: User: arn:aws:iam::879062402771:user/lector-s3-isaac is not authorized to perform: s3:DeleteObject on resource: "arn:aws:s3:::practica-isaac-1726/secreto.txt" because no identity-based policy allows the s3:DeleteObject action
```

## Paso 24 - Intentar borrar el bucket sin vaciarlo 
```
aws s3 rb s3://practica-isaac-1726/
remove_bucket failed: s3://practica-isaac-1726/ An error occurred (BucketNotEmpty) when calling the DeleteBucket operation: The bucket you tried to delete is not empty

```

## Paso 29 - Listar buckets y usuarios  
```
aws s3 ls

aws iam list-users
{                                                                                                                                                                                                                        
    "Users": [
        {
            "Path": "/",
            "UserName": "admin-isaac",
            "UserId": "AIDA4ZLBTY3JXXPAMJRJY",
            "Arn": "arn:aws:iam::879062402771:user/admin-isaac",
            "CreateDate": "2026-11-20T00:07:39+00:00"
        }
    ]
}

```

## Preguntas de reflexión

1. ¿Por qué el nombre de tu bucket tuvo que ser distinto al de tus compañeros si cada uno tiene su propia cuenta?

    R// Porque en AWS no pueden exitir dos buckets con el mismo nombre, el nombre del bucket es único globlamente.


2. El usuario del paso 21 pudo leer un archivo, pero en el paso 22 no pudo ver la lista. ¿Qué acción le faltaba en la política?
    
    R// El usuario solo contaba con permisos para ver y descargar el contenido de los archivos que estaban en el bucket, le faltaba permisos para poder listar los archivos tenia el bucket. 


3. En la política, ¿qué significa el `/*` al final del `Resource`? ¿Qué pasaría si se quitara?

    R// 
    - El `/*` al final del `Resource` significa que tiene acceso a ver y descargar el contenido de todos los archivos del bucket.

    - Si se quita el * la política dejará de funcionar y nadie podrá descargar ni leer los archivos del bucket (recibirán un error Access Denied).

4. ¿En qué se diferencia compartir un archivo con un enlace temporal de hacer público el bucket?

    R// La diferencia de compartir por enlace temporal da acceso controlado y con fecha de caducidad a un archivo específico manteniendo el bucket privado, mientras que hacer público el bucket abre los archivos a cualquier persona en internet de forma permanente.

    Una practica recomendada es solo dar los permiso minimos para hacer la tarea.

5. Según el modelo de responsabilidad compartida, si alguien deja un bucket público con datos de clientes, ¿de quién es la responsabilidad?

    R// La responsabilidad es de quien administra el servicio del cliente.