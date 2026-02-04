# Cómo Publicar tu Tienda SV Quintanilla en Línea

Tu tienda está lista para ser publicada en internet. Aquí te muestro las opciones más fáciles y rápidas.

---

## OPCIÓN 1: VERCEL (La más fácil - RECOMENDADA)

Vercel es la plataforma oficial para Next.js. Es gratuita y toma 2 minutos.

### Pasos:

1. **Descarga tu proyecto**
   - Haz click en los 3 puntos arriba a la derecha de v0
   - Selecciona "Download ZIP"
   - Descomprime la carpeta

2. **Crea una cuenta en Vercel**
   - Ve a https://vercel.com
   - Click en "Sign Up"
   - Regístrate con GitHub, Google o email

3. **Conecta tu proyecto**
   - En Vercel, click en "Add New... > Project"
   - Selecciona "Import Git Repository"
   - Conecta tu repositorio de GitHub
   - Vercel automáticamente detectará que es Next.js
   - Click en "Deploy"

4. **Listo**
   - Tu tienda estará en línea en ~3 minutos
   - URL: algo como `sv-quintanilla.vercel.app`
   - URL personalizada: puedes comprar dominio en Vercel

### Ventajas:
- Completamente gratis
- Dominio personalizado barato ($12 USD/año)
- SSL/HTTPS automático
- Actualizaciones en tiempo real
- Soporte profesional

---

## OPCIÓN 2: GITHUB PAGES (Gratis pero requiere más pasos)

Si quieres una URL como `tuusuario.github.io`

### Pasos:

1. **Crea repositorio en GitHub**
   - Ve a https://github.com/new
   - Nombre: `sv-quintanilla`
   - Crea repositorio

2. **Sube tu proyecto a GitHub**
   ```bash
   git init
   git add .
   git commit -m "Tienda SV Quintanilla"
   git branch -M main
   git remote add origin https://github.com/tuusuario/sv-quintanilla.git
   git push -u origin main
   ```

3. **Habilita GitHub Pages**
   - Ve a Settings del repositorio
   - Scroll a "Pages"
   - Source: "Deploy from a branch"
   - Branch: main
   - Folder: root
   - Save

4. **Listo**
   - Tu sitio estará en `https://tuusuario.github.io/sv-quintanilla`

---

## OPCIÓN 3: NETLIFY (Gratis y muy fácil)

Similar a Vercel pero con interfaz un poco diferente.

### Pasos:

1. **Descarga tu proyecto** (como en Opción 1)

2. **Ve a Netlify**
   - https://netlify.com
   - Click en "Sign Up"

3. **Conecta GitHub o arrastra carpeta**
   - Opción A: Conecta GitHub (como Vercel)
   - Opción B: Drag & drop tu carpeta `dist` después de hacer `npm run build`

4. **Netlify deployará automáticamente**
   - URL: `sv-quintanilla.netlify.app`
   - Actualizaciones automáticas desde GitHub

---

## OPCIÓN 4: TU PROPIO SERVIDOR (Para usuarios avanzados)

Si tienes servidor propio (DigitalOcean, Heroku, AWS, etc.)

### Requerimientos:
- Node.js instalado
- npm o yarn
- Acceso SSH a tu servidor

### Pasos:

1. **Sube archivos a tu servidor**
2. **Instala dependencias**
   ```bash
   npm install
   ```
3. **Construye el proyecto**
   ```bash
   npm run build
   ```
4. **Inicia el servidor**
   ```bash
   npm run start
   ```
5. **Usa PM2 para mantenerlo activo**
   ```bash
   npm install -g pm2
   pm2 start npm -- start
   pm2 startup
   pm2 save
   ```

---

## DOMINIO PERSONALIZADO

### Opción A: Dominio en Vercel
1. En dashboard de Vercel > Settings > Domains
2. Agrega tu dominio
3. Costo: $12 USD/año aprox.

### Opción B: Compra dominio en otro lado
1. Compra en GoDaddy, Namecheap, Google Domains, etc.
2. En tu proveedor de hosting (Vercel/Netlify):
   - Agrega dominio
   - Copia DNS records
3. En tu registrador de dominio:
   - Reemplaza nameservers con los de tu hosting
4. Espera 24 horas para que se propague

---

## PASOS RÁPIDOS SI YA TIENES GITHUB

Si ya tienes repositorio en GitHub:

1. En v0, click en Settings (sidebar izquierdo)
2. Conecta con GitHub
3. v0 creará rama automáticamente
4. Click en "Publish" (arriba a derecha)
5. Selecciona Vercel
6. Vercel deployará tu sitio automáticamente

---

## DESPUÉS DE PUBLICAR

### Agregar productos:
1. Ve a tu tienda online > Panel Admin (link en header)
2. Contraseña: `2005`
3. Agrega productos con fotos
4. Se guardan automáticamente en tu navegador

### Personalizar:
- Cambia colores en `app/globals.css`
- Modifica textos en componentes
- Agrega nuevas categorías si quieres
- Customiza footer y header

---

## CHECKLIST ANTES DE PUBLICAR

- [ ] Todos tus productos cargados en el admin
- [ ] Fotos de buena calidad (mínimo 6 por producto)
- [ ] Precios correctos
- [ ] Descripciones claras
- [ ] Dominio personalizado (opcional pero recomendado)
- [ ] Email de contacto actualizado

---

## SOPORTE

Si tienes problemas:

1. **Errores en deployment**: Revisa logs en Vercel/Netlify
2. **Problemas locales**: Asegúrate de tener Node.js v18+
3. **Imágenes no cargan**: Verifica que sean JPEG/PNG
4. **Contacto**: info@svquintanilla.com

---

## RESUMEN RECOMENDADO

**LA OPCIÓN MÁS FÁCIL:**

1. Click en "Download ZIP" en v0
2. Descomprime
3. Ve a Vercel.com
4. Conecta GitHub o sube proyecto
5. Click "Deploy"
6. Tu tienda está online en 5 minutos

**Costo: GRATIS**
**Tiempo: 5 minutos**
**Dominio personalizado: $12 USD/año**

¡Tu tienda está lista para vender!
