# Capturas de los pasos

## paso 7 - Crear rol sin indicar la politica de confianza

```
aws iam create-role --role-name ec2-lector-s3 --assume-role-policy-document

aws: [ERROR]: An error occurred (ParamValidation): argument --assume-role-policy-document: expected one argument
```
## paso 9 - Muestra los datos del rol 

```
aws iam get-role --role-name ec2-lector-s3
{
    "Role": {
        "Path": "/",
        "RoleName": "ec2-lector-s3",
        "RoleId": "AROA4ZLBTY3JWFRV32NT2",
        "Arn": "arn:aws:iam::879062402771:role/ec2-lector-s3",
        "CreateDate": "2026-11-26T00:38:13+00:00",
        "AssumeRolePolicyDocument": {
            "Version": "2012-10-17",
            "Statement": [
                {
                    "Effect": "Allow",
                    "Principal": {
                        "Service": "ec2.amazonaws.com"
                    },                                                                                                                                                                                                   
                    "Action": "sts:AssumeRole"
                }
            ]
        },
        "MaxSessionDuration": 3600,
        "MaxSigninSessionDuration": 3600,
        "RoleLastUsed": {}
    }
}
```

## Paso 13 - Mostrar contenido de la politica leer-reportes 

```
 aws iam get-role-policy --role-name ec2-lector-s3 --policy-name leer-reportes
{                                                                                                                                                                                                                        
    "RoleName": "ec2-lector-s3",
    "PolicyName": "leer-reportes",
    "PolicyDocument": {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Effect": "Allow",
                "Action": [
                    "s3:GetObject"
                ],
                "Resource": "arn:aws:s3:::reportes-isaac-1726/*"
            }
        ]
    }
}
```

## Paso 16 - Mostrar datos del rol con descripción y etiquetas 
```
aws iam get-role --role-name ec2-lector-s3                          
{                                                                                                                                                                                                                        
    "Role": {
        "Path": "/",
        "RoleName": "ec2-lector-s3",
        "RoleId": "AROA4ZLBTY3JWFRV32NT2",
        "Arn": "arn:aws:iam::879062402771:role/ec2-lector-s3",
        "CreateDate": "2026-11-26T00:38:13+00:00",
        "AssumeRolePolicyDocument": {
            "Version": "2012-10-17",
            "Statement": [
                {
                    "Effect": "Allow",
                    "Principal": {
                        "Service": "ec2.amazonaws.com"
                    },
                    "Action": "sts:AssumeRole"
                }
            ]
        },
        "Description": "Rol para que EC2 lea reportes",
        "MaxSessionDuration": 3600,
        "MaxSigninSessionDuration": 3600,
        "Tags": [
            {
                "Key": "semana",
                "Value": "1"
            }                                                                                                                                                                                                            
        ],
        "RoleLastUsed": {}
    }
}
```


## Paso 19 - Mostrar perfil con el rol que contiene
```
aws iam get-instance-profile --instance-profile-name ec2-lector-s3 
{                                                                                                                                                                                                                        
    "InstanceProfile": {
        "Path": "/",
        "InstanceProfileName": "ec2-lector-s3",
        "InstanceProfileId": "AIPA4ZLBTY3JUTXZ45IM3",
        "Arn": "arn:aws:iam::879062402771:instance-profile/ec2-lector-s3",
        "CreateDate": "2026-11-26T00:55:10+00:00",
        "Roles": [
            {
                "Path": "/",
                "RoleName": "ec2-lector-s3",
                "RoleId": "AROA4ZLBTY3JWFRV32NT2",
                "Arn": "arn:aws:iam::879062402771:role/ec2-lector-s3",
                "CreateDate": "2026-11-26T00:38:13+00:00",
                "AssumeRolePolicyDocument": {
                    "Version": "2012-10-17",
                    "Statement": [
                        {
                            "Effect": "Allow",
                            "Principal": {
                                "Service": "ec2.amazonaws.com"
                            },
                            "Action": "sts:AssumeRole"
                        }
                    ]
                }
            }                                                                                                                                                                                                            
        ],
        "Tags": []
    }
}
```

## Paso 20 - Intenrar borrar rol que esta en uso
```
aws iam delete-role --role-name ec2-lector-s3

aws: [ERROR]: An error occurred (DeleteConflict) when calling the DeleteRole operation: Cannot delete entity, must remove roles from instance profile first.
```

## Preguntas de reflexión

1. ¿Qué diferencia hay entre la política de confianza y la política de permisos? ¿Qué pasaría si el rol tuviera solo una de las dos?

    R// 
    - La política de confianza dice quien puede usarlo y las politicas de permisos que pueden hacer con ese rol.
    - Para crear un rol es obligatorio la politica de confianza sin ella no se puede crear. Al crear el rol nace sin politicas de permisos, si no se le dan politicas de permisos el rol tiene todo negado por defecto. 

2. ¿Por qué es más seguro que la instancia use un rol en vez de guardar una llave de acceso con `aws configure`?

    R// Es más seguro que una instancia utilice un rol ya que AWS le proporciona credenciales temporales que se renuevan automáticamente, y se evita almacenar llaves de acceso de larga duración dentro de la instancia.

3. Con la política `leer-reportes`, ¿la instancia podrá listar el contenido del bucket? ¿Y borrar `reporte.txt`? Explica por qué.

    R// Con la política `leer-reportes` la instancia solo tiene permitido realizar las acciones de ver y descargar los recursos que tiene el bucket. Para poder listar el contenido o borrar un archivo se le tiene que agregar las acciones de `s3:ListBucket` y `s3:DeleteObject`.

4. En el error del paso 20, ¿qué le falta por hacer antes de poder borrar el rol?

    R// Para poder borrar un rol primero se tiene que sacar del perfil de instancia y despues se le tiene que quitar las políticas.

5. Si mañana la instancia también necesita subir archivos al bucket, ¿qué cambiarías y en cuál de los dos archivos?

    R// Para que la instancia pueda subir archivos al bucket, se le tiene que agregar la accion de `s3:PutObject` a la politica de permisos que tiene el rol del perfil de la instancia. 