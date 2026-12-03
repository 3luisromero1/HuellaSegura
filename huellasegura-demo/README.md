# HuellaSegura 3.1

Prototipo académico de protección animal. Permite registrar casos, priorizarlos, asignar su atención a entidades simuladas y consultar su avance mediante un código.

## Ejecutar la demo

Abre `index.html` en Chrome o Edge. No requiere instalar dependencias ni configurar un servidor. También se puede servir como sitio estático. Todos los datos de la demo se guardan en el navegador donde se crearon; no se sincronizan con otros equipos.

## Recorrido sugerido

1. En la portada, selecciona **Entrar como reportante** y carga el caso de ejemplo de Medellín.
2. Confirma que estás usando datos ficticios, guarda el reporte y copia su código de seguimiento.
3. Selecciona **Cambiar de perfil → Entrar a administración (demo)**. Busca el código en **Central de casos**, asigna una entidad de apoyo y avanza el estado.
4. Vuelve a la portada y selecciona **Ya tengo un código** para consultar el estado sin mostrar notas internas ni controles de edición.
5. En el panel administrativo, selecciona Barranquilla o Tunja en el mapa para filtrar la bandeja.

## Repositorio y GitHub Pages

Para agregar la demo a un repositorio que ya tiene otro programa, carga esta carpeta completa como `huellasegura-demo/`. No reemplaces el backend ni subas bases de datos, archivos .env o reportes reales.

Si Pages ya utiliza la raíz de la rama de publicación, la demo quedará disponible en la subruta `/huellasegura-demo/`. Si el repositorio utiliza `/docs` como origen de Pages, conserva esa configuración y coloca la demo en `docs/huellasegura-demo/`. Si todavía no usas Pages, habilítalo por separado en Settings → Pages y elige el origen correspondiente. Si el repositorio solo contiene esta demo, también puedes usar el `index.html` como entrada en la raíz.

Documentación: [GitHub Pages: configurar la fuente de publicación](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Alcance

HTML, CSS y JavaScript, sin dependencias externas. Los casos y las entidades son ficticios. WhatsApp es simulado. Los perfiles separan la interfaz, no los permisos. No hay inicio de sesión, servidor compartido ni control de acceso por rol. No es un servicio de emergencias ni debe usarse para almacenar datos reales.
