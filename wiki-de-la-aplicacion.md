🚗 MoviSimple - Wiki del Proyecto /video de sustentacion del proyecto: https://drive.google.com/file/d/1C4W-6oAtYRKMGPXv_HNml8z7MyDe73gB/view?usp=sharing 

¡Bienvenido a la documentación oficial de MoviSimple Una aplicación web que simula solicitudes de viaje óptimas utilizando el algoritmo de Dijkstra.

## 📖 Descripción del Proyecto

MoviSimple es una aplicación web desarrollada con **Vanilla JavaScript** que permite a los usuarios:

- 🔐 Registrarse e iniciar sesión** de forma segura
- 🗺️ Visualizar un grafo interactivo** de 6 nodos representando ubicaciones
- 🎯 Seleccionar origen y destino** para calcular rutas
- 🧮 Calcular la ruta más corta** usando el algoritmo de Dijkstra
- 🎬 Ver animaciones** del recorrido paso a paso
- 💰 Obtener estimaciones de costo** del viaje

## 🏗️ Arquitectura del Sistema

MoviSimple/
├── 📁 public/          # Interfaz de usuario (HTML, CSS)
├── 📁 src/             # Lógica de la aplicación (JavaScript)
├── 📁 api/             # Servidor backend (Express.js)
├── 📁 data/            # Almacenamiento de datos (JSON)
└── 📁 wiki/            # Documentación del proyecto
\`\`\`

🚀 Características Principales

✨ Funcionalidades

- **Autenticación de Usuarios**: Sistema de registro e inicio de sesión
- **Visualización de Grafos**: Representación visual interactiva del grafo
- **Algoritmo de Dijkstra**: Implementación optimizada para encontrar rutas más cortas
- **Animaciones en Tiempo Real**: Visualización paso a paso del algoritmo
- **Interfaz Responsiva**: Compatible con dispositivos móviles y escritorio
- **Persistencia de Datos**: Almacenamiento en archivos JSON

🛠️ Tecnologías Utilizadas

| Tecnología | Propósito | Versión |
|------------|-----------|---------|
| **HTML5** | Estructura de páginas | - |
| **CSS3** | Estilos y diseño responsivo | - |
| **JavaScript (ES6+)** | Lógica del frontend | - |
| **Node.js** | Servidor backend | 14+ |
| **Express.js** | Framework web | 4.x |
| **SVG** | Visualización de grafos | - |
 📚 Navegación de la Wiki

 🎯 Para Usuarios
- [📋 Guía de Usuario**](Guía-de-Usuario) - Cómo usar la aplicación
- [⚡ Instalación**](Instalación) - Configuración rápida
- [🔧 Solución de Problemas**](Solución-de-Problemas) - Errores comunes

👨‍💻 Para Desarrolladores
- [🛠️ Configuración de Desarrollo**](Configuración-de-Desarrollo) - Entorno de desarrollo
- [📡 Documentación de API**](Documentación-de-API) - Referencia completa de endpoints
- [🧮 Implementación del Algoritmo**](Implementación-del-Algoritmo) - Detalles técnicos de Dijkstra

🎮 Demo en Vivo

Puedes probar la aplicación en: [https://tu-usuario.vercel.app](https://tu-usuario.vercel.app)

 🤝 Contribuir al Proyecto

¡Las contribuciones son bienvenidas! Para contribuir:

1. 🍴 **Fork** el repositorio
2. 🌿 Crea una **rama** para tu feature (`git checkout -b feature/nueva-funcionalidad`)
3. 💾 **Commit** tus cambios (`git commit -m 'Agregar nueva funcionalidad'`)
4. 📤 **Push** a la rama (`git push origin feature/nueva-funcionalidad`)
5. 🔄 Abre un **Pull Request**

## 📊 Estructura del Grafo

El proyecto utiliza un grafo de **6 nodos** con las siguientes conexiones:

\`\`\`
Nodos: 0, 1, 2, 3, 4, 5
Aristas: [[0,1,4], [0,2,2], [1,2,1], [1,3,5], [2,3,8], [2,4,10], [3,4,2], [3,5,6], [4,5,3]]
\`\`\`



