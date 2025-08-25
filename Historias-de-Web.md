## Backlog de Historias de Usuario — Web

| ID   | Épica | Tipo | Historia | Criterios de aceptación | Pri | Pts |
|------|-------|------|----------|--------------------------|-----|-----|
| W-01 | E1    | F    | **Autenticación**: como usuario, quiero iniciar sesión para acceder a la plataforma. | Dado credenciales válidas, Cuando inicio sesión, Entonces entro al dashboard en ≤2s y veo mi nombre. | M | 3 |
| W-02 | E1    | F    | **Gestión de roles**: como admin, quiero asignar roles (admin, compras, logística) para controlar permisos. | Dado un usuario, Cuando asigno rol, Entonces permisos se aplican en la próxima sesión. | M | 5 |
| W-03 | E2    | F    | **Consulta de inventario**: como analista, quiero filtrar por producto/bodega/lote. | Dado filtros, Cuando busco, Entonces obtengo resultados en ≤2s y los puedo ordenar. | M | 5 |
| W-04 | E2    | F    | **Alta de lotes**: como almacén, quiero registrar lotes con vencimiento validado. | Dado campos obligatorios, Cuando guardo, Entonces el sistema bloquea datos incompletos. | M | 5 |
| W-05 | E3    | F    | **Crear pedido**: como compras, quiero crear pedidos con validación de stock. | Dado un carrito, Cuando confirmo, Entonces se valida stock y recibo confirmación si hay disponibilidad. | M | 8 |
| W-06 | E3    | F    | **Editar/Cancelar pedido (antes de despacho)** | Dado pedido en estado “preparación”, Cuando edito/cancelo, Entonces queda auditado el cambio. | S | 5 |
| W-07 | E4    | F    | **Generar ruta**: como logística, quiero generar rutas (batch) y asignar vehículo. | Dado pedidos preparados, Cuando genero rutas, Entonces obtengo plan y hoja de ruta descargable. | S | 8 |
| W-08 | E4    | F    | **Seguimiento básico**: como logística, quiero ver estado de entrega con refresco manual. | Dado pedido despachado, Cuando consulto, Entonces veo estado actualizado al refrescar página. | S | 3 |
| W-09 | E5    | F    | **Carga masiva** (productos/proveedores vía CSV). | Dado CSV válido, Cuando importo, Entonces veo resumen de registros creados/omitidos. | M | 8 |
| W-10 | E5    | F    | **Exportación** (CSV/PDF/XLSX) de reportes estándar. | Dado filtros, Cuando exporto, Entonces descarga archivo sin errores de formato. | S | 5 |