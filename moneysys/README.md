# MoneySys

Tu central personal de finanzas: deudas y préstamos en cuotas con avisos de vencimiento, pagos y cobros fijos,
bienes (vehículos, terrenos e inmuebles), documentos con vencimiento e informes. Todo se guarda en tu propio
equipo: sin cuentas ni servidores. La PC y el celular se sincronizan por QR, en el WiFi de tu casa.

## Descargar la última versión

| Plataforma | Archivo |
|---|---|
| Windows (instalador) | [MoneySys-Setup.exe](https://github.com/NNeoNeTT/solneo-descargas/releases/download/moneysys-latest/MoneySys-Setup.exe) |
| Windows (portable, sin instalar) | [MoneySys-Portable.exe](https://github.com/NNeoNeTT/solneo-descargas/releases/download/moneysys-latest/MoneySys-Portable.exe) |
| Android 8.0 o posterior | [MoneySys.apk](https://github.com/NNeoNeTT/solneo-descargas/releases/download/moneysys-latest/MoneySys.apk) |

Versiones anteriores: [releases que empiezan por `moneysys-v`](https://github.com/NNeoNeTT/solneo-descargas/releases).

## Instalar

**Windows.** Los `.exe` no tienen firma digital, así que la primera vez Windows SmartScreen muestra «Windows protegió tu PC». Tocá **Más información → Ejecutar de todas formas**. El instalador se actualiza solo con cada versión nueva y conserva tus datos (`%APPDATA%\MoneySys`). Para sincronizar con el celular, cuando Windows pregunte si MoneySys puede usar la red, elegí **Redes privadas** y **Permitir**.

**Android.**
1. Descargá `MoneySys.apk` en el teléfono y abrila.
2. Si Android avisa de que no puede instalar apps de esa fuente, tocá **Ajustes** y activá **Permitir de esta fuente**; después volvé atrás.
3. Tocá **Instalar**. Si Google Play Protect pregunta, elegí **Instalar de todas formas** (la app no viene de Google Play).

Desde la 2.2.0, la app se actualiza sola en Windows (instalador) y avisa cuando hay una versión nueva en Android y en la portable; las nuevas versiones se instalan encima y conservan tus datos.
Si tenías una versión de prueba instalada, desinstalala antes (está firmada con otra clave).

## Comprobar la firma de la APK

La APK está firmada por **SolNeo Corp.** Huella SHA-256 del certificado:

```
90a4a671aa59e9bc4df6a14640adab0c2d44ca5c46b22bc961940ec4e4b3390b
```

Todas las versiones llevan esta misma huella. El SHA-256 de cada archivo está en las notas de su release.
