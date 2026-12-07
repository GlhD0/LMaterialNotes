<div align="center">

<img src="assets/icons/icon.png" alt="Local Material Notes" width="96">

# Local Material Notes

## Lo que añade este fork

| Característica | Descripción |
| :--- | :--- |
| ➕ **Botones discretos** | En el menú lateral, crean notas de texto enriquecido (también con etiqueta) |
| 🏷️ **Etiquetas al instante** | Las etiquetas nuevas aparecen en el menú al momento |
| 🚪 **Menú en cada arranque** | El menú lateral se abre automáticamente |
| ⚡ **Rendimiento** | Mejoras en notas largas |


## Capturas

<div align="center">
<table>
  <tr>
    <td align="center"><img src="docs/screenshots/drawer.png" alt="Menú lateral" width="270"><br><em>Menú lateral con botones discretos</em></td>
  </tr>
</table>
</div>

## Compilación

1. Configura secrets del repositorio:
   - `ANDROID_KEYSTORE`: keystore de firma codificado en base64.
   - `ANDROID_KEY_PROPERTIES`: contenido del archivo `key.properties`.
3. Ejecuta **Actions → build-release → Run workflow**.
4. Los APK se adjuntan a la release `v{versión}` junto con su changelog
   (en la mayoría de teléfonos: `app-arm64-v8a-release.apk`).

## Licencia y atribución

Proyecto original de [maelchiotti](https://github.com/maelchiotti) bajo licencia MIT
(vea [LICENSE](LICENSE)). Este fork conserva la licencia y la atribución.
