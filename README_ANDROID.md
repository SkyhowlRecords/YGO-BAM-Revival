# YGO BAM Revival 0.29 · APK y expansión OBB

La aplicación funciona sin Internet. El APK incluye el juego y una ilustración de muestra. Para usar tu carpeta completa, genera el OBB en tu PC.

## 1. Generar el OBB en Windows

1. Extrae el ZIP de fuentes completo.
2. Instala Python 3 si aún no lo tienes. En CMD ejecuta una vez `py -m pip install Pillow` (requiere Internet para instalar Pillow).
3. Arrastra la carpeta `Cartas_jpg` sobre `crear_obb.bat`, dentro de la carpeta extraída.
4. Espera a que termine. Se creará `main.29.com.ygobam.revival.obb` junto al APK. Reserva espacio libre para los archivos temporales y el OBB.

El empaquetador acepta JPG, PNG y WebP con el código numérico de la carta como nombre. Recorta la zona de ilustración de los formatos reconocidos. Conserva la carpeta original.

## 2. Instalar en Android

1. Copia e instala `YGO_BAM_Revival_0_29_obb_debug.apk`. Android puede pedir permiso para instalar desde esa fuente.
2. Abre la app una vez y ciérrala.
3. Conecta el celular por USB en modo transferencia de archivos. Copia el OBB a `Almacenamiento interno/Android/obb/com.ygobam.revival/`. Si no existe, crea la carpeta con ese nombre si tu dispositivo lo permite.
4. Abre de nuevo la app. La primera carga extrae la expansión y puede tardar varios minutos. Mantén la app abierta.

No descomprimas ni renombres el OBB. En algunos Android el gestor de archivos o la conexión USB restringen Android/obb. Si no puedes copiarlo, se puede usar ADB desde la PC con depuración USB autorizada. No copies archivos a DCIM ni Pictures.

## Espacio y límites

Esta versión de prueba extrae el contenido del OBB a los datos privados de la app. Se necesita espacio para el OBB y otra copia extraída. Las ilustraciones no se guardan en la galería. Si no encuentra el OBB, el juego abre con la muestra incluida. Para volver a cargar una expansión modificada, cierra y abre la app.

La compilación es de depuración. Se verificaron la estructura del APK, un OBB de muestra y las pruebas JavaScript en escritorio. No se ha probado la instalación ni la extracción en un dispositivo Android real. No se migra explícitamente el progreso de versiones anteriores.

## Recompensas

Cada victoria entrega una carta aleatoria. Probabilidades de categoría BAM: común 65%, rara 25%, superrara 9%, ultrarrara 1%. Se permiten duplicados. La tienda sigue pendiente.
