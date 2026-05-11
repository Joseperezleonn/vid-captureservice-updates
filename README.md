# Capture Service - Updates

Binarios firmados y manifests del auto-update del **Capture Service desktop** (VID Control).

## Estructura
- Cada release tag X.Y.Z contiene:
  - CaptureService.exe - binario self-contained (.NET 8, single-file)
  - update.json - manifest con versionCode, SHA-256, downloadUrl, notas

## Feed URL para el server
Configurar en la pantalla **Actualizaciones** del Capture Service desktop:

`
https://github.com/Joseperezleonn/vid-captureservice-updates/releases/latest/download/update.json
`

## Verificacion de integridad
Cada binario tiene su SHA-256 en el manifest. El servidor verifica byte-a-byte antes de aplicar.

---
(c) 2026 VID / Vision Digital