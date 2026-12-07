# Coreus HWID · Test Lab

Interfaz de un "spoofer" de HWID **100 % visual**, creada como laboratorio de práctica de interfaz y reversing (crackme).
Las IDs que muestra son **ficticias**, "Spoofear" solo cambia esos textos y el reinicio es una animación: **no modifica nada del sistema**.

![Inicio](capturas/03_inicio.png)
![Traces](capturas/21_spoofer_traces.png)
![Spoof listo](capturas/11_spoof_listo.png)

## Funciones
- Login con clave de licencia de 20 caracteres (verificada por hash SHA-256) y "Recordar clave" con inicio automático.
- Modos **HWID** (Natural Spoof) y **Traces** (Super Clean / Deep Clean), todo simulado.
- Pestaña Equipo con los nombres reales del hardware (solo lectura, sin seriales).
- Animaciones a 60 fps, efecto nieve, sonidos tipo tick y ajustes para ocultar los avisos de simulación.

## Descargar
Ve a **[Releases](../../releases/latest)** y descarga `Test Lab Coreus.exe` (Windows 10/11, .NET Framework 4 ya incluido en Windows).

## Compilar
```powershell
.\build.ps1
```
Usa el compilador de C# que trae Windows; no hace falta Visual Studio.

## El reto
Las claves no están en el repositorio. Si haces reversing, el objetivo es llegar al menú sin una clave válida.

## Créditos
Componentes adaptados de Uiverse.io (MIT): interruptor de Yaya12085 y loader de kennyotsu.
