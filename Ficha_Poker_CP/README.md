# Ficha CP

[V3 de doble cara lisa, sin surco](Doble_Lisa/) · [ZIP completo](Doble_Lisa/Ficha_CP_Lisa.zip) · [3MF para Bambu Studio](Doble_Lisa/Ficha_CP_Lisa.3mf)

[Versión de doble cara para Bambu Studio](Doble_Cara/) · [ZIP de doble cara](Doble_Cara/Ficha_CP_Doble.zip) · [ZIP de una cara](Ficha_CP.zip)

## Versión de una cara
![Vista superior de las mallas](Vista.png)

Abre **Ficha_CP.FCStd** en FreeCAD. La ficha mide 39 mm de diámetro y 3,3 mm de grosor. El reverso es liso. El logotipo y las ocho marcas ocupan los 0,6 mm superiores y quedan a ras.

Para cambiar el tamaño edita `DIAMETRO`, `GROSOR` e `INCRUSTACION` en **Ficha_CP.FCMacro** y ejecútala desde el menú Macro. Se crea una carpeta nueva dentro de `Ideas3D_Exportaciones/Ficha_CP` en tu carpeta de usuario.

En Bambu Studio importa ambos STL juntos como un único objeto con dos partes. Conserva sus coordenadas relativas. Asigna blanco a Base_Blanca y negro a CP_y_marcas. Imprime con el reverso en la cama. Las medidas se han estimado a partir de la foto. Haz una prueba antes de imprimir un lote.
