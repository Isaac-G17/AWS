# Capturas de los pasos

## paso 3 creacion de usuario dev-Isaac

```
aws iam list-users                    
{                                                                
    "Users": [
        {
            "Path": "/",
            "UserName": "admin-isaac",
            "UserId": "AIDA4ZLBTY3JXXPAMJRJY",
            "Arn": "arn:aws:iam::879062402771:user/admin-isaac",
            "CreateDate": "2026-11-20T00:07:39+00:00"
        },
        {
            "Path": "/",
            "UserName": "dev-Isaac",
            "UserId": "AIDA4ZLBTY3J6FGNSYNHU",
            "Arn": "arn:aws:iam::879062402771:user/dev-Isaac",
            "CreateDate": "2026-11-23T22:20:44+00:00"
        }
    ]
}    
```
## paso 6 - nuevo nombre y etiqueta 

```
aws iam list-users                                                     
{                              
    "Users": [
        {
            "Path": "/",
            "UserName": "admin-isaac",
            "UserId": "AIDA4ZLBTY3JXXPAMJRJY",
            "Arn": "arn:aws:iam::879062402771:user/admin-isaac",
            "CreateDate": "2026-11-20T00:07:39+00:00"
        },
        {
            "Path": "/",
            "UserName": "lector-isaac",
            "UserId": "AIDA4ZLBTY3J6FGNSYNHU",
            "Arn": "arn:aws:iam::879062402771:user/lector-isaac",
            "CreateDate": "2026-11-23T22:20:44+00:00"
        }
    ]
}

aws iam list-user-tags --user-name lector-Isaac
{                                                                                                                                                                                                       
    "Tags": [
        {
            "Key": "area",
            "Value": "desarrollo"
        }
    ]
}
```

## Paso 8 - Politicas del usuario lector-isaac

```
aws iam list-attached-user-policies --user-name lector-isaac
{                                                  
    "AttachedPolicies": [
        {
            "PolicyName": "AmazonEC2ReadOnlyAccess",
            "PolicyArn": "arn:aws:iam::aws:policy/AmazonEC2ReadOnlyAccess"
        }
    ]
}
```

## Paso 12 
```
aws ec2 describe-instances --profile lector
{                                                          
    "Reservations": []
}
```


## Paso 13 
```
aws iam list-users --profile lector 

aws: [ERROR]: An error occurred (AccessDenied) when calling the ListUsers operation: User: arn:aws:iam::879062402771:user/lector-isaac is not authorized to perform: iam:ListUsers on resource: arn:aws:iam::879062402771:user/ because no identity-based policy allows the iam:ListUsers action. Go to https://us-east-1.console.aws.amazon.com/iam/home?region=us-east-1#/authorization-details/dgznm0w6iehwpeqw228ehm1xp for complete details, or call the GetRequestAuthorizationDetails API with the following authorization id: dgznm0w6iehwpeqw228ehm1xp
```

## Paso 15 
```
aws ec2 describe-instances --profile lector

aws: [ERROR]: An error occurred (UnauthorizedOperation) when calling the DescribeInstances operation: You are not authorized to perform this operation. User: arn:aws:iam::879062402771:user/lector-isaac is not authorized to perform: ec2:DescribeInstances because no identity-based policy allows the ec2:DescribeInstances action

```
## Paso 19 
```
aws iam delete-user --user-name lector-isaac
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

1. ¿Qué podía hacer el usuario justo después de crearlo, antes de adjuntarle una política? ¿Por qué?

    R// Un usuario recién creado no puede realizar nada, ya que un usuario creado en aws iam nace por defecto con denegación implícita por seguridad, no tiene permisos, ni modificar ni ver recursos.  
2. En el error del paso 13, ¿qué tres datos te dice el mensaje?

    R//  El mensaje de error indica tres datos:
    - La acción que se intentó realizar: listar los usuarios de AWS IAM mediante el comando aws iam list-users --profile lector.
    - El usuario que no tiene permisos: el usuario IAM lector-isaac no está autorizado para realizar esa acción.
    - El motivo del error: las políticas de permisos asociadas al usuario no permiten ejecutar la acción iam:ListUsers sobre el recurso correspondiente.  
3. ¿Por qué cambió el `Arn` al renombrar el usuario?

    R// El `Arn` cambia porque el nombre del usuario hace parte de su identificador. 
4. ¿Por qué AWS obliga a borrar las llaves antes de borrar el usuario?

    R// AWS obliga a borrar los recursos asociados al usuario como lo son las llaves, etiquetas y políticas antes de borrar el usuario de IAM para que no queden credenciales huérfanas y para prevenir interrupción del sistema por accidente 
5. ¿Qué pasaría si le hubieras dado `AdministratorAccess` en vez de solo lectura? ¿En qué caso real estaría justificado?

    R//  
    - Si le hubiera dado la politicas de `AdministratorAccess` el usuario tiene permisos para consultar, crear, modificar y eliminar recursos de AWS, además de gestionar usuarios, roles y políticas de IAM.
    - En un caso real, estaría justificado para un administrador de infraestructura encargado de configurar y gestionar los servicios de AWS de una empresa o para atender una emergencia que requiera permisos administrativos.