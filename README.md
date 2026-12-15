# SEREIA (etapas 1 y 2)
1. Creá un proyecto en supabase.com y ejecutá `schema.sql` completo en SQL Editor.
2. En Authentication, desactivá el registro público (Allow new users to sign up) y creá los usuarios con "Add user".
3. Asigná roles en SQL Editor:
   `update profiles set role='admin' where email='vos@correo.com';`
   `update profiles set role='empleado' where email='empleado@correo.com';`
4. Completá `config.js` con la URL y la clave anon.
5. Subí los archivos a un repositorio de GitHub y activá Settings > Pages > Deploy from a branch > main / root.

## Pruebas
- Empleado: carga y cobra, no ve Editar, Borrar ni Anular.
- Cuenta de $1000: cobrá $400, verificá saldo $600 y un solo ingreso en Caja.
- Cobrar más que el saldo debe dar error.
- Anular el pago debe quitarlo de Caja.

Pendiente: Me deben por mes, Stock, Panel, Configuración y alta de usuarios desde la app.
