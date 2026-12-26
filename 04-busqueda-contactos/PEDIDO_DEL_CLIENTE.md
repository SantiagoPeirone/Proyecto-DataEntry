# Pedido del cliente (simulado)

> Hola, vendo un sistema de turnos online y quiero ofrecerlo a gimnasios. Necesito una lista de **50 gimnasios** de una ciudad para contactarlos.
>
> De cada uno quiero: nombre, dirección, barrio o zona, teléfono, email, sitio web, Instagram, si ya ofrece turnos online (Sí / No / No se sabe), la página de donde sacaste los datos y la fecha en que lo verificaste.
>
> No quiero repetidos ni locales cerrados. Si un dato no está publicado, prefiero que quede marcado a que lo inventes.
>
> Al final decime cuáles contactarías primero y por qué.

## Qué entregar

1. `02_processed_data/contactos.xlsx`: la lista y una hoja `Resumen` (cuántos tienen teléfono, email, web y turnos online).
2. `04_documentation/mensaje_entrega.md`: qué encontraste, qué faltó y tu recomendación.

## Reglas

- Solo datos **del negocio** publicados por el propio negocio o en directorios públicos. Nada de teléfonos o perfiles personales.
- Carga manual, sin programas que descarguen datos de forma automática.
- Dato faltante: `No publicado`.
- Guardá en `01_raw_data/` tus notas o el primer borrador sin limpiar.
- Anotá cuánto tardás.

## Antes de publicarlo en tu portfolio

La lista tiene datos de negocios reales. No la subas completa: publicá una **muestra con los datos ocultos** (por ejemplo `11 4*** **21`) o con nombres inventados. `.gitignore` ya deja afuera los archivos reales de este proyecto.
