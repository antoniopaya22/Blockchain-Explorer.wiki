# Prerrequisitos

Todos los pasos de este documento están realizados para un sistema operativo Ubuntu, en caso de disponer de otro sistema operativo se deberán adaptar a este sistema operativo las instrucciones necesarias para poder ejecutarlas.

## Preparación del entorno

Una vez levantada la blockchain, podremos levantar el explorador. Para ello deberemos clonar el repositorio con la órden:

```
git clone https://github.com/antonioalfa22/Blockchain-Explorer.git
```

Una vez realizado esto deberemos copiar las claves generadas al levantar la red a una carpeta llamada **keys** dentro del repositorio. En el repositorio se proporciona un script que copia las claves necesarias de forma automática, para ello se deben ejecutar las siguientes instrucciones:

```
chmod +x copyKeys.sh
sudo ./copyKeys.sh ~/Fabric-Network
```

Una vez copiadas las claves solo tendremos que instalar los paquetes mediante `npm install`.
