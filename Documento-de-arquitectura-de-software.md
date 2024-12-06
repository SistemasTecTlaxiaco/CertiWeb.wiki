## Introducción

**CERTI WEB **

## **1.1 Propósito:** 
Este documento proporciona la arquitectura del sistemas CertiWeb, mostrando la interacción de los usuarios con las wallets, explicando el como es el funcionamiento de estas de una forma clara y precisa. 

- Registro: el Instituto, hará uso de una wallet con la cual podrá registrarse a la pagina de CertiWeb 
- Descentralizado: el sistema permite que los usuarios puedan visualizar los documentos subidos por las instituciones, sin necesidad de un tercero 
- NFC: Cada documento tendrá un NFC el cual permitirá la verificación de estos, brindando mayor transparencia   

## **1.2 Alcance:**
 
Este documento cubre los elementos clave del sistema de CertiWeb, incluyendo el diagrama de clase, el diagrama de secuencias y el diagrama de Componentes. Estos están centrados en la iteración con la blockchain y con tecnologías de la web 3.0. 

## **1.3 Audiencia :** 

 El sistema CertiWeb, esta dirigido a publico un publico en general, desde usuarios interesados en la arquitectura del Sistema hasta profesionales en las respectivas areas. 

## **2 Vista General Del Sistema.  :** 


## **2.1 Descripción General  :** 
CertiWeb utiliza una arquitectura descentralizada que interactúa con una wallet para las instituciones con la cual podrán iniciar sesión, y realizar transacciones. 

## **2.2 Objetivos del diseño :**
- Transparencia
- Seguridad: realizada a través de contratos inteligentes 
- Verificación en conjunto con tecnología NFC 
  

## **3 Diagrama de Clase  :**

![Diagrama de clase](https://private-user-images.githubusercontent.com/112439930/392136660-ca22ee79-626c-4db2-9923-cf6551c02270.jpg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzMyNjAzNjcsIm5iZiI6MTczMzI2MDA2NywicGF0aCI6Ii8xMTI0Mzk5MzAvMzkyMTM2NjYwLWNhMjJlZTc5LTYyNmMtNGRiMi05OTIzLWNmNjU1MWMwMjI3MC5qcGc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMjAzJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTIwM1QyMTA3NDdaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0zNDJhZjcyY2JhY2UyOWFmNmE2ODNkMjg5NDQ5Nzg2MmQ2ZjEyM2ZjMmM3ZjdjY2VmYjg3NTM0MTZkZWVkYmI3JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.VnX5bcEkxGKFIv9AZjr7k_AWQRrZvDFMSVaxQPrbu14)

## **4 Diagrama de Secuencia  :**

![diagrama de secuencia ](https://private-user-images.githubusercontent.com/112439930/393407471-a6146935-aa9e-4aeb-b107-c862242f2b41.jpg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzM1MjA0NTIsIm5iZiI6MTczMzUyMDE1MiwicGF0aCI6Ii8xMTI0Mzk5MzAvMzkzNDA3NDcxLWE2MTQ2OTM1LWFhOWUtNGFlYi1iMTA3LWM4NjIyNDJmMmI0MS5qcGc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMjA2JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTIwNlQyMTIyMzJaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1mYjUyNzEyOGE0OTdmMTJmODM1MzNjMTA2NmZkMTBiNzY3ZmE0NGI5M2QzYjcwYTkxYzkyMWI2M2NmNTYyYmU4JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.rDUgZwWjCKhJKDaV2H8qP4FTWWi9hXeTI1N51GsN14w)

![diagrama de secuencia](https://private-user-images.githubusercontent.com/112439930/393407446-99d73137-3682-48ef-a3c0-1ff83135063e.jpeg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzM1MjA0NTIsIm5iZiI6MTczMzUyMDE1MiwicGF0aCI6Ii8xMTI0Mzk5MzAvMzkzNDA3NDQ2LTk5ZDczMTM3LTM2ODItNDhlZi1hM2MwLTFmZjgzMTM1MDYzZS5qcGVnP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI0MTIwNiUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNDEyMDZUMjEyMjMyWiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9NGM5MzBjMzA2OGQ1MWZjZjViYTUwNGMzNzc1MDJjZTVhYzNjNmIzMjY2NWVjNDQwYmEzMDk3MDg5NTNkM2NiMyZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QifQ.84o6txh49YPe5xvBcgav6SnV7Vh5NeBw2l9o2CJNW8w)

![diagrama de secuencia](https://private-user-images.githubusercontent.com/112439930/393407388-df5f0070-ef07-4df2-846a-87c5d793d674.jpeg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzM1MjA0MjcsIm5iZiI6MTczMzUyMDEyNywicGF0aCI6Ii8xMTI0Mzk5MzAvMzkzNDA3Mzg4LWRmNWYwMDcwLWVmMDctNGRmMi04NDZhLTg3YzVkNzkzZDY3NC5qcGVnP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI0MTIwNiUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNDEyMDZUMjEyMjA3WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9MWZkODYyNDU2Mjk0NzMxYWQyNjU2ZGMxZDA4ZGI0YWU1Y2JjMzNjMjJkNDk3ZDY5OGM5OTAxYTNiZGNmMGQ1NyZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QifQ.Vt3PGDi_pHfFaOIBVhxYdUK3WeOIcnvEQyphDgGhJ3Q)

![Diagrama de Secuencia (general )](https://private-user-images.githubusercontent.com/112439930/392140458-92034818-fcda-444a-8a3f-e612c1586ac3.jpeg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzM1MDM5MTQsIm5iZiI6MTczMzUwMzYxNCwicGF0aCI6Ii8xMTI0Mzk5MzAvMzkyMTQwNDU4LTkyMDM0ODE4LWZjZGEtNDQ0YS04YTNmLWU2MTJjMTU4NmFjMy5qcGVnP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI0MTIwNiUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNDEyMDZUMTY0NjU0WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9MTY3NWM3MWZhM2ZlZjc1MDY5MGIzODc5NGQ4MDRhNTkxMzI2M2Q3MmNmMTNjZGNhZjliN2JhM2JlMTdhZThlZCZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QifQ.0m5G3dZ5ewhA4kxBcP9nMNKBBTT3GIi-0M8iXBe72eU)

## Diagrama de Componente

**Diagrama de componentes UML.**

![Diagrama de componentes](https://private-user-images.githubusercontent.com/112439930/393334450-116889d2-6017-4c98-8ee2-1c2b3361f64a.jpeg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzM1MDM4MzksIm5iZiI6MTczMzUwMzUzOSwicGF0aCI6Ii8xMTI0Mzk5MzAvMzkzMzM0NDUwLTExNjg4OWQyLTYwMTctNGM5OC04ZWUyLTFjMmIzMzYxZjY0YS5qcGVnP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI0MTIwNiUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNDEyMDZUMTY0NTM5WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9NGU4NWQwNWI2MjVkMmE3NGU1ZjJmZTNmZTJmZDIyOWYwNDJhZmFlM2JkNzJlZjNjZDc5YzJhMmYyYzhiOGU5NSZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QifQ.X52QPnU0xSUZqUqvAs0b_fUaHEpX9t9jX52hkBFgNCk)
## **6 Consideraciones Técnicas :**

## **6.1 Tecnologías  :**
CertiWeb hará uso de las siguientes tecnologías:

- Blockchain: Ethereum. Esta,   permite la ejecución de contratos inteligentes y garantiza un sistema seguro y descentralizado.

- Los contratos inteligentes serán desarrollados en Solidity, aprovechando su compatibilidad nativa con Ethereum. Estos contratos manejarán la lógica principal del sistema, como la emisión y verificación de certificados digitales.

- lenguajes: 
- Node.js:   Utilizado para el desarrollo del backend, debido a su alto rendimiento y capacidad para manejar operaciones asíncronas.
- Rust: Empleado para componentes que requieran alta eficiencia y seguridad, especialmente si el sistema necesita integrar soluciones de escalabilidad como zk-SNARKs o rollups.

## **6.2 Restricciones  :**
- Limitaciones de gas en Ethereum:
Dado que las transacciones en Ethereum tienen costos asociados al gas, será necesario optimizar los contratos inteligentes para minimizar los costos.

- Tiempo de confirmación:
El tiempo de confirmación en la blockchain puede afectar la experiencia del usuario en procesos que dependan de la validación de transacciones.

- Escalabilidad:
Dependiendo del volumen de usuarios, podría ser necesario integrar soluciones de segunda capa (Layer 2), como Polygon o Arbitrum, para mejorar la escalabilidad y reducir costos.

- Cumplimiento regulatorio:
La emisión de certificados digitales deberá cumplir con las normativas locales relacionadas con la protección de datos personales (por ejemplo, GDPR o CCPA).

## **7 Interfaces Publicas :**

- Interfaz Web:
Una aplicación web accesible desde navegadores modernos que permita a los usuarios:

- Generar certificados.
Validar certificados existentes mediante un hash único o dirección en la blockchain.
- Visualizar la información de los certificados en tiempo real.
API Pública:
- Autenticación: Mediante tokens NFC 