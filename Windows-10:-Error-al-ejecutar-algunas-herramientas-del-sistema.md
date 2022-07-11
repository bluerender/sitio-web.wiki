A raiz de problemas de conexión de la red, al ejecutar el solucionador de problemas aparece el la advertencia, que realmente es un error:

![image](https://user-images.githubusercontent.com/108327516/178203239-4aba1c56-7501-4528-8de9-ba9408afc8f3.png)

Esto, **casi siempre es debido a archivos dañados del sistema**. Para solucionar esto, hay que realizar la siguiente secuencia de comandos sobre una ventana **CMD** que habremos abierto en modo **administrador**:

`Ejecutamos el comando: sfc /scannow``Seguimos con: dism.exe /online /cleanup-image /scanhealth`
`Finalizamos con: dism.exe /online /cleanup-image /Restorehealth`

(Tardará unos minutos en completarse estos comandos, unos más que otros)