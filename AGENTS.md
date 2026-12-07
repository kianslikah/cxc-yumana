# Mercantil Yumana en Codex

Lee el CLAUDE.md de la raíz para conocer las aplicaciones vigentes, reglas de negocio y procedimientos del ecosistema. Para tareas especializadas, consulta trabajo/AGENTS.md y el AGENTS.md de la carpeta correspondiente. Jabella tiene su propia guía. Usa el código vigente para comprobar las afirmaciones históricas sobre lo terminado y lo pendiente.

## Trabajo con Kinan

Responde en español con pasos concretos. Diagnostica en la aplicación que usa la tienda y agrupa los cambios relacionados en una entrega. Comprueba la rama, la revisión inicial y los cambios locales antes de editar. Usa búsquedas y lecturas por tramos en los HTML grandes.

## Apartados y Créditos

El archivo vigente es Apartados_Yumana_App.html. Las decisiones posteriores de Kinan para esta app incluyen el diseño Tinta con modo noche Grafito, la transición lateral de 320 ms y los perfiles locales opcionales. Conserva las sesiones válidas, los permisos de caja y administración y los abonos pendientes al cambiar de usuario. Llevar estos cambios al Portal o a Proveedores requiere su propia tarea.

Usa las operaciones protegidas de cobro y los identificadores de reintento que ya implementa la app. El total incluye intereses. Comprueba los saldos con movimientos vigentes y conserva abonos, intereses e historial. El doble toque, un corte de red o una pestaña anterior no deben duplicar un pago. Respeta el control de acceso específico de cada operación al trabajar con permisos y políticas.

## Pruebas y entrega

Comprueba los scripts internos con node --check y prueba el flujo modificado por la interfaz. Para cambios financieros, usa datos ficticios en aislamiento. La rama privada de Supabase usada en ensayos anteriores se debe identificar y verificar antes de escribir. Cuando el checkout de contabilidad incluya pruebas/contabilidad/README.md, consulta sus instrucciones y ejecuta la batería con bash pruebas/contabilidad/todas.sh. Mantén los datos de prueba fuera del paquete de publicación.

Los comandos de revisión con barra del CLAUDE.md pertenecen a Claude. En Codex, revisa el diff y valida directamente los permisos, saldos y reintentos afectados o, para diseño, la legibilidad, el modo noche y el comportamiento en teléfono, iPad y escritorio.

La rama main publica en GitHub Pages. Respeta el alcance acordado para la entrega y las instrucciones vigentes de Kinan sobre publicación. Antes de publicar verifica que la página incorpore los cambios posteriores de main. Después comprueba el archivo servido en el dominio de la tienda. Informa por separado qué probaste, qué está listo y qué quedó publicado.

## Aplicaciones y datos compartidos

### Proveedores y Mayorista

- **Proveedores** usa `Proveedores_yumana.html`. Consulta [la guía de Proveedores](trabajo/proveedores/AGENTS.md) para facturas, abonos, devoluciones y saldos a favor. Al registrar un pago, la app llama a `prov_registrar_abono`. El excedente puede cubrir otras facturas del mismo proveedor y el sobrante quedar a su favor. La base recalcula lo abonado mediante `trg_recalc_abonado`. Al revisar una reversión, sigue todas las partes del pago y el saldo a favor en la auditoría. `Proveedores_Yumana_App.html` es una versión histórica.
- **Mayorista** usa `mayorista.html`. Consulta [la guía del mayor](trabajo/mayorista/AGENTS.md) para pedidos, facturas, precios por cliente, notas de entrega y estados de cuenta. Usa el catálogo compartido `inv_productos` y sus identificadores numéricos. Un abono mayorista se distribuye desde la factura más antigua. Revisa `may_registrar_abono`, las anulaciones y `may_recalcular_cliente` al cambiar el reparto. Administración y caja tienen flujos distintos. El acceso de caja depende del permiso del Portal y de `may_es_caja`.

### Entradas del resto del ecosistema

| Área | Archivo | Qué revisar al trabajar allí |
|---|---|---|
| Portal | `portal.html` | Muestra las aplicaciones según `usuarios_app`, `portal_apps` y `portal_permisos`. Mayorista y Estadísticas tienen comprobaciones adicionales. Verifica también el acceso dentro de la aplicación de destino. |
| Control | `control.html` | Panel administrativo del dueño. Gestiona usuarios y permisos del Portal y consulta ventas para su resumen. |
| Inventario | `Inventario_Yumana_App.html` | Catálogo, existencias por ubicación, seriales, movimientos y bitácora. El HTML actual llama a Supabase Auth para entrar con correo y contraseña. Si cambia un producto o su disponibilidad, revisa también Ventas, Mayorista y las reservas de Apartados. |
| Ventas y caja | `Venta_prueba.html` | Registra la venta y sus líneas en `inv_ventas` e `inv_venta_items` y trabaja con existencias y movimientos de inventario. El nombre con “prueba” corresponde a la entrada documentada de caja. |
| Zona de entrega | `zona_prueba.html` | Comparte la venta y sus líneas con caja. Incluye solicitud de mercancía, nota de entrega y condiciones de garantía. Si cambia el detalle de una venta, comprueba sus documentos de entrega. |
| Estadísticas del negocio | `estadisticas.html` | Tablero general con funciones `est_*` y acceso mediante `est_puede_ver`. Las estadísticas internas de Apartados se editan en `Apartados_Yumana_App.html`. |
| Personal | `personal.html` | Administración de vales, deudas y pagos por período. Los movimientos y cierres pasan por funciones `emp_*`. Al anular un pago, verifica qué vales vuelven a quedar pendientes. Consulta [la guía de Personal](trabajo/personal/AGENTS.md). |
| Configuración de caja | `configurar_caja.html` | Guía estática para preparar la computadora y probar la impresión del ticket de 80 mm. |
| Mapa de operaciones | `mapa_yumana.html` | El mapa se publica cifrado. Para editarlo sigue las instrucciones de `herramientas/mapa/`. |

### Límites entre sistemas

Jabella es otro negocio alojado en este repositorio, con usuarios y objetos `jab_*` propios. Sigue [su guía](jabella/AGENTS.md) para tareas de esa tienda. Electro Montana tiene repositorio y proyecto de Supabase independientes. Para cambios que involucren varias apps de Yumana, identifica primero qué HTML escribe, qué módulos leen esos datos y qué permisos aplica la base. Usa [la guía de base de datos](trabajo/base-de-datos/AGENTS.md) y [la guía de aplicaciones](trabajo/apps/AGENTS.md) según la tarea.
