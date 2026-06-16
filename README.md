# Vue 3 + Firebase Authentication + Pinia + Router

**Créditos:** Sección 10 del Curso de Vue de Bluuweb  
📚 [Ir al curso](https://www.udemy.com/course/curso-vue)
📚 [Ir a pagina de bluuweb donde se muestra la info de pasos realizados](https://bluuweb.github.io/vue-udemy/26-pinia/)

## 📋 Descripción del Proyecto

Este proyecto de ejemplo demuestra cómo construir una aplicación Vue 3 con autenticación Firebase, gestión de estado con Pinia y enrutamiento con Vue Router. Es un proyecto educativo ideal para aprender tecnologías modernas de Vue.js.

## 🎯 Temas Principales del Curso

### 1. **Vue 3 - Composition API**
- Uso de `<script setup>` para componentes simplificados
- Reactividad con `ref()` y `reactive()`
- Manejo de directivas como `v-if`, `v-model`, `@click`

### 2. **Vue Router 4**
- Configuración de rutas y navegación
- Componentes: `router-link` y `router-view`
- **Rutas protegidas**: Implementación de guards (`beforeEnter`) para proteger rutas que requieren autenticación
- Redirección automática de usuarios no autenticados

### 3. **Pinia - Gestión de Estado**
- Creación de stores con `defineStore()`
- State management centralizado para datos del usuario
- Actions para operaciones asincrónicas
- Persistencia del estado del usuario durante la sesión

### 4. **Firebase Authentication (v9+)**
- Registro de usuarios con `createUserWithEmailAndPassword()`
- Inicio de sesión con `signInWithEmailAndPassword()`
- Cierre de sesión con `signOut()`
- Verificación de estado de autenticación con `onAuthStateChanged()`
- Manejo de sesiones y persistencia de usuario

### 5. **Arquitectura y Flujo de Autenticación**
- **Store del Usuario (`user.js`)**: Centraliza toda la lógica de autenticación
- **Loading States**: Indicadores de carga (`loadingUser`, `loadingSession`) para mejorar UX
- **Validación de Formularios**: Validación básica en cliente
- **Estados Condicionales**: Mostrar/ocultar elementos según estado de autenticación

### 6. **Build con Vite**
- Configuración rápida de desarrollo
- Hot Module Replacement (HMR) para desarrollo eficiente
- Optimización de producción

## 🏗️ Estructura del Proyecto

```
src/
├── App.vue                 # Componente raíz con navbar
├── main.js                 # Entrada de la app (router + Pinia)
├── router.js               # Configuración de rutas y guards
├── firebaseConfig.js       # Inicialización de Firebase
├── stores/
│   └── user.js             # Store de Pinia para gestión de usuario
├── views/
│   ├── Home.vue            # Página protegida (requiere autenticación)
│   ├── Login.vue           # Formulario de login
│   └── Register.vue        # Formulario de registro
└── assets/                 # Recursos estáticos
```

## 🚀 Flujo de Autenticación

1. **Registro**: Usuario completa formulario → `registerUser()` → Firebase crea cuenta → Redirecciona a Home
2. **Login**: Usuario ingresa credenciales → `loginUser()` → Firebase verifica → Redirecciona a Home
3. **Protección de Rutas**: Al acceder a `/`, el guard `requireAuth` verifica si hay sesión activa
4. **Logout**: Click en botón → `logoutUser()` → Limpia userData → Redirecciona a Login
5. **Persistencia**: `onAuthStateChanged()` mantiene estado de sesión durante navegación

## 🔐 Características de Seguridad

- ✅ Rutas protegidas (solo usuarios autenticados acceden a Home)
- ✅ Verificación de sesión al cargar la app
- ✅ Manejo seguro de tokens Firebase
- ✅ Validación de campos en formularios
- ✅ Estados de carga para prevenir múltiples envíos

## 🛠️ Tecnologías Utilizadas

| Tecnología | Versión | Propósito |
|-----------|---------|----------|
| Vue | 3.2.25+ | Framework principal |
| Vue Router | 4.0.14+ | Enrutamiento |
| Pinia | 2.0.11+ | Gestión de estado |
| Firebase | 9.6.8+ | Autenticación y backend |
| Vite | 2.8.0+ | Bundler y dev server |

## 📝 Scripts Disponibles

```bash
npm run dev      # Inicia servidor de desarrollo
npm run build    # Compila para producción
npm run preview  # Vista previa de la build de producción
```

## 💡 Conceptos Clave Aprendidos

- ✨ Cómo integrar Firebase en aplicaciones Vue
- 🔄 Manejo de estado reactivo con Pinia
- 🛣️ Enrutamiento avanzado con guards
- 🔐 Autenticación y autorización
- 📱 Navegación condicional basada en estado
- ⏳ Gestión de estados de carga
- 🎯 Validación de formularios
- 🚀 Estructura profesional de aplicaciones Vue

