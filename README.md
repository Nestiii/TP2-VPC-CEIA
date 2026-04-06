# TP2

## Objetivo

Implementar un detector de maximo enfoque sobre un video aplicando tecnicas de analisis espectral similar al que utilizan las camaras digitales modernas. El video a procesar sera: `focus_video.mov`.

## Consigna

1. Se debe implementar un algoritmo que dada una imagen, o region, calcule la metrica propuesta en el paper "Image Sharpness Measure for Blurred Images in Frequency Domain" y realizar tres experimentos:
   1. Medicion sobre todo el frame.
   2. Medicion sobre una ROI ubicada en el centro del frame. Area de la ROI = 5 o 10% del area total del frame.

   Para cada experimento se debe presentar:
   - Una curva o varias curvas que muestren la evolucion de la metrica frame a frame donde se vea claramente cuando el algoritmo detecto el punto de maximo enfoque.

El algoritmo de deteccion a implementar debe detectar y devolver los puntos de maximo enfoque de manera automatica.

## Puntos extra

Aplicar unsharp masking para expandir la zona de enfoque y devolver.

## Como ejecutar

### 1. Clonar el repositorio

```bash
git clone https://github.com/Nestiii/TP2-VPC-CEIA.git
cd TP2-VPC-CEIA
```

### 2. Crear entorno virtual e instalar dependencias

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 3. Ejecutar el notebook

```bash
jupyter notebook tp2.ipynb
```
