# 📝 Registro de Sesión - 9 de Abril, 2026

En esta sesión configuramos el entorno de desarrollo, instalamos herramientas de GitHub y creamos un nuevo repositorio remoto.

## 🚀 1. Configuración de Gemini CLI
Para iniciar la interacción y autenticación con Gemini CLI, se exploraron los siguientes métodos:

- **Autenticación Recomendada:**
  `powershell
  # Iniciar sesión con Google (abre el navegador)
  gemini
  `
- **Uso de API Key:**
  `powershell
  # Configurar variable de entorno con la clave de AI Studio
  ="TU_API_KEY"
  `

---

## 🛠️ 2. Preparación del Entorno
Buscamos y nos ubicamos en el directorio de trabajo del usuario:

`powershell
# Acceder a la ruta de desarrollo
cd C:\RD\DanDev
`

### Verificación de herramientas:
Confirmamos que **Neovim** estaba instalado y procedimos a instalar la **GitHub CLI (gh)** para automatizar tareas de Git.

`powershell
# Instalación de GitHub CLI mediante winget
winget install GitHub.cli --accept-package-agreements --accept-source-agreements

# Recarga del Path para reconocer 'gh' de inmediato
C:\Program Files\PowerShell\7;C:\Program Files\ImageMagick-7.1.1-Q16-HDRI;C:\Program Files\Common Files\Oracle\Java\javapath;C:\Windows\system32;C:\Windows;C:\Windows\System32\Wbem;C:\Windows\System32\WindowsPowerShell\v1.0\;C:\Windows\System32\OpenSSH\;C:\Program Files (x86)\NVIDIA Corporation\PhysX\Common;C:\Program Files\Zero Install;C:\Program Files\Git\cmd;C:\Program Files\NVIDIA Corporation\NVIDIA App\NvDLISR;C:\Program Files\Docker\Docker\resources\bin;C:\Program Files\nodejs\;C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\Tools\MSVC\14.43.34808\bin\Hostx64\x64;C:\Dev\flutter_windows_3.32.2-stable\flutter\bin;C:\Program Files\Android\Android Studio\jbr\bin;C:\ProgramData\chocolatey\bin;C:\ProgramData\chocolatey\lib\maven\apache-maven-3.9.10\bin;C:\scrcpy-win64-v3.3.1;C:\texlive\2025\bin\windows;C:\Program Files\PowerShell\7\;C:\Program Files\Neovim\bin;C:\Program Files\PowerShell\7;C:\Program Files\ImageMagick-7.1.1-Q16-HDRI;C:\Program Files\Common Files\Oracle\Java\javapath;C:\Windows\system32;C:\Windows;C:\Windows\System32\Wbem;C:\Windows\System32\WindowsPowerShell\v1.0\;C:\Windows\System32\OpenSSH\;C:\Program Files (x86)\NVIDIA Corporation\PhysX\Common;C:\Program Files\Zero Install;C:\Program Files\Git\cmd;C:\Program Files\NVIDIA Corporation\NVIDIA App\NvDLISR;C:\Program Files\Docker\Docker\resources\bin;C:\Program Files\nodejs\;C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\Tools\MSVC\14.43.34808\bin\Hostx64\x64;C:\Dev\flutter_windows_3.32.2-stable\flutter\bin;C:\Program Files\Android\Android Studio\jbr\bin;C:\ProgramData\chocolatey\bin;C:\ProgramData\chocolatey\lib\maven\apache-maven-3.9.10\bin;C:\scrcpy-win64-v3.3.1;C:\texlive\2025\bin\windows;C:\Program Files\PowerShell\7\;C:\Program Files\Neovim\bin;C:\Users\idand\AppData\Local\Programs\Python\Python312\Scripts\;C:\Users\idand\AppData\Local\Programs\Python\Python312\;C:\Users\idand\AppData\Local\Microsoft\WindowsApps;C:\Program Files\JetBrains\IntelliJ IDEA 2024.3.4.1\bin;;C:\Users\idand\AppData\Roaming\npm;C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\Tools\MSVC\14.43.34808\bin\Hostx64\x64;C:\Dev\flutter_windows_3.32.2-stable\flutter\bin;C:\Program Files\Android\Android Studio\jbr\bin;C:\scrcpy-win64-v3.3.1;C:\Users\idand\AppData\Local\Programs\Antigravity\bin;C:\Users\idand\AppData\Local\Programs\Microsoft VS Code\bin;C:\Users\idand\.local\bin = [System.Environment]::GetEnvironmentVariable("Path","Machine") + ";" + [System.Environment]::GetEnvironmentVariable("Path","User")
`

---

## 📦 3. Creación del Repositorio magicBox
Creamos el proyecto localmente y lo vinculamos con GitHub en una sola secuencia:

`powershell
# 1. Crear carpeta e inicializar Git
mkdir magicBox
cd magicBox
git init

# 2. Crear archivo inicial
"## MagicBox Project" > README.md
git add README.md
git commit -m "Initial commit"

# 3. Autenticación en GitHub (Manual)
gh auth login

# 4. Crear repositorio en GitHub y subir código
gh repo create magicBox --public --source=. --remote=origin --push
`

---

## 🔍 Comandos Útiles Usados
| Acción | Comando |
| :--- | :--- |
| Ver contenido | Get-ChildItem |
| Versión de Neovim | nvim --version |
| Versión de GH CLI | gh --version |
| Subir cambios | git push origin master |

---
*Generado automáticamente por Gemini CLI en C:\RD\DanDev\magicBox*
