# Actualización del Protocolo oai-pmh

### ingresar con usuario dspace

### abrir el crontab
```
crontab -e
```
### Añadir las lineas de actualización de oai-pmh al ultimo 
```
00 01 * * * /dspace/bin/dspace oai clean-cache
30 01 * * * /dspace/bin/dspace oai import -c
```

# Actualización d