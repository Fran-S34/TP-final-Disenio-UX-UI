# Instrucciones para completar la instalación de Flaticon

He integrado Flaticon en tu proyecto. Para que los iconos funcionen correctamente, necesitas seguir estos pasos:

## Pasos para completar la instalación:

1. **Visita Flaticon** (https://www.flaticon.es/)

2. **Crea una colección de iconos** con los siguientes iconos:
   - Tijeras (scissors)
   - Navaja (razor)
   - Secador de pelo (hair dryer)
   - Mascarilla facial (facial mask)
   - Tratamiento capilar (hair treatment)
   - Cera (wax)
   - Cuidado del cabello (hair care)
   - Boda (wedding)
   - Carrito de compras (shopping cart)
   - Búsqueda (search)
   - Flecha hacia abajo (chevron down)
   - Ubicación (location)
   - Teléfono (phone)
   - Email
   - Reloj (clock)

3. **Descarga la colección como fuente de iconos**:
   - Ve a tu colección en Flaticon
   - Haz clic en "Descargar colección"
   - Selecciona "Fuente de iconos"
   - Descarga el archivo ZIP

4. **Extrae los archivos**:
   - Descomprime el archivo ZIP descargado
   - Copia los archivos de fuente a la carpeta `fonts/` en tu proyecto:
     - `Flaticon.eot`
     - `Flaticon.woff2`
     - `Flaticon.woff`
     - `Flaticon.ttf`
     - `Flaticon.svg`

5. **Actualiza el archivo `flaticon.css`**:
   - Abre el archivo `flaticon.css` que viene en la descarga
   - Reemplaza el contenido del archivo `flaticon.css` en tu proyecto con el archivo descargado
   - O actualiza manualmente los códigos Unicode (content: "\f100") con los códigos reales de tus iconos

6. **Asegúrate de que la estructura de carpetas sea**:
   ```
   tu-proyecto/
   ├── fonts/
   │   ├── Flaticon.eot
   │   ├── Flaticon.woff2
   │   ├── Flaticon.woff
   │   ├── Flaticon.ttf
   │   └── Flaticon.svg
   ├── flaticon.css
   ├── styles.css
   └── index.html
   ```

## Nota sobre atribución:

Si no tienes una suscripción Premium de Flaticon, debes incluir una atribución en tu página web. Puedes agregarla en el footer:

```html
<p>Iconos diseñados por <a href="https://www.flaticon.es/autores/nombre-del-autor">Nombre del Autor</a> de <a href="https://www.flaticon.es/">Flaticon</a></p>
```

## Iconos utilizados en el proyecto:

- `flaticon-scissors` - Hair Cut
- `flaticon-razor` - Shaving
- `flaticon-hair-dryer` - Hair Dye
- `flaticon-facial-mask` - Facial
- `flaticon-hair-treatment` - Keratin Treatment
- `flaticon-wax` - Hair Removal
- `flaticon-hair-care` - Hair Treatment
- `flaticon-wedding` - Wedding Package
- `flaticon-shopping-cart` - Carrito de compras (navegación)
- `flaticon-search` - Búsqueda (navegación)
- `flaticon-chevron-down` - Flecha dropdown (navegación)
- `flaticon-location` - Ubicación (contacto)
- `flaticon-phone` - Teléfono (contacto)
- `flaticon-email` - Email (contacto)
- `flaticon-clock` - Reloj/Horarios (contacto)

