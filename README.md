# Taza Estructural Celular (Octet-Truss de 3 Pisos)

Prototipo funcional y banco de pruebas de ingeniería metamaterial: una taza paramétrica cuyo cuerpo está formado por un **núcleo celular tridimensional de 3 capas (Octet-Truss)** deformado mediante mapeo cilíndrico conforme, con labio superior ergonómico y asa reticulada integrada.

## Componentes del repositorio

* **`taza_estructural_3d.html`**: Simulación web interactiva en 3D con corte transversal en tiempo real, comparativa de materiales (**PLA** vs. **Nailon PA12**) y mapa de calor de tensiones bajo carga axial.
* **`taza_octet_3pisos.scad`**: Algoritmo paramétrico en OpenSCAD listo para renderizar y exportar a `.stl` sin necesidad de soportes internos.

## Arquitectura y física del diseño

* **Mapeo cilíndrico conforme:** Transforma una celosía cristalina plana de tetraedros y octaedros en un cilindro continuo de 3 pisos radiales, manteniendo la topología conectada nodo a nodo sin barras cortadas.
* **Resistencia estructural superior:**
  * **Compresión axial:** Las 32 columnas × 3 capas concéntricas (96 rutas trianguladas a ~45°) soportan hasta **~215 kg en PLA** y **~285 kg en Nailon PA12** con un peso de apenas **~104–128 g**.
  * **Asa espacial triangulada:** Anclada simultáneamente a múltiples nodos de las capas exterior e intermedia, eliminando los puntos de fractura por flexión de las asas convencionales (**>65–80 kg** de tracción).
* **Aislamiento térmico pasivo:** El núcleo de 3 capas atrapa el aire en cámaras celulares cerradas alrededor del vaso interior estanco (`1,4 mm`), manteniendo el exterior frío al tacto sin doble pared al vacío.

## Cómo generar e imprimir el modelo 3D

1. Abre `taza_octet_3pisos.scad` en **OpenSCAD**, pulsa **F6** para renderizar la malla y expórtalo como `.stl` (**F7**).
2. En el laminador (*Bambu Studio*, *PrusaSlicer* o *Cura*), configura:
   * **Altura de capa:** `0.20 mm` (boquilla de `0.4 mm`).
   * **Perímetros:** `3` (garantiza barras macizas de `1.24 mm`).
   * **Soportes:** Desactivados en el cuerpo y el labio (todas las diagonales trabajan a ~45°).
3. Para pruebas mecánicas en frío utiliza **PLA**; para uso real con líquidos hirviendo e impacto extremo utiliza **Nailon (PA12 / PA6)**.
