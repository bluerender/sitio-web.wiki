A raiz de problemas de conexión de la red, al ejecutar el solucionador de problemas aparece el la advertencia, que realmente es un error:

![image](https://user-images.githubusercontent.com/108327516/178203239-4aba1c56-7501-4528-8de9-ba9408afc8f3.png)

Esto, **casi siempre es debido a archivos dañados del sistema**. Para solucionar esto, hay que realizar la siguiente secuencia de comandos sobre una ventana **CMD** que habremos abierto en modo **administrador**:

1. `Ejecutamos el comando: sfc /scannow`

1. `Seguimos con: dism.exe /online /cleanup-image /scanhealth`

1. `Finalizamos con: dism.exe /online /cleanup-image /Restorehealth`

_(Tardará unos minutos en completarse estos comandos, unos más que otros)_

***
Explicación de los comandos.
***
El comando _**sfc /scannow**_ examinará todos los archivos de sistema protegidos y remplaza los archivos dañados con una copia en caché ubicada en una carpeta comprimida en %WinDir%\System32\dllcache

El marcador de posición %WinDir% representa la carpeta del sistema operativo Windows.

Al finalizar el proceso puede mostrarse el siguiente mensaje:

Se completó la comprobación de 100%.

Protección de recursos de Windows encontró archivos dañados y los reparó correctamente.
Para las reparaciones en línea, los detalles se encuentran en el archivo de registro de CBS ubicado en
%windir%\Logs\CBS\CBS.log. Por ejemplo, %WinDir%\Logs\CBS\CBS.log. Para las reparaciones
sin conexión, los detalles se encuentran en el archivo de registro que proporciona la marca /OFFLOGFILE.

