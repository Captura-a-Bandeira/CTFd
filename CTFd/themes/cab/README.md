# Instalar el tema «cab» en una instancia nueva de CTFd

El tema «cab» le da a CTFd el aspecto de [capturaabandeira.es](https://capturaabandeira.es/): modo oscuro, paleta azul y una portada con el logo sobre el mapa de Santiago. Estos son los pasos para ponerlo en marcha en una instancia recién instalada. Los comandos se ejecutan desde la raíz del repositorio de CTFd.

## 1. Compilar los estilos (solo si los has cambiado)

`static/` ya viene compilado. Si tocas algo en `assets/` (SCSS, JS o imágenes), vuelve a generarlo antes de desplegar:

```
cd CTFd/themes/cab  
yarn install --frozen-lockfile  
yarn build
```

Necesitas Node y Yarn en la máquina donde compiles, que no tiene por qué ser el servidor.

## 2. Activar el tema

1. Entra en CTFd con la cuenta de administración.

2. Ve a **Admin Panel → Config → Theme**.

3. En el desplegable **Theme**, elige `cab` y pulsa **Update**.

El cambio se aplica al momento a todos los usuarios.

## 3. Crear la portada

El contenido de la portada no forma parte del tema: es la página `index` que se guarda en la base de datos.

1. Ve a **Admin Panel → Pages** y abre la página con ruta `index`. Si no existe, créala con **Route** `index`.

2. Copia el contenido de `CTFd/themes/cab/hero-index.html`. El comentario del principio puedes quitarlo.

3. Pégalo en el editor y cambia **Format** a **HTML**. Con Markdown, la sangría del HTML puede acabar convertida en bloques de código.

4. Guarda la página.

La portada ocupa exactamente la pantalla, debajo de la barra superior, y el logo crece o se reduce según el tamaño de la pantalla. Los estilos están en `assets/scss/includes/cab/\_hero.scss`.

## 4. Comprobar que todo está bien

Abre la web en una ventana privada para verla como un participante sin sesión. Deberías ver:

- La barra superior oscura con el escudo y ningún botón para cambiar entre modo claro y oscuro.

- La portada con el mapa de fondo ocupando toda la pantalla, sin scroll.

- Una franja con el mapa y el título en mayúsculas al principio de Desafíos, Marcador, Usuarios y el resto de páginas.

## Actualizar el tema en una instancia que ya está en marcha

Las plantillas HTML se recargan solas. El CSS y el JS no, porque CTFd guarda en Redis durante 5 minutos la lista de ficheros compilados (`static/manifest.json`), y hasta que caduca sigue sirviendo los antiguos.

Puedes esperar esos 5 minutos o borrar solo esa entrada de la caché:

```
docker compose exec cache sh -c 'redis-cli --scan --pattern "flask\_cache\_CTFd.utils.\_get\_asset\_json\*" | xargs -r redis-cli del'
```

No uses `redis-cli FLUSHALL` en producción. CTFd guarda las sesiones en el mismo Redis, así que vaciarlo cierra la sesión de todos los participantes.

## Dónde está cada cosa

| Qué | Fichero |
| - | - |
| Paleta en las variables de Bootstrap | `assets/scss/main.scss` |
| Colores como variables CSS (`--cab-\*`) | `assets/scss/includes/cab/\_tokens.scss` |
| Botones, barra, tablas, formularios, modales | `assets/scss/includes/cab/\_components.scss` |
| Portada | `assets/scss/includes/cab/\_hero.scss` y `hero-index.html` |
| Cabecera de cada página | `assets/scss/includes/components/\_jumbotron.scss` |
| Tarjetas de los retos | `assets/scss/includes/components/\_challenge.scss` |
| Estructura HTML | `templates/base.html` y `templates/components/navbar.html` |
| Imágenes (logos, mapa, favicon) | `assets/img/` |


