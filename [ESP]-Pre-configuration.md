1. Dirígete a la [Consola de Acciones](https://console.actions.google.com/)
2. Pulsa el botón _**New Project**_

![image](https://user-images.githubusercontent.com/72888646/181133579-aba0877d-5f8c-4ec7-89d4-1751217d688f.png)

3. Acepta los términos del servicio, llena el pequeño formulario y pulsa el botón _**Agree and Continue**_

![image](https://user-images.githubusercontent.com/72888646/181133744-c6627eea-6c1e-4607-b097-201eda75a503.png)

4. Asigna cualquier nombre a tu proyecto, introduce tu lenguaje, tu país y pulsa el botón _**Create project**_

![image](https://user-images.githubusercontent.com/72888646/181133933-8ca6bac4-029f-4002-8227-cc16a408d791.png)

5. Ahora que tu proyecto está creado, dirigete a la parte final de la página para entrar al registro de dispositivos, pulsa en _**Click here**_

![image](https://user-images.githubusercontent.com/72888646/181134327-d8e6b7c7-ee9b-492b-8f6e-6bfca449ca9d.png)

6. Espera hasta que cargue la siguiente página, el tiempo de espera puede variar

7. Una vez que haya cargado, pulsa el botón _**REGISTER MODEL**_

![image](https://user-images.githubusercontent.com/72888646/181134439-dd2ca934-a67b-416b-9237-f082ca75b0d4.png)

8. Llena la información, no te preocupes por lo que vayas a introducir pues no definirá nada al usar tu bot, en el tipo de dispositivo puedes seleccionar cualquier cosa, por ejemplo, Speaker (Bocina) y pulsa nuevamente _**REGISTER MODEL**_

![image](https://user-images.githubusercontent.com/72888646/181134635-87f26500-8280-42ef-b611-62a8aea05057.png)

9. Ahora, descarga las credenciales pulsando _**Download OAuth 2.0 credentials**_, mantén este archivo privado y seguro pues si alguien obtiene acceso a el podría consumir la cuota de tu proyecto, luego pulsa _**Next**_

![image](https://user-images.githubusercontent.com/72888646/181134974-59331830-e47b-4b2b-9f58-a74e7538a81a.png)

10. Finalmente deberás pulsar en _**SKIP**_ puesto que nada de esto será necesario

![image](https://user-images.githubusercontent.com/72888646/181135163-3ad598ef-31df-4f15-bf80-7ab29fb628ee.png)

**Ahora que tu dispositivo está registrado, será necesario configurar una pantalla de consentimiento, si no realizamos los siguientes pasos, nuestras credenciales no funcionarán**

### Consent Screen

1. Dirígete a la [Cloud Console](https://console.cloud.google.com/)

2. Pulsa en el botón desplegable que está arriba a la izquierda

![image](https://user-images.githubusercontent.com/72888646/181136160-7e9a7194-5a78-42bd-adbf-bad7d8adb8fc.png)

3. Dirígete al apartado **TODOS** y selecciona el proyecto que creaste anteriormente y pulsa en _**ABRIR**__

![image](https://user-images.githubusercontent.com/72888646/181136485-490ea6df-caae-4aaf-b95a-cfead083bcd8.png)

4. Pulsa en el menú de la esquina superior izquierda y luego en API y servicios

![image](https://user-images.githubusercontent.com/72888646/181136812-43c688df-c93a-42a6-b66a-5bb0479f752b.png)

5. Pulsa en _**+ HABILITAR API Y SERVICIOS**_

![image](https://user-images.githubusercontent.com/72888646/181137065-ef394a5c-3e7c-422b-8434-d645aaa492eb.png)

6. Busca la palabra "assistant"

![image](https://user-images.githubusercontent.com/72888646/181137144-a315db98-07e3-48bb-8497-922fa0ad9b1a.png)

7. Selecciona la Google Assistant API

![image](https://user-images.githubusercontent.com/72888646/181137169-f1a8b125-80a8-4eba-8cf4-bee499527543.png)

8. Pulsa en _**HABILITAR**_

![image](https://user-images.githubusercontent.com/72888646/181137204-b954042b-e1a2-47f7-bc3f-116fefe7ea4e.png)

9. Una vez que se te rediriga a los detalles de la API, pulsa en el menú de la izquierda en **Pantalla de consentimiento**

![image](https://user-images.githubusercontent.com/72888646/181137309-7a50681d-ce44-4435-9245-e88ace9767d6.png)

10. Selecciona **"Externos"** como User Type y pulsa en _**CREAR**_

![image](https://user-images.githubusercontent.com/72888646/181137482-81157c3c-321a-4f02-927e-a16b404878fa.png)

11. Selecciona tu correo electrónico en el menú desplegable

![image](https://user-images.githubusercontent.com/72888646/181137731-2886e834-b079-4f41-9ec3-2df97f7b862c.png)

12. Dirígite hasta la parte final de esta sección e ingresa cualquier correo, pulsa en _**GUARDAR Y CONTINUAR**_

![image](https://user-images.githubusercontent.com/72888646/181137916-17030e03-c4c8-41cd-8897-c172a15cd14d.png)

13. Saltea la siguiente sección pulsando en _**GUARDAR Y CONTINUAR**_

![image](https://user-images.githubusercontent.com/72888646/181138209-e04e76db-fa3f-4c01-89b4-1367befaf67d.png)

14. Saltea también la siguiente sección pulsando en _**GUARDAR Y CONTINUAR**_

![image](https://user-images.githubusercontent.com/72888646/181138285-b584cfcf-6448-41a4-ae26-ab59671526e2.png)

15. Trata de agregar usuarios de prueba con el botón _**EDITAR**_, es probable que no puedas hacerlo, puesto que el botón hace ya tiempo que no funciona, por lo que buscaremos ahora otro lugar desde el cual agregar usuarios de prueba, así que pulsemos en el botón _**VOLVER AL PANEL**_

![image](https://user-images.githubusercontent.com/72888646/181138525-1ee12ee1-ed79-4f10-8d47-de6da46331ca.png)

16. Una vez que haya cargado el panel, baja un poco hasta el apartado **Usuarios de prueba**, pulsa en el botón _**+ ADD USERS**_

![image](https://user-images.githubusercontent.com/72888646/181138737-f6fa8b21-3dd6-4387-a0e5-9aa115b9b39a.png)

17. Agrega tu correo aquí, este será con el que inicies sesión más adelante, así que asegurate de tener acceso a el y poderlo identificar

![image](https://user-images.githubusercontent.com/72888646/181138827-1e9d6452-bb01-40a8-98b9-c11b316312f5.png)

# Configurando el config-template.json