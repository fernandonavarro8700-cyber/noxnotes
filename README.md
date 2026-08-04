# 📱 NoxNotes

**NoxNotes** es una aplicación personal e intuitiva para la gestión y registro de notas rápidas, desarrollada con tecnologías web y empaquetada como aplicación nativa para Android mediante Apache Cordova.

---

## ✨ Características

* **Gestión de Notas:** Creación, edición y almacenamiento de notas de forma rápida y sencilla.
* **Interfaz Limpia:** Diseño optimizado para dispositivos móviles enfocado en la usabilidad.
* **Almacenamiento Local:** Funcionamiento ágil y ligero en el dispositivo.
* **Compilación en la Nube:** Generación automática de instaladores APK mediante GitHub Actions sin necesidad de entornos de desarrollo locales pesados.

---

## 🛠️ Tecnologías Utilizadas

* **Frontend:** HTML5, CSS3, JavaScript
* **Framework Móvil:** [Apache Cordova](https://cordova.apache.org/) (Android Platform)
* **Integración Continua (CI/CD):** GitHub Actions
* **Control de Versiones:** Git & GitHub

---

## 📥 Cómo descargar e instalar la aplicación (APK)

No necesitas compilar el código para probar la aplicación en tu teléfono. El proyecto genera automáticamente el instalador en cada actualización del código:

1. Dirígete a la pestaña **[Actions](../../actions)** en la parte superior de este repositorio.
2. Haz clic en la ejecución más reciente del flujo **Compilar APK Android** (debe tener un ícono verde de éxito ✅).
3. Desplázate hacia el final de la página hasta la sección **Artifacts**.
4. Haz clic en **`noxnotes-apk`** para descargar el archivo comprimido (.zip).
5. Descomprime el archivo en tu computadora o teléfono Android para obtener el instalador **`app-debug.apk`** e instálalo en tu dispositivo.

*(Nota: Al instalar el APK en Android, es posible que debas conceder permisos para "Instalar aplicaciones de fuentes desconocidas" en los ajustes de tu teléfono).*

---

## ⚙️ Desarrollo y Compilación Local

Si deseas modificar el código o compilar la aplicación en tu propio equipo, asegúrate de tener instalado [Node.js](https://nodejs.org/), Java JDK 17 y el SDK de Android.

1. **Clonar el repositorio:**
   ```bash
   git clone [https://github.com/fernandonavarro8700-cyber/noxnotes.git](https://github.com/fernandonavarro8700-cyber/noxnotes.git)
   cd noxnotes
