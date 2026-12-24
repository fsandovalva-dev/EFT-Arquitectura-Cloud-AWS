# Arquitectura de 3 capas en AWS

Evaluación final transversal (EFT) de Duoc UC. Un sitio web desplegado en una arquitectura de 3 capas en el Sandbox de AWS Academy.

## Arquitectura

- **Capa web (pública):** Application Load Balancer y un grupo de instancias EC2 con Auto Scaling.
- **Capa de datos (privada):** Amazon RDS con MySQL. Estaba pensada en Multi-AZ, pero quedó en Free Tier por los permisos del entorno educativo.
- **Archivos estáticos:** Amazon S3.

![Diagrama de arquitectura](Arquitectura_AWS.jpg)

## Archivos

- `user_data.sh`: script que corre al iniciar cada EC2 (va en el Launch Template). Instala Apache, lee la zona de disponibilidad de la instancia y arma una página que carga una imagen desde S3. Así se ve qué instancia responde y que el balanceador reparte el tráfico.

## Demo

El sitio solo estuvo arriba durante la evaluación, en el DNS público del balanceador.
