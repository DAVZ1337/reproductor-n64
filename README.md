# Reproductor de Nintendo 64 — paquete para tu web

Web estática lista para subir: cada visitante añade su propia ROM
(.z64, .n64, .v64 o .zip) y juega en su navegador. No hay servidor ni
base de datos, y el paquete no incluye ninguna ROM: los archivos se
procesan con un módulo Rust/WebAssembly y se guardan solo en el
navegador de cada visitante (biblioteca, partidas, perfiles de mando
y teclado y ajustes). El núcleo de emulación mupen64plus se descarga
de su CDN oficial (cdn.emulatorjs.org) la primera vez que se juega.

## Estructura del paquete

```
index.html            <- la web completa (interfaz + lógica + módulo Rust WASM incrustado)
_headers              <- cabeceras para Cloudflare Pages / Netlify (multihilo)
README.md             <- este archivo
.htaccess             <- solo para hosting Apache (en Cloudflare se ignora)
vercel.json           <- solo para Vercel (en Cloudflare se ignora)
```

## Subirlo a Cloudflare Pages (Direct Upload)

1. Deja el ZIP sin descomprimir.
2. Entra en dash.cloudflare.com -> **Workers & Pages** -> **Create**
   -> pestaña **Pages** -> **Upload assets**.
3. Ponle nombre al proyecto, por ejemplo `reproductor-n64`
   (tu dirección será `reproductor-n64.pages.dev`).
4. Arrastra el ZIP a la zona de subida y pulsa **Deploy site**.
5. Abre tu dirección: arriba debe poner «multihilo activado». Eso
   significa que el archivo `_headers` está aplicando el aislamiento
   cross-origin que el núcleo necesita para usar hilos.
6. Para actualizar: entra en el proyecto -> **Create new deployment**
   y arrastra el ZIP nuevo.

También puedes arrastrar la carpeta descomprimida en vez del ZIP;
lo importante es que `index.html` y `_headers` queden en la raíz.

## El archivo _headers (multihilo)

Debe ir junto a `index.html`, en la raíz de subida, con este contenido
exacto:

```
/*
  Cross-Origin-Opener-Policy: same-origin
  Cross-Origin-Embedder-Policy: require-corp
  Cross-Origin-Resource-Policy: same-origin
```

Con `require-corp` el navegador exige que los recursos de otros
dominios declaren que se pueden incrustar. El CDN del núcleo
(cdn.emulatorjs.org) y Google Fonts envían
`Cross-Origin-Resource-Policy: cross-origin`, así que la carga del
núcleo no se rompe. El reproductor solo activa los hilos
(`EJS_threads`) si `window.crossOriginIsolated` es verdadero; si las
cabeceras faltaran, jugaría en modo de un hilo y arriba pondría
«un hilo» en vez de «multihilo activado».

## Otras opciones

- **Netlify**: arrastra la carpeta descomprimida; usa el mismo
  `_headers` y va multihilo.
- **Vercel**: sube la carpeta; el `vercel.json` incluido pone las
  mismas cabeceras.
- **Hosting clásico (Apache)**: sube el contenido por FTP a
  `public_html`; el `.htaccess` incluido pone las cabeceras. Activa
  el HTTPS del dominio para que el mando funcione bien.
- **GitHub Pages**: sube el contenido descomprimido a un repositorio
  público y activa Settings -> Pages (rama `main`, carpeta raíz).
  Funciona, pero GitHub no permite cabeceras personalizadas, así que
  el núcleo irá sin multihilo y algo más justo de velocidad.
- **nginx**: añade en el bloque `server` o `location /`:

  ```
  add_header Cross-Origin-Opener-Policy "same-origin" always;
  add_header Cross-Origin-Embedder-Policy "require-corp" always;
  add_header Cross-Origin-Resource-Policy "same-origin" always;
  types { application/wasm wasm; }
  ```

## Notas

- Añade solo ROMs de juegos que poseas.
- En PC no se muestran joysticks virtuales; en móvil aparece el mando
  táctil. Se puede forzar en los ajustes (Automático/Mostrar/Ocultar).
- Los perfiles de mando y teclado se editan en la propia web y se
  guardan en el navegador de cada visitante.

## Repositorio de GitHub

Esta copia está preparada para GitHub: el módulo Rust/WebAssembly va
incrustado en `index.html`, así que no hace falta subir ningún archivo
binario suelto. Puedes conectar este repositorio con Cloudflare Pages
para desplegarlo con multihilo, o activar GitHub Pages (sin multihilo).
