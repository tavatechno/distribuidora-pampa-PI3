# Material de partida — Distribuidora Pampa

Esto es lo que recibís al empezar el proyecto: un sistema que funciona, construido por un freelance que cobró y se fue. No es tu trabajo reescribirlo — es tu trabajo entenderlo, diagnosticar qué está mal, y llevarlo a producción.

## Qué hay acá

```
workflow-original/distribuidora-pampa-original.json  → el workflow tal como lo recibís
dataset/setup-datos.md                               → cómo crear y cargar la base de datos
                                                         (comercios y stock) que usa el sistema
dataset/pedidos-de-prueba.json                        → pedidos de ejemplo para probar el flujo
```

## Antes de empezar: los servicios externos

El workflow se conecta con tres servicios externos. Las credenciales que trae escritas adentro son de prueba, no reales:

- **OpenAI** (clasificación de las observaciones). Para que este paso funcione necesitás una API key propia de OpenAI. El costo de correr los pedidos de prueba es de centavos.
- **Slack** (avisos al depósito y a ventas). El token es ficticio, así que los avisos no van a llegar a ningún canal. Si querés verlos, podés conectar un workspace de Slack propio.
- **Proveedor de facturación** (emisión del remito). Es un servicio ficticio: la dirección del nodo no existe, así que ese paso va a fallar. Para poder ejercitarlo, creá en tu instancia de n8n un webhook que simule al proveedor (que reciba el pedido y responda con un número de remito) y apuntá el nodo ahí.

**Cuidado con tus claves reales.** El workflow original se versiona tal como lo recibís, con las credenciales de prueba. Nunca subas al repositorio una versión del workflow con tu API key real escrita adentro: el repositorio es público.

## Cómo levantarlo

1. Seguí `dataset/setup-datos.md` para crear las tablas y cargar los datos de ejemplo (comercios y stock).
2. Importá `workflow-original/distribuidora-pampa-original.json` en tu instancia de n8n y reconectá las tablas de datos (el detalle está en `setup-datos.md`, punto 3).
3. Configurá los servicios externos como se explica en la sección anterior.
4. Enviá los pedidos de `dataset/pedidos-de-prueba.json` al webhook del formulario web (o al de la casilla de ventas) y observá qué pasa. Ese es tu punto de partida para el diagnóstico.

## Qué se espera de vos

Ver la consigna completa del proyecto. En resumen: entender el sistema antes de tocarlo, versionarlo, encontrar y priorizar lo que está mal, refactorizarlo en subflujos, corregir el orden de las operaciones, sacar los secretos del flujo, hacerlo idempotente, agregar manejo de errores y logging, decidir dónde va a correr y cuánto cuesta, y dejar todo documentado para que otra persona pueda operarlo sin vos.
