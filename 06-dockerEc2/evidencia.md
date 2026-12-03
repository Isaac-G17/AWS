# Entraga de actividad desplagar un backend dockerizado en EC2

## URL del proyecto funcionando 

```
http://18.118.149.55:4220/login

```

## Captura de respuesta 

![Captura de pantalla del proyecto funcionando en EC2](Inventario.png)

## Captura de docker compose ps en la instancia

![Docker compose dentro de la instancia](docker.png)

## Captura de las reglas del grupo de seguridad 

![Reglas del grupo de seguridad](reglas.png)

## Preguntas 

1. Detén la instancia, enciéndela de nuevo y compara la IP pública. ¿Cambió?
    
    R// La ip publica cambia al detener la instancia 

2. Vuelve a probar tu API con la IP nueva. ¿Responde sola?

    R// La apí responde sola ya que docker esta configurado para que se inicie con la instancia.