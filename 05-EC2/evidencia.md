# Capturas de los pasos

## paso 12 - Mostrar reglas del security group

```
aws ec2 describe-security-groups --group-ids sg-0877bc6c75f583a27 --query "SecurityGroups[].IpPermissions[].[FromPort,IpRanges[0].CidrIp]" --output table
-----------------------------
|  DescribeSecurityGroups   |
+----+----------------------+
|  80|  0.0.0.0/0           |
|  22|  161.10.131.246/32   |
+----+----------------------+
```
## paso 16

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

## Paso 17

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

## Paso 20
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


## Paso 21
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

## Paso 22
```
aws iam delete-role --role-name ec2-lector-s3

aws: [ERROR]: An error occurred (DeleteConflict) when calling the DeleteRole operation: Cannot delete entity, must remove roles from instance profile first.
```

## Paso 23
```
aws iam delete-role --role-name ec2-lector-s3

aws: [ERROR]: An error occurred (DeleteConflict) when calling the DeleteRole operation: Cannot delete entity, must remove roles from instance profile first.
```

## Paso 27
```
aws iam delete-role --role-name ec2-lector-s3

aws: [ERROR]: An error occurred (DeleteConflict) when calling the DeleteRole operation: Cannot delete entity, must remove roles from instance profile first.
```

## Paso 31
```
aws iam delete-role --role-name ec2-lector-s3

aws: [ERROR]: An error occurred (DeleteConflict) when calling the DeleteRole operation: Cannot delete entity, must remove roles from instance profile first.
```