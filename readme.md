# EV09 — Interfaces y excepciones en C#

Dos programas de consola de la guía GA1-220501097-04 (actividad EV09). Cada reto es un proyecto independiente y no requiere paquetes externos.

## Retos incluidos

| Reto | Proyecto | Conceptos ejercitados |
| --- | --- | --- |
| Validación de edad | `Exepciones/` | `throw`, excepción personalizada, `try/catch` y `finally` |
| Reproductor de música | `Interfaces/` | Contrato `IMediaPlayer`, clase `MusicPlayer`, polimorfismo |

### Validación de edad

El programa solicita una edad por teclado. Un texto no numérico dispara `FormatException`; un valor fuera del intervalo 0–120 lanza `EdadInvalidaExepcion`. En ambos casos, y también cuando la entrada es válida, el bloque `finally` informa el cierre del proceso.

### Reproductor de música

`MusicPlayer` implementa `IMediaPlayer` con `Play()`, `Pause()`, `Stop()` y `GetCurrentTrack()`, y añade `LoadTrack(string track_name)`. La prueba de `Main` carga `Despacito - Luis Fonsi`, la reproduce, la pausa y la detiene.

## Ejecución

Requiere SDK de .NET 10. Desde la raíz del repositorio:

```bash
dotnet run --project Exepciones/Exepciones.csproj
dotnet run --project Interfaces/Interfaces.csproj
```

## Evidencia de las pruebas

| Escenario probado | Salida observada | Captura |
| --- | --- | --- |
| Entrada no numérica (`Hola`) | `Error: Debes introducir un número válido` | ![Entrada no numérica](Capturas/exepciones%20letras.png) |
| Edad fuera de rango (`123`) | `Error de validación: La edad debe estar entre 0 y 120 años` | ![Edad fuera de rango](Capturas/exepciones%20mas%20de%20123.png) |
| Secuencia del reproductor | Carga, reproducción, pausa y detención | ![Reproductor](Capturas/interfaces.png) |
