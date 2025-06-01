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