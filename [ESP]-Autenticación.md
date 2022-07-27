1. Una vez que ya has instalado las dependencias que el bot requiere y pre-configurado todos los ajustes, deberás correr el script que cargará los **Slash commands** en tu bot, utiliza el siguiente comando:

> npm run load

![image](https://user-images.githubusercontent.com/72888646/181143581-87efcf08-4997-4b0f-8fa9-6766dde27059.png)

2. Ahora deberás correr tu bot en un sistema operativo que pueda utilizar un navegador web, pues será necesario autenticarse con Google, si tu deseo es dejar el bot corriendo en una maquina virtual como las que ofrece AWS, Oracle o Azure, puedes hacer primero este proceso en tu computadora personal y luego subir los dos archivos que tendrá la carpeta keys, con estos, ya no será necesario volver a autenticarte en los proximos días, utiliza el comando:

> node .

![image](https://user-images.githubusercontent.com/72888646/181143992-c50049d0-9437-4d95-abfe-b1f3b80fcb06.png)


3. Al ser la primera vez, se te redirigirá a una página de inicio de sesión, selecciona aquí el correo que indicaste como usuario de prueba

![image](https://user-images.githubusercontent.com/72888646/181145519-d8f39f2e-052c-4540-bfaf-b60b61cfd53b.png)

4. Pulsa en _**Continuar**_

![image](https://user-images.githubusercontent.com/72888646/181145569-fd9b6192-da9a-4f5d-9bde-c6a103961acd.png)

5. Pulsa nuevamente en _**Continuar**_

![image](https://user-images.githubusercontent.com/72888646/181145682-c6e74c53-1676-4ff1-afac-72720488527c.png)

6. Encontrarás tu código en la URL a la que se te redirigió, copia lo que está entre _**code=**_ hasta _**&scope**_

![image](https://user-images.githubusercontent.com/72888646/181145944-d4a4e032-cbfe-488d-8d25-7a2ea194312b.png)

7. Pega el código en la terminal y pulsa enter

![image](https://user-images.githubusercontent.com/72888646/181146115-dbb9df8f-a7e3-4b87-8a76-1e1ef5c32637.png)

8. Si todo sale bien, verás el siguiente mensaje

![image](https://user-images.githubusercontent.com/72888646/181146206-a2eac969-c625-4f5d-a76b-c1d9be183f25.png)

9. Notarás que en la carpeta **keys** se generó un archivo **tokens.json**, con este ya podrás utilizar tu bot en cualquier dispositivo por un aproximado de 10 días (te darás cuenta), luego tendrás que borrarlo y repetir desde el paso 2

![image](https://user-images.githubusercontent.com/72888646/181146471-ecb0a1ab-d60a-435e-b24e-6b4baaa6802e.png)

**¡Listo! Podrás ver a tu bot activo en tu servidor de discord listo para escucharte o leerte, ¡Gracias por llegar hasta aquí!**