# PCB de fuente de alimentación para protoboard

> **Versión para clase (KiCad 8).** La carpeta [`kicad8-clase/`](./kicad8-clase) tiene este proyecto adaptado a KiCad 8 para una clase práctica de ruteo: esquemático completo, nets con nombre, clases de red y reglas de diseño para fabricar por planchado. El PCB trae solo el contorno y los pines que van a la protoboard (J1 y J2), porque el ruteo lo hace cada estudiante.
>
> Para la clase, descargá el `.zip` de la última versión en [Releases](../../releases). Incluye un [`AGENTS.md`](./kicad8-clase/AGENTS.md) con instrucciones para asistentes de IA (Gemini, Claude u otros): el asistente guía al estudiante y no rutea por él.
>
> El proyecto original es de [Draycole/breadboard-power-supply-pcb](https://github.com/Draycole/breadboard-power-supply-pcb) (licencia MIT) y está diseñado en KiCad 9. Los archivos de la raíz del repositorio son los originales.

Este proyecto es una PCB personalizada que alimenta una protoboard con líneas de alimentación de **5V** y **3.3V**.  
Está diseñada para prototipado con microcontroladores, sensores y otros circuitos de baja tensión.  

La placa recibe alimentación a través de un **conector jack de alimentación (barrel jack)** estándar y utiliza dos reguladores:
- **LM7805 (TO-220)** → **Salida de 5V** fija
- **LM317 (TO-220)** → Configurado para **salida de 3.3V**

Ambas tensiones están disponibles a través de **tiras de pines dobles**, de modo que pueden colocarse directamente en ambos lados de una protoboard.  
Se agregan interruptores para seleccionar la tensión activa de cada línea de alimentación de la protoboard.

---

## Características
-  Entrada con conector jack de alimentación (barrel jack) (conexión sencilla de la fuente de alimentación)  
-  Regulador LM7805 para **5V**  
-  Regulador LM317 para **3.3V**  
-  Interruptores para seleccionar la tensión (por línea de alimentación de la protoboard)  
-  Tiras de pines dobles para alimentar ambas líneas de alimentación de la protoboard  
-  Tamaño compacto, se adapta a la mayoría de las protoboards estándar  

---
## Primeros pasos
- Cloná el repositorio:
    git clone https://github.com/Draycole/breadboard-power-supply-pcb.git
- Abrí el archivo .pro en KiCAD
- v9.0 o superior
- Revisá el esquemático, el diseño de la placa o generá los archivos Gerber para fabricación.

---
## 📊 Lista de materiales (BOM)
Consultá la [lista de materiales (BOM) completa aquí](./BOM/bom.md).

---
## Imágenes

<p align="center">
    <img width="1920" height="1080" alt="pcbayyeeschemaaa" src="https://github.com/user-attachments/assets/bbdf5a5e-6b38-4cc3-9a0f-8f5b976f3d49" />
    <img width="1920" height="1080" alt="pcbayylayout" src="https://github.com/user-attachments/assets/86f36572-d2e4-4393-93ef-94a87aea264c" />
    <img width="1723" height="952" alt="pcbback" src="https://github.com/user-attachments/assets/e47e99a9-918a-4bc9-b232-627f648d8fce" />
    <img width="1723" height="952" alt="pcbfront" src="https://github.com/user-attachments/assets/af2bef4b-84f4-488a-ba3e-7efcbdac8759" />
    <img width="1920" height="1080" alt="Screenshot 2025-09-24 021657" src="https://github.com/user-attachments/assets/e60f7a92-8d56-4b8b-b74d-d5d43d6369ea" />
</p>



