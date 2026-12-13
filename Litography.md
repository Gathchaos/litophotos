# PROJECT_SPEC — Stand Paramétrico para Litofanía (Tirada 8 uds.)

## 1. Objetivo del proyecto
Diseñar un marco/caja de luz paramétrico, imprimible en 3D sin soportes ni tornillos, para alojar una litofanía horizontal retroiluminada por un panel LED plano de 5 V. El diseño debe estar optimizado para fabricación en serie (8 unidades) en una Bambu Lab P1S.

## 2. Restricciones de fabricación y materiales (DFM)
- **Impresora:** Bambu Lab P1S (boquilla de acero endurecido de 0,4 mm).
- **Materiales:**
  - **Carcasa exterior y tapa trasera:** PLA Madera (seco, 50–55 °C). **RESTRICCIÓN CRÍTICA:** El PLA Madera tiene baja adherencia entre capas y es quebradizo; **NO usar pestañas snap-fit finas ni roscas impresas**. Usar cierre deslizante robusto con holguras generosas.
  - **Separador óptico interior:** PLA Blanco Mate (actúa como reflector perimetral para compensar la absorción de luz del marco oscuro).
- **Sin soportes y sin tornillos:** Todas las piezas deben imprimirse planas sobre la cama sin material de soporte y ensamblarse en sándwich.
- **Orientación fija:** Horizontal (*landscape*), con salida de cable USB por el lateral corto izquierdo (lado de 120 mm).
- **Formato:** Bloque rectangular autoportante (sin pie/peana inclinada trasera).

## 3. Componentes comerciales y litofanía (Inputs fijos)
- **Panel LED Backlight (clon Bambu Lab CMYK, 5 V):**
  - Dimensiones exteriores PCB: `156.0 × 120.0 mm`
  - Distancia entre taladros (área útil de LEDs): `144.0 × 108.0 mm`
  - Conector USB: Centrado en el borde corto izquierdo (`120.0 mm`).
  - Alimentación: Cargador USB-A 5 V / 2,4 A (12 W) — consumo panel ~1 A.
- **Litofanía (generada externamente en ItsLitho / Lithophane Maker):**
  - Dimensiones exteriores totales: `156.0 × 120.0 mm` (iguala al PCB para tener una única cavidad interior recta sin escalones).
  - Marco perimetral plano (*frame*): `6.0 mm` de ancho × `3.2 mm` de grosor.
  - Área de imagen activa: `144.0 × 108.0 mm` (espesor `0.8 mm` mín. / `2.8–3.0 mm` máx.).

## 4. Arquitectura mecánica (Ensamblaje sándwich de 3 piezas)
Orden del apilado desde el frontal hacia atrás (eje Z):
1. **Pared frontal de la carcasa** (`front_wall_t`)
2. **Litofanía** (`litho_t`)
3. **Separador óptico blanco** (`spacer_h`) — evita *hotspots* de los LEDs SMD y refleja luz.
4. **Panel LED PCB** (`pcb_t`)
5. **Tapa trasera deslizante** (`back_cover_t`)

### Pieza 1: `housing_wood` (Carcasa principal — PLA Madera)
- **Orientación de impresión:** Boca abajo sobre la cama (frontal pegado a la placa).
- **Frontal:** Ventana pasante de `143.0 × 107.0 mm` (solapa 0,5 mm por lado sobre la imagen para evitar fugas de luz) + bisel estético exterior a 45° (`front_chamfer`).
- **Cavidad interior:** Totalmente recta (cero voladizos) de `156.8 × 120.8 mm`.
- **Ranura trasera para tapa:** Guía machihembrada/biselada a 45° en 3 lados (superior, inferior y derecho), abierta por el lateral izquierdo para deslizar la tapa sin necesidad de soportes al imprimir.
- **Paso de cable USB:** Escote/ranura en el centro del lateral corto izquierdo alineado con el conector del PCB.

### Pieza 2: `spacer_white` (Marco separador/reflector — PLA Blanco Mate)
- Aro rectangular hueco de `156.2 × 120.2 mm` exteriores, espesor de pared `3.0 mm` y altura `12.0 mm`.
- Entra holgado en la cavidad interior entre la litofanía y el panel LED.

### Pieza 3: `back_cover_wood` (Tapa trasera deslizante — PLA Madera)
- Placa plana de `2.5 mm` de grosor con cantos biselados a 45° en 3 lados para acoplar en la guía de `housing_wood`.
- Holgura de deslizamiento `0.25–0.30 mm`.
- Pequeño rebaje/uña trasera para facilitar la apertura y escote de salida si coincide con el conector USB.

## 5. Tabla de parámetros maestros (CAD Paramétrico)
> Todos los modelos deben construirse referenciados a estas variables globales para poder recalibrar tras medir el PCB real.

| Parámetro | Valor inicial (mm) | Estado | Descripción |
| :--- | :---: | :---: | :--- |
| `panel_w` | `156.0` | Fijo | Ancho nominal PCB y litofanía |
| `panel_h` | `120.0` | Fijo | Alto nominal PCB y litofanía |
| `window_w` | `143.0` | Fijo | Ancho ventana frontal visible |
| `window_h` | `107.0` | Fijo | Alto ventana frontal visible |
| `clearance_xy` | `0.40` | Ajustable | Holgura por lado en cavidad interior (`+0.8 mm` total) |
| `wall_t` | `4.0` | Ajustable | Espesor de paredes laterales exteriores |
| `front_wall_t` | `2.4` | Ajustable | Espesor de la cara frontal |
| `front_chamfer` | `2.0` | Estético | Bisel exterior frontal a 45° |
| `litho_t` | `3.2` | Fijo | Grosor del marco plano de la litofanía |
| `spacer_h` | `12.0` | Ajustable | Distancia óptica LED-litofanía (cámara de difusión) |
| `spacer_wall` | `3.0` | Ajustable | Espesor de pared del marco reflector blanco |
| `pcb_t` | `1.8` | **PENDIENTE CALIBRE** | Grosor real del PCB (sin conector) |
| `usb_notch_w` | `14.0` | **PENDIENTE CALIBRE** | Ancho de la ventana para conector/cable USB |
| `usb_notch_h` | `8.0` | **PENDIENTE CALIBRE** | Alto de la ventana USB en Z |
| `back_cover_t` | `2.5` | Ajustable | Grosor tapa trasera deslizante |
| `slide_clearance` | `0.25` | Ajustable | Holgura en guías deslizantes (PLA madera) |

## 6. Pendiente de verificación física (Martes 15 dic)
Al recibir los paneles LED, medir con calibre y actualizar la tabla antes de la exportación final:
1. `pcb_t`: grosor exacto de la placa y altura de los componentes traseros si los hubiera.
2. Posición exacta en Y/Z, ancho y alto del conector USB (y del sobremoldeado del cable incluido) para dimensionar `usb_notch_w` y `usb_notch_h`.
3. Comprobar que el panel no necesita un pequeño alivio interior para la entrada del conector antes de salir por el lateral.

## 7. Entregables esperados en el workspace
- Script/modelo paramétrico en SolidCraft con las variables de la sección 5 centralizadas en cabecera.
- Comprobación de interferencias y cálculo de apilado Z total (`total_depth` objetivo: ~22–25 mm).
- Exportación separada en `.STEP` y `.STL` de las 3 piezas listas para laminar:
  - `housing_wood.stl`
  - `spacer_white.stl`
  - `back_cover_wood.stl`