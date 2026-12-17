# Proyecto 1 · Pasos forenses

En esta práctica creé una imagen de un disco de 1 GiB en Kali Linux y la transferí a Windows por dos vías, SSH y WinSCP. En Ubuntu WSL comprobé que podía montar la imagen y leer el mensaje guardado en `prueba.txt`.

## 1. Comprobación del disco en Kali Linux

Comparé el SHA-256 del disco original `/dev/sdb` con el de `disco.img`. Los dos valores coinciden, lo que confirma que la imagen conserva el contenido del disco.

![Tamaño de disco.img y comparación de los dos hashes en Kali](evidencias/01-integridad.webp)

## 2. Transferencia mediante SSH y dd

Desde Ubuntu WSL inicié la conexión SSH con Kali y recibí la imagen completa. El SHA-256 del archivo recibido coincide con el calculado en Kali.

![Transferencia de 1 GiB desde Kali y verificación en WSL](evidencias/02-ssh.webp)

## 3. Montaje en modo de solo lectura

Monté la imagen ext4 en `/mnt/disco_kali`. La opción `ro` indica que el montaje es de solo lectura. Al abrir `prueba.txt` pude leer «hola soy dani desde kali».

![Montaje de loop0 y lectura del mensaje en WSL](evidencias/03-montaje.webp)

## 4. Copia con WinSCP

Conecté WinSCP a Kali y descargué `disco.img` a la carpeta Documentos de Windows. En el panel izquierdo se ve la copia local y en el derecho, el archivo de origen.

![Archivo disco.img en Windows y en Kali dentro de WinSCP](evidencias/04-winscp.webp)

## 5. Comprobación de la segunda copia

Monté la copia de WinSCP en `/mnt/disco_winscp`. El comando `lsblk -f` muestra los dos montajes con el mismo identificador de sistema de archivos. En la segunda copia también pude leer el mensaje original.

![Dos unidades montadas en WSL y contenido de prueba.txt](evidencias/05-comprobacion.webp)

## 6. Disco virtual VHD en Ubuntu WSL

### Identificación del disco

Comparé la salida de `lsblk` antes y después de conectar `ubu.vhd`. El disco nuevo aparece como `/dev/sdf` y tiene 1 GiB. La raíz de Ubuntu sigue en `/dev/sde`.

![Comparación de los discos antes y después de conectar el VHD](evidencias/06-disco-virtual.webp)

### Creación de la partición

Creé la primera partición del disco virtual. Con `lsblk` comprobé que `/dev/sdf1` aparece debajo de `/dev/sdf` y ocupa 1023 MiB.

![Partición sdf1 dentro del disco virtual sdf](evidencias/07-particion.webp)

### Lectura del archivo de prueba

Con `ls -la ~/disco` comprobé que la carpeta contiene `prueba.txt`. Al ejecutar `cat ~/disco/prueba.txt` leí el mensaje «Hola soy Dani desde mi disco virtual».

![Listado de la carpeta disco y lectura de prueba.txt](evidencias/08-mensaje.webp)
