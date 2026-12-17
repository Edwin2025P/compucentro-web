# Documento de requisitos: sitio web de Compucentro Chivarreto

| Campo   | Valor                    |
|---------|--------------------------|
| Versión | 1.0                      |
| Fecha   | 17 de diciembre de 2026  |
| Autor   | Wilson Hernández         |
| Estado  | Aprobado (línea base)    |

## 1. Propósito de este documento

Define qué se va a construir, para quién y para qué. Es la referencia de las
fases siguientes: diseño, desarrollo, pruebas y despliegue. Si surge la duda de
si algo entra o no en el proyecto, la respuesta está aquí. Cuando un requisito
cambie, se actualiza este documento y se anota en el historial de cambios.

## 2. Contexto del negocio

Compucentro Chivarreto (abreviado "Compucentro") es un negocio multiservicio
ubicado en la aldea Chivarreto, San Francisco El Alto, Totonicapán, Guatemala.
Nació como café internet y conserva esa esencia. Hoy su fuerte son las
fotocopias, las impresiones y la investigación de tareas para estudiantes de
todos los niveles.

Líneas de negocio:

- **Servicios:** fotocopias, impresiones, levantado de texto, investigación de
  tareas, encuadernados, internet, trámites de documentos en línea, soporte
  técnico (computadoras de escritorio, laptops e impresoras) y diseño gráfico
  (diplomas, mantas y tarjetas de presentación).
- **Ventas:** accesorios de computadora, artículos de librería y recargas de
  juegos.
- **Desarrollo web y software:** línea nueva. Se empieza con páginas web.

Presencia digital actual: perfil en Google Maps y página de Facebook con poca
actividad. No tiene sitio web, dominio, logo ni colores de marca.

## 3. Objetivos del sitio

1. Dar a conocer todo lo que ofrece Compucentro (publicidad).
2. Convertir las visitas en conversaciones por WhatsApp.
3. Ampliar el alcance: de Chivarreto a las aldeas vecinas y los municipios
   cercanos y, más adelante, a todo el país.
4. Servir de portafolio a la línea de desarrollo web: el sitio mismo demuestra
   la calidad del trabajo que se ofrece.

### Métricas de éxito (por confirmar)

Un objetivo que no se puede medir no se puede evaluar. Propuestas:

- Clics al botón de WhatsApp por mes.
- Visitas por mes y de dónde llegan (buscadores, Facebook, Google Maps).
- Puntaje de 90 o más en Lighthouse en rendimiento, accesibilidad, buenas
  prácticas y SEO.

## 4. Público objetivo

| Segmento                         | Qué busca                                                      | Prioridad |
|----------------------------------|----------------------------------------------------------------|-----------|
| Estudiantes de todos los niveles | Copias, impresiones, investigaciones, levantado de texto, librería | Alta  |
| Particulares                     | Trámites, soporte técnico, diseño, accesorios                  | Alta      |
| Empresas y negocios              | Diseño, soporte técnico, páginas web                           | Media     |
| Gamers                           | Recargas de juegos                                             | Media     |

### Alcance geográfico

| Zona                                    | Servicios que se promueven                                  |
|-----------------------------------------|-------------------------------------------------------------|
| Chivarreto                              | Todos                                                       |
| Aldeas vecinas y municipios cercanos    | Fotocopias, impresiones y levantado de texto (ya llegan clientes de allí) |
| Todo el país (meta a futuro)            | Desarrollo web                                              |

### Características del público (supuestos por validar)

- Las visitas se reparten por mitades entre computadora y celular. En celular,
  muchas veces con datos móviles y señal variable.
- El idioma principal es el español; parte de la comunidad habla k'iche'.

## 5. Alcance

### Versión 1 (lanzamiento)

- Sitio público: inicio, servicios, catálogo de productos, desarrollo web y
  contacto.
- Panel de administración para que el dueño y los empleados gestionen el
  catálogo.

### Fuera del alcance de la versión 1

- Compras y pagos en línea (carrito y pasarela de pago).
- Precios visibles en el catálogo.
- Cuentas para clientes.
- Blog o sección de novedades.
- Citas o cotizaciones en línea.

## 6. Requisitos funcionales

Prioridad según el método MoSCoW: **Debe** (sin esto no se lanza),
**Debería** (importante, pero el lanzamiento no depende de ello),
**Podría** (deseable si hay tiempo) y **No tendrá** (queda para otra versión).

### 6.1 Sitio público

| ID    | Requisito                                                                                                   | Prioridad |
|-------|-------------------------------------------------------------------------------------------------------------|-----------|
| RF-01 | Página de inicio que presente el negocio, las tres líneas (servicios, ventas y desarrollo) y una invitación a escribir por WhatsApp. | Debe |
| RF-02 | Sección de servicios agrupados por categoría, cada uno con descripción breve y foto.                        | Debe      |
| RF-03 | Catálogo de productos (100 o más) con nombre, categoría, foto y descripción breve. En lugar del precio se muestra "Consultar precio". | Debe |
| RF-04 | El botón "Consultar precio" abre WhatsApp con un mensaje ya escrito que incluye el nombre del producto.    | Debe      |
| RF-05 | Filtro del catálogo por categoría.                                                                          | Debe      |
| RF-06 | Búsqueda de productos por nombre.                                                                           | Debería   |
| RF-07 | Sección de desarrollo web con el servicio que se ofrece y un portafolio: este sitio y el Carnet Digital de Monitoreo Nutricional Infantil, con enlace a su ambiente de demostración. | Debe |
| RF-08 | Página de contacto con dirección, mapa, horario de atención, WhatsApp y enlace a Facebook.                  | Debe      |
| RF-09 | Botón flotante de WhatsApp visible en todas las páginas.                                                    | Debe      |
| RF-10 | Sección "Quiénes somos" con la historia del negocio.                                                        | Podría    |
| RF-11 | Contenido principal también en k'iche'.                                                                     | Podría    |

### 6.2 Panel de administración

| ID    | Requisito                                                                                                   | Prioridad |
|-------|-------------------------------------------------------------------------------------------------------------|-----------|
| RF-20 | Inicio de sesión con usuario y contraseña para el dueño y los empleados.                                    | Debe      |
| RF-21 | Agregar productos con nombre, categoría, descripción y foto.                                                | Debe      |
| RF-22 | Editar productos existentes.                                                                                | Debe      |
| RF-23 | Dar de baja un producto: deja de mostrarse en el sitio, pero no se borra y se puede reactivar.              | Debe      |
| RF-24 | Gestionar las categorías de productos.                                                                      | Debería   |
| RF-25 | Las fotos que se suben se reducen de tamaño y peso automáticamente para que el sitio cargue rápido.         | Debería   |
| RF-26 | Dos roles: administrador (el dueño, que además gestiona usuarios) y empleado (gestiona productos).          | Debería   |
| RF-27 | Editar desde el panel los textos de servicios, el horario y los datos de contacto.                          | Podría    |

## 7. Requisitos no funcionales

| ID     | Atributo            | Requisito                                                                                         |
|--------|---------------------|---------------------------------------------------------------------------------------------------|
| RNF-01 | Rendimiento         | La página de inicio carga en menos de 3 segundos en un celular de gama media con 4G lenta (medido con Lighthouse). |
| RNF-02 | Diseño adaptable    | El sitio se ve y funciona igual de bien en computadora y en celular, que reciben cada uno cerca de la mitad de las visitas, y también se adapta a tableta. Todo cambio se prueba en ambos. |
| RNF-03 | Accesibilidad       | Cumple WCAG 2.2 nivel AA: contraste suficiente, texto alternativo en las imágenes y navegación con teclado. |
| RNF-04 | SEO local           | Cada página tiene título y descripción propios, datos estructurados de negocio local (schema.org) y enlace con el perfil de Google Maps. |
| RNF-05 | Seguridad           | Todo el sitio funciona con HTTPS. El panel exige contraseñas seguras, las guarda cifradas (hash) y limita los intentos de inicio de sesión. |
| RNF-06 | Usabilidad del panel | Una persona sin conocimientos técnicos agrega o da de baja un producto en menos de 2 minutos, sin tocar código. |
| RNF-07 | Mantenibilidad      | El código está en Git, sigue convenciones documentadas y tiene pruebas automáticas en las partes críticas. |
| RNF-08 | Respaldo            | Los productos y sus fotos se pueden respaldar y restaurar.                                        |
| RNF-09 | Compatibilidad      | Funciona en las dos últimas versiones de Chrome, Firefox, Safari y Edge, con prioridad en Chrome para Windows y Chrome para Android. |
| RNF-10 | Costo               | Alojamiento gratuito o de bajo costo. Gasto confirmado: el dominio, alrededor de 10 a 15 USD al año. |

## 8. Restricciones

- Un solo desarrollador, que además es el dueño del negocio.
- Presupuesto: el dominio está confirmado. El alojamiento será gratuito si
  alcanza; uno de pago solo después de evaluar opciones.
- El contenido (fotos y textos) lo produce el negocio.
- Fecha objetivo de lanzamiento: 15 de enero de 2027.

## 9. Supuestos y dependencias

- El dueño toma las fotos del local y de los productos y escribe la
  descripción de cada servicio.
- El logo y los colores de marca se crean durante el proyecto, antes del
  diseño visual de la fase 2.
- Hay un número de WhatsApp para atender al público.
- El perfil de Google Maps existe y se le puede agregar el enlace al sitio.
- La versión en k'iche' necesita una persona que traduzca y revise los textos.
- El Carnet Digital se muestra en el portafolio con su ambiente de
  demostración (pruebas.carnetchivarreto.com) o con un prototipo, siempre con
  datos ficticios. Nunca se muestran datos reales de niños.

## 10. Riesgos

| Riesgo                                                        | Impacto                              | Mitigación                                                       |
|---------------------------------------------------------------|--------------------------------------|------------------------------------------------------------------|
| El contenido (fotos y textos) no está listo a tiempo          | Retrasa el lanzamiento               | Reunirlo desde ahora; lanzar con lo esencial                     |
| El panel de administración aumenta la complejidad y el costo  | Más trabajo y posible pago mensual   | En la fase 2, evaluar opciones que lo cubran sin costo           |
| Acceso no autorizado al panel                                 | Alteración del catálogo              | Cumplir RNF-05 y revisar la seguridad antes de publicar          |
| El alcance crece sin control ("ya que estamos, agreguemos...") | El proyecto no se termina            | Todo cambio pasa por este documento; lo nuevo va a otra versión  |
| La fecha objetivo es ajustada: unas cuatro semanas, con las fiestas de fin de año de por medio | Retraso o lanzamiento con menos calidad | Al cerrar la fase 2 se estima el trabajo y se confirma o ajusta la fecha; si no alcanza, se lanza con los requisitos "Debe" |

## 11. Preguntas abiertas

Resueltas:

- [x] Número de WhatsApp: definido por el dueño. Se agrega como contenido
  durante el desarrollo.
- [x] Horario de atención: definido por el dueño. Se agrega como contenido
  durante el desarrollo.
- [x] Fecha objetivo de lanzamiento: 15 de enero de 2027, por confirmar al
  cerrar la fase 2.

Pendientes, cada una con la fase en que se resuelve:

| Pregunta                                                   | Se resuelve en                         |
|------------------------------------------------------------|----------------------------------------|
| Categorías definitivas de servicios y productos            | Fase 2, arquitectura de información    |
| Nombre de dominio (`compucentrochivarreto.com` u otro más corto) | Fase 2, junto con el alojamiento  |
| Metas para las métricas de éxito                           | Antes del lanzamiento                  |
| Quién traduciría y revisaría los textos en k'iche'         | Al decidir si RF-11 entra en la versión 1 |

## 12. Glosario

- **Versión 1 (MVP):** la primera versión que se publica, con lo mínimo para
  cumplir los objetivos.
- **MoSCoW:** método para priorizar requisitos (Debe, Debería, Podría, No tendrá).
- **Baja lógica:** marcar un registro como inactivo en lugar de borrarlo.
- **SEO local:** técnicas para aparecer en búsquedas de una zona, como
  "fotocopias en San Francisco El Alto".
- **WCAG:** pautas internacionales de accesibilidad web.

## Historial de cambios

| Versión | Fecha      | Cambio                                              |
|---------|------------|-----------------------------------------------------|
| 0.1     | 2026-12-10 | Borrador inicial a partir de la entrevista con el dueño. |
| 0.2     | 2026-12-17 | Revisión del dueño: gamers pasan a prioridad media; visitas por mitades entre computadora y celular (cambia RNF-02 y RNF-09); el Carnet Digital se muestra con su demostración de datos ficticios. |
| 1.0     | 2026-12-17 | Aprobado por el dueño como línea base. Se fija la fecha objetivo y cada pregunta pendiente queda asignada a una fase. |
