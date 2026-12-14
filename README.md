# tra - traductor EN<->ES en la terminal

Traductor ingles/espanol para terminal con modo interactivo, pipe y cache.

## Instalacion

    sudo pip3 install --break-system-packages deep-translator requests
    sudo cp tra /usr/local/bin/ && sudo chmod +x /usr/local/bin/tra

## Uso

    tra "hello world"
    tra -r "hola mundo"
    echo hi | tra
    tra
