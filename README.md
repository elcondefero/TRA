# tra - traductor EN<->ES en la terminal

Traductor de ingles a espanol (y viceversa) para la terminal de Linux.
Modo interactivo, pipe, cache local y respaldo multi-motor
(Google gtx, MyMemory, PONS).

## Instalacion
    sudo pip3 install --break-system-packages deep-translator requests
    sudo cp tra /usr/local/bin/ && sudo chmod +x /usr/local/bin/tra

## Uso
    tra "hello world"      en -> es
    tra -r "hola mundo"    es -> en
    echo hi | tra
    tra                    modo interactivo (/r invierte, /q sale)
