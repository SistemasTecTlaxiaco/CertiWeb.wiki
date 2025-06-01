OBJETIVO:
-
- El objetivo de esta práctica es desarrollar una interfaz web funcional para interactuar con contratos inteligentes en la red Stellar , utilizando tecnologías modernas como Vue 3 , Vite , Freighter Wallet y el SDK de Stellar. Esto permitirá a los usuarios conectar su billetera digital, registrar documentos en la blockchain y consultar información de manera segura y descentralizada.

MATERIALES UTILIZADOS
-
-	Software de visual studio code 
-	WSL de Linux para Windows 
-	Ubuntu 20.24 LTS 
-	Internet 
-	Equipo de computo 
-	GitHub 
-	Software de Soroban (Stellar)

DESCRIPCION:
-
Este proyecto consiste en una aplicación web construida con Vue 3 y el entorno de desarrollo Vite , diseñada para interactuar con la red blockchain de Stellar mediante un contrato inteligente previamente implementado.
La interfaz permite a los usuarios:

- Conectar su billetera Freighter para autenticarse.
-	Mostrar la dirección pública y el balance de XLM (lumens) asociados a la cuenta.
-	Registrar documentos en la blockchain con campos como:
-	ID del documento
-	Título
-	Estado (por ejemplo: titulado, activo o reprobado)
-	Enviar transacciones firmadas usando la billetera conectada.
-	Realizar consultas sobre documentos ya registrados.
-
Todo esto se logra gracias al uso de:
-	@stellar/stellar-sdk para interactuar con la red Stellar.
-	@stellar/freighter-api para la integración con la billetera Freighter.
-	Componentes visuales de Bootstrap para una interfaz clara y responsive

- 
- El propósito no solo es técnico, sino también formativo: aprender a trabajar con tecnologías de frontend moderno y aplicarlas al mundo real de las blockchains públicas.

CREACION DEL FRONTEND
-
1.	Creamos el proyecto 

-
![Creacion](https://private-user-images.githubusercontent.com/112439930/449682760-c3d8b132-8a73-4697-b7de-e1a8cf03f888.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDg3NDc4MTUsIm5iZiI6MTc0ODc0NzUxNSwicGF0aCI6Ii8xMTI0Mzk5MzAvNDQ5NjgyNzYwLWMzZDhiMTMyLThhNzMtNDY5Ny1iN2RlLWUxYThjZjAzZjg4OC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwNjAxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDYwMVQwMzExNTVaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT03M2UyMGRjMmNhZWFmMGM3YzMwZGI3YjAyZTNlMjQ2OTkzMjczZTI0MjMwNDJkZWM3YmJmNDk0M2ZmMGNhMmUwJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.wdjv196gQL1guczs5ynMLvdqQm9XDOa20nYId_K8Hsw)
-
2.	Le asignamos un nombre al proyecto 
-
![Asignar](https://private-user-images.githubusercontent.com/112439930/449682767-ccc530de-b0b4-41cb-8285-b6cfdf264592.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDg3NDc3NzYsIm5iZiI6MTc0ODc0NzQ3NiwicGF0aCI6Ii8xMTI0Mzk5MzAvNDQ5NjgyNzY3LWNjYzUzMGRlLWIwYjQtNDFjYi04Mjg1LWI2Y2ZkZjI2NDU5Mi5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwNjAxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDYwMVQwMzExMTZaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1kMDdhOTdkYzA2NzhhZDEyNDM0MTJiYTRlYmU5ZWM1NWUxODc0ZmQ5ODg1YmQzYWJkYTM3MTk3ZTY1MmFmNjhlJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.D7AL_xNQhzaGUP-XDpzJqi7rAL8jWyuD_U8vfxtsiiQ)
-
3.	Seleccionamos el tipo de framework .
-
![](https://private-user-images.githubusercontent.com/112439930/449684035-cda25cbb-889c-4732-bb98-da2315ab0900.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDg3NDg0MjAsIm5iZiI6MTc0ODc0ODEyMCwicGF0aCI6Ii8xMTI0Mzk5MzAvNDQ5Njg0MDM1LWNkYTI1Y2JiLTg4OWMtNDczMi1iYjk4LWRhMjMxNWFiMDkwMC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwNjAxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDYwMVQwMzIyMDBaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT03MDlhZmEwN2E5MWY2YjViMGQxYmQyYWIxMGU4Y2IyOTdlMjQwZWQ3YjA2N2YxODg2NWUyOWEwMjZjNmE0NzY2JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.oRlywrkBmd8nGujrDYRqxOoWD3ziLGtcGOE2atOdutA)
-
4.	Nos da unos comandos los cuales debemos ejecutar uno por uno. Donde empezamos por direccionar hacia la carpeta.
-
![](https://private-user-images.githubusercontent.com/112439930/449684065-2ddaccaa-e96b-4120-b8e3-b06c268b049a.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDg3NDg0MjAsIm5iZiI6MTc0ODc0ODEyMCwicGF0aCI6Ii8xMTI0Mzk5MzAvNDQ5Njg0MDY1LTJkZGFjY2FhLWU5NmItNDEyMC1iOGUzLWIwNmMyNjhiMDQ5YS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwNjAxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDYwMVQwMzIyMDBaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT02YzQzODU0ZjNmNTYyYmNiN2VmOTMwZDVlZWE2NDhkMTNlMzkwNDlmNDliNjJjMjJhOGVlYjFkMWMyMzk5ODAyJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.vEHeVr0z__hZfjJy2VYsbVvHdoEbUHu_SRO-CIGtB_g)
-
5.	Abrimos el proyecto en visual studio
-
![](https://private-user-images.githubusercontent.com/112439930/449684117-d6085bb3-6c3e-479f-8f7f-1efedfec609a.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDg3NDg0MjAsIm5iZiI6MTc0ODc0ODEyMCwicGF0aCI6Ii8xMTI0Mzk5MzAvNDQ5Njg0MTE3LWQ2MDg1YmIzLTZjM2UtNDc5Zi04ZjdmLTFlZmVkZmVjNjA5YS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwNjAxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDYwMVQwMzIyMDBaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT00YTE2N2JkYTIyYzM1ODdlOGZlMWI5NTQ2MDc0MzkzNzliMzExNTg0NzIwMDE0NTBkZDBlZDFjYjliNTA3MWNiJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.C-3IBLEB-qanu-Y0qvEmQWa1SPu9F4pSohhdz4T3l8Y)
-
6.	Instalamos lo que falta para el proyecto en vue.
-
![](https://private-user-images.githubusercontent.com/112439930/449684173-ec50374a-da5b-45eb-b5c2-bdc591704f3c.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDg3NDg0MjAsIm5iZiI6MTc0ODc0ODEyMCwicGF0aCI6Ii8xMTI0Mzk5MzAvNDQ5Njg0MTczLWVjNTAzNzRhLWRhNWItNDVlYi1iNWMyLWJkYzU5MTcwNGYzYy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwNjAxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDYwMVQwMzIyMDBaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT04ODJlMjQ1NWQ4NjkzYjMwZTRhMDczMTI2MWMwN2YxODRmZGJkZjhmZGRkMDhmM2I4ODVhOTBkZDM4YTY4ZGZkJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.WOC8Z_NkYHK9ILOQlI_2anQvrQOucdcRVJtqJaD0Z24)
-
7.	Levantamos o empezamos a correr el proyecto que se ha creado aclarando que este proyecto solo muestra lo de vue ya que es la creación apenas.
-
![](https://private-user-images.githubusercontent.com/112439930/449684173-ec50374a-da5b-45eb-b5c2-bdc591704f3c.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDg3NDg0MjAsIm5iZiI6MTc0ODc0ODEyMCwicGF0aCI6Ii8xMTI0Mzk5MzAvNDQ5Njg0MTczLWVjNTAzNzRhLWRhNWItNDVlYi1iNWMyLWJkYzU5MTcwNGYzYy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwNjAxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDYwMVQwMzIyMDBaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT04ODJlMjQ1NWQ4NjkzYjMwZTRhMDczMTI2MWMwN2YxODRmZGJkZjhmZGRkMDhmM2I4ODVhOTBkZDM4YTY4ZGZkJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.WOC8Z_NkYHK9ILOQlI_2anQvrQOucdcRVJtqJaD0Z24)
-

REGISTRO DE ALA BILLETERA
-
1.	Primero buscamos la extensión.
2.	Le damos en añadir al navegador para agregar la extensión a nuestro navegador.
3.	Nos registramos o bien creamos una nueva billetera.
4.	Le creamos una contraseña y la confirmamos.
5.	Activamos la frase de recuperación por si perdemos la  contraseña de la billetera.
6.	Nos da las palabras semilla y tenemos que guardarlas.
7.	Y ahora nos pide ingresarlas en orden para verificar que si sabemos cuales son.
8.	Nos da el mensaje que hemos creado correctamente una cuenta en la billetera.
9.	Y acá ya tenemos la billetera  sin fondos aun pero en una red que noes la de pruebas.
10.	Cambiamos la billetera a la red de prueba que es tesnet.
11.	Nos da cual es nuestra cuenta.
12.	Le agregamos  fondos a nuestra cuenta en el laboratorio de stellar en la parte de cuenta , cuenta de fondos y agregamos el código que nos dio  en el paso anterior y le damos en obtener lúmenes.
13.	Y verificamos en la billetera y efectivamente ya tenemos lúmenes de fondos.

CONEXION CON EL FRONTEND
-
1.	Empezamos por la conexión
2.	Creamos un formulario sobre un card y utilizamos input´s  para ingresar los datos a lo cual se vería de la siguiente manera
3.	Así que realizamos dos transacciones de prueba.
