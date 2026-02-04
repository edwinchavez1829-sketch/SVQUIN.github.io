# SV Quintanilla - Tienda de Ropa Online

Tienda de e-commerce moderna para vender ropa usada y nueva, construida con Next.js 16, React 19 y Tailwind CSS.

## Características

- **Página Principal**: Hero atractivo, categorías destacadas y productos en tendencia
- **6 Categorías de Productos**: Mujer, Hombre, Niños, Joyería, Hogar, Calzado
- **Panel de Administración**: Gestión completa de productos con autenticación
- **Carrito de Compras**: Sistema funcional de carrito persistente
- **Galería de Imágenes**: Mínimo 6 imágenes por producto
- **Estados de Producto**: Nuevo, Usado, Como Nuevo, Buen Estado
- **Diseño Responsive**: Optimizado para móvil y desktop
- **Estilos Tipo Nike**: Diseño limpio, minimalista y profesional

## Acceso

### Panel de Administración

- **URL**: `/admin`
- **Contraseña**: `2005`
- **Funciones**:
  - Agregar nuevos productos
  - Cargar hasta 6 imágenes por producto
  - Establecer precio y estado
  - Eliminar productos
  - Ver total de productos en inventario

### Cliente

- **URL Principal**: `/`
- **Categorías**: `/categoria/[mujer|hombre|ninos|joyeria|hogar|calzado]`
- **Producto Individual**: `/producto/[id]`
- **Carrito**: `/carrito`

## Cómo Usar

### 1. Agregar Productos (Admin)

1. Ve a `/admin`
2. Ingresa la contraseña: `2005`
3. Haz clic en "Agregar Nuevo Producto"
4. Completa los siguientes campos:
   - Nombre del producto
   - Precio
   - Categoría
   - Estado (Nuevo/Usado/Como Nuevo/Buen Estado)
   - Descripción (opcional)
   - URLs de imágenes (mínimo 6)

### 2. Cargar Imágenes

Las imágenes deben ser URLs de internet. Puedes usar servicios gratuitos como:
- [Imgur.com](https://imgur.com)
- [Imgbb.com](https://imgbb.com)
- [Cloudinary](https://cloudinary.com)

O simplemente pegar URLs de imágenes existentes en internet.

### 3. Visualizar Productos

Los clientes pueden:
- Ver productos en la página principal
- Filtrar por categoría
- Ordenar por nombre o precio
- Ver galería de imágenes del producto
- Agregar productos al carrito
- Proceder al carrito

## Almacenamiento de Datos

La tienda utiliza **localStorage** del navegador para almacenar:
- Productos agregados
- Carrito de compras
- Sesión del administrador

**Nota**: Los datos se guardan localmente en el navegador. Para usar en producción, se recomienda conectar a una base de datos real (Supabase, Neon, etc).

## Tecnologías Utilizadas

- **Next.js 16**: Framework React con renderizado del servidor
- **React 19**: Librería UI con hooks modernos
- **Tailwind CSS v4**: Estilos utilitarios
- **Lucide Icons**: Iconografía
- **shadcn/ui**: Componentes UI reutilizables
- **TypeScript**: Tipado estático

## Estructura del Proyecto

```
app/
├── page.tsx                 # Página principal
├── admin/
│   ├── page.tsx            # Login del admin
│   └── dashboard/
│       └── page.tsx        # Panel de admin
├── categoria/
│   └── [slug]/page.tsx     # Página de categorías
├── producto/
│   └── [id]/page.tsx       # Detalles del producto
├── carrito/
│   └── page.tsx            # Carrito de compras
└── layout.tsx              # Layout principal

components/
├── header.tsx              # Encabezado con navegación
├── footer.tsx              # Pie de página
├── product-card.tsx        # Tarjeta de producto
└── ui/                     # Componentes shadcn/ui
```

## Instalación

1. **Descargar el proyecto**
   - Haz clic en el botón "Download ZIP" en v0
   - O clona el repositorio si está en GitHub

2. **Instalar dependencias**
   ```bash
   npm install
   ```

3. **Ejecutar localmente**
   ```bash
   npm run dev
   ```

4. **Acceder**
   - Abre `http://localhost:3000`

## Opciones de Mejora

Para usar en producción, considera:

1. **Base de Datos Real**
   - Integra Supabase o Neon
   - Almacena productos de forma persistente

2. **Autenticación Segura**
   - Implementa Auth.js o Supabase Auth
   - Mejor seguridad para el admin

3. **Procesamiento de Pagos**
   - Integra Stripe o Mercado Pago
   - Completa el flujo de compra

4. **Almacenamiento de Imágenes**
   - Integra Vercel Blob o Cloudinary
   - Carga directa de imágenes

5. **Email y Notificaciones**
   - Notificaciones de pedidos
   - Confirmaciones por email

## Personalización

### Cambiar Logo/Nombre

Edita `/components/header.tsx` línea 27:
```tsx
<div className="font-black text-3xl text-black">SV</div>
```

### Cambiar Colores

Edita `/app/globals.css` para modificar los colores del tema:
```css
--primary: #000000;
--accent: #ffc001;
```

### Agregar Categorías

Edita la array `categories` en:
- `/components/header.tsx`
- `/app/page.tsx`
- Crea rutas en `/app/categoria/[slug]/page.tsx`

## Soporte

Si necesitas ayuda:
1. Revisa la estructura de los archivos
2. Verifica la consola del navegador para errores
3. Asegúrate de usar URLs válidas para las imágenes
4. La contraseña del admin es: **2005**

## Licencia

Proyecto de demostración. Úsalo libremente para tu tienda de ropa.

---

**Creado con v0 by Vercel** - La mejor forma de construir aplicaciones web modernas.
