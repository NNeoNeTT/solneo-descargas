# SysStock Demo

Demo portable de **SysStock**, el sistema de control de stock por depósito, entregas de uniformes y materiales al
personal con pago en cuotas, proveedores y notas de pedido, con usuarios y permisos por rol.

Es un único `.exe` para Windows: no instala nada ni necesita servidor. Trae el sistema completo con datos de ejemplo
ficticios (productos con talles, personal, proveedores, entregas, cuotas y notas de pedido en todos sus estados)
para recorrer todos los módulos.

## Descargar la última versión

| Plataforma | Archivo |
|---|---|
| Windows 10 u 11 (portable, sin instalar) | [SysStock-Demo-Portable.exe](https://github.com/NNeoNeTT/solneo-descargas/releases/download/sysstock-demo-latest/SysStock-Demo-Portable.exe) |

Versiones anteriores: [releases que empiezan por `sysstock-demo-v`](https://github.com/NNeoNeTT/solneo-descargas/releases).

## Usarla

1. Descargá `SysStock-Demo-Portable.exe` y abrilo. Como no tiene firma digital, Windows SmartScreen muestra
   «Windows protegió tu PC»: tocá **Más información → Ejecutar de todas formas**.
2. Tarda unos segundos en preparar los datos de ejemplo y entra directo al sistema como administrador.
3. Para probar los permisos por rol, cerrá sesión y entrá con el otro usuario:

| Usuario | Rol | Contraseña |
|---|---|---|
| `demo@sysstock.com` | Administrador | `demo1234` |
| `deposito@sysstock.com` | Encargado de depósito (stock y entregas, sin administración) | `demo1234` |

**Los datos se reinician cada vez que se abre la demo**, así que podés probar todo sin miedo a romper nada. El menú
**Demo → Reiniciar con datos de ejemplo** vuelve al estado inicial sin cerrar.

## La versión completa

En la versión completa, SysStock se instala en una PC que hace de servidor (con su base de datos y respaldos
automáticos) y se usa desde varias PC de la red con el programa de escritorio. Para implementarlo en tu empresa,
contactá a SolNeo Corp.: [nneonett.github.io/solneo-web](https://nneonett.github.io/solneo-web/).

El SHA-256 de cada archivo está en las notas de su release.
