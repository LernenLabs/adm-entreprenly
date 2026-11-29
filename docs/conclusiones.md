# Conclusiones

- Entreprenly integra dos recorridos complementarios. El comerciante administra inventario, ventas y pedidos desde el panel Android. El comprador usa Entreprenly Compras para consultar el catálogo del comercio, preparar un carrito, enviar un pedido y consultar su estado.
- El Sprint 3 vinculó los pedidos de Compras con el registro de ventas. Cuando el comerciante confirma un pago verificado, la API registra la venta y descuenta el stock en una sola transacción. Las pruebas cubrieron los reintentos, los pedidos de varios productos y la reversión ante stock insuficiente.
- La separación entre IAM, Inventory, Sales, Chatbot, Profile y Subscription permite delimitar quién accede a cada dato y qué componente aplica cada regla. El comercio que recibe el pedido puede consultar los datos de contacto del cliente para coordinarlo.
- Las entrevistas y la evaluación heurística orientaron mejoras concretas en legibilidad, cantidades, comprobantes y recuperación ante errores. El video final documenta el recorrido de pedido por WhatsApp. Las pruebas de Flutter y de la API sustentan el comportamiento de los pedidos directos de Compras.
- La Landing Page publicada, la API documentada en Swagger y los APK de prueba permiten revisar el incremento. La evaluación académica se basa en los recorridos y casos documentados. Medir el efecto sobre la merma, la rotación del inventario o el tiempo de atención requiere datos de uso del comercio.

## Recomendaciones

- Repetir el recorrido de pedido directo en dos dispositivos con las compilaciones distribuidas. Registrar el stock inicial, los productos y el medio de pago, y comprobar el estado en Compras, la venta en Android y las cantidades restantes.
- Mantener pruebas de reintento, cancelación, stock insuficiente y aislamiento entre comerciantes. Incluir pedidos con productos por unidad y por peso y comprobar que las cuentas anteriores puedan completar sus datos de contacto.
- Documentar por historia los criterios observados en la demostración. Adjuntar evidencia específica de las historias que todavía requieren revisión, como expiración de pagos, historial de suscripciones y atención desde el centro de soporte.
- Conservar los datos de contacto accesibles al cliente y al comercio que atiende el pedido. Revisar los textos de privacidad y los plazos de conservación antes de ampliar la distribución.
- Validar los recorridos con comercios y clientes en un piloto. Medir el tiempo de atención y registro, los errores al introducir cantidades y la rotación del inventario para orientar el siguiente incremento.
