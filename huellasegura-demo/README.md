# HuellaSegura 3.0

Prototipo académico de protección animal. Permite registrar casos, priorizarlos, asignar su atención a entidades simuladas y consultar su avance mediante un código.

## Ejecutar la demo

Abre `index.html` en Chrome o Edge. No requiere instalar dependencias ni configurar un servidor. También se puede servir como sitio estático. Todos los datos de la demo se guardan en el navegador donde se crearon; no se sincronizan con otros equipos.

## Recorrido sugerido

1. Abre **Ver demo guiada de Medellín** y confirma el uso de datos ficticios.
2. Guarda el reporte urgente y copia su código.
3. Abre el caso en la central. Asígnalo a la entidad de cobertura local y avanza de **Asignado** a **En atención**.
4. Registra una nota y cierra el caso. Consulta el historial con el código.
5. Vuelve al inicio y selecciona Barranquilla o Tunja en el mapa para filtrar su bandeja.

## Repositorio y GitHub Pages

Para agregar la demo a un repositorio que ya tiene otro programa, carga esta carpeta completa como `huellasegura-demo/`. No reemplaces el backend ni subas bases de datos, archivos .env o reportes reales.

Si Pages ya utiliza la raíz de la rama de publicación, la demo quedará disponible en la subruta `/huellasegura-demo/`. Si el repositorio utiliza `/docs` como origen de Pages, conserva esa configuración y coloca la demo en `docs/huellasegura-demo/`. Si todavía no usas Pages, habilítalo por separado en Settings → Pages y elige el origen correspondiente. Si el repositorio solo contiene esta demo, también puedes usar el `index.html` como entrada en la raíz.

Documentación: [GitHub Pages: configurar la fuente de publicación](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Alcance

HTML, CSS y JavaScript, sin dependencias externas. Los casos y las entidades son ficticios. WhatsApp es simulado. No es un servicio de emergencias ni un sistema multiusuario.
