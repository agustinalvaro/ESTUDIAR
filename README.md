# Proyecto de Reseñas de Productos - React + MUI + Bootstrap

## Descripción

Este proyecto es un sistema de visualización y envío de reseñas de productos, construido con **React**, **React Router**, **React Hook Form**, **Material-UI (MUI)** y **React-Bootstrap**. Permite:

- Mostrar productos con su información detallada.
- Enviar reseñas con nombre, puntuación y comentario.
- Mostrar una lista de reseñas existentes y el promedio de calificaciones.
- Mensajes de éxito y error mediante **react-hot-toast**.
- Estilos y animaciones modernas con MUI y CSS personalizado.

---

## Instalación

1. Clona el repositorio:

```bash
git clone <URL_DEL_REPOSITORIO>
cd <NOMBRE_DEL_PROYECTO>
Instala dependencias:

bash
Copiar código
npm install
Inicia la aplicación:

bash
Copiar código
npm start
Estructura del Proyecto
bash
Copiar código
src/
 ├─ components/
 │   ├─ ReviewForm.jsx       # Formulario para agregar reseñas
 │   ├─ ReviewsList.jsx      # Lista de reseñas y promedio
 │   └─ ProductosRender.jsx  # Renderiza productos (usado en ProductList)
 ├─ pages/
 │   ├─ ProductDetail.jsx    # Página de detalle de producto con reseñas
 │   └─ ProductList.jsx      # Página de listado de productos
 ├─ services/
 │   └─ reviewService.js     # Funciones de API para reseñas
 ├─ utils/
 │   └─ clientAxios.js       # Cliente Axios configurado
 └─ css/
     └─ productDetail.css    # Estilos del detalle de producto
Librerías principales
Librería	Uso
react	Base del proyecto, manejo de componentes, hooks y estado.
react-router-dom	Navegación entre páginas (ProductList, ProductDetail).
react-bootstrap	Componentes UI como Container, Spinner, Alert, Card.
@mui/material	Inputs, botones, tipografía y layouts modernos.
react-hook-form	Manejo de formularios y validación.
react-hot-toast	Mostrar notificaciones (éxito o error).
axios	Peticiones HTTP al backend.

Explicación de Componentes
ProductDetail.jsx
Obtiene el id del producto desde la URL (useParams).

Usa useEffect para cargar el producto con clientAxios.

Maneja estados de:

product → información del producto.

loading → carga mientras se obtiene el producto.

error → mensajes de error si falla la petición.

refresh → usado para actualizar la lista de reseñas tras agregar una.

Renderiza:

Imagen, nombre, precio, descripción y stock.

ReviewForm para enviar reseñas.

ReviewsList para mostrar las reseñas existentes.

ReviewForm.jsx
Usa react-hook-form para manejar el formulario:

user, rating, comment.

Usa Controller para integrar los inputs de MUI.

onSubmit:

Llama a createReview del servicio.

Resetea el formulario.

Muestra un toast.success si fue exitoso.

Llama onReviewAdded para actualizar la lista de reseñas.

Muestra errores de validación debajo de cada input.

ReviewsList.jsx
Maneja estados:

reviews → lista de reseñas.

average → promedio de calificaciones.

loading → indicador de carga.

error → mensajes de error.

useEffect para cargar reseñas y promedio usando getReviewsByProduct y getAverageRating.

Renderiza:

Promedio de estrellas.

Cada reseña en un Card.

Mensajes cuando no hay reseñas o hay error.

reviewService.js
Funciones para interactuar con la API:

javascript
Copiar código
export const getReviewsByProduct = async (productId) => {...};
export const createReview = async (reviewData) => {...};
export const getAverageRating = async (productId) => {...};
Todas usan clientAxios para peticiones HTTP.

Flujo de interacción
El usuario visita un producto (ProductDetail).

El componente carga la información del producto.

ReviewsList obtiene y muestra reseñas existentes y promedio.

El usuario completa ReviewForm y envía:

La reseña se guarda mediante createReview.

Se muestra un toast de éxito.

ReviewsList se refresca automáticamente mostrando la nueva reseña.

Notas de estudio
Hooks importantes:

useState → manejo de estado local.

useEffect → efectos secundarios (cargar datos).

Props y callbacks:

onReviewAdded pasa información del hijo al padre para refrescar listas.

Manejo de formularios:

react-hook-form simplifica validación y manejo de inputs.

Integración UI:

MUI para inputs y botones.

Bootstrap para alerts, cards y spinner.

Estilos
Mezcla de Bootstrap y CSS propio (productDetail.css) para layout responsive.

Uso de MUI sx props para diseño rápido en ProductList.jsx.

Conclusión
Este proyecto combina:

React básico (componentes, props, hooks).

React Router para navegación.

React Hook Form para formularios.

Integración de librerías UI (MUI + Bootstrap).

Llamadas API con Axios.

Manejo de estados de carga y error.

Es un buen ejemplo para estudiar cómo construir un sistema de reseñas moderno en React.

yaml
Copiar código

---

### Cómo usarlo

1. Copia todo el contenido en un archivo nuevo: `README.md`.
2. Ábrelo con VSCode o cualquier editor para leerlo.
3. Puedes usar `Markdown Preview` para verlo formateado.