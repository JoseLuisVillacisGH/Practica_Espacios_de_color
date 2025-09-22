# Practica_Espacios_de_color
Repositorio para la práctica: "Espacios de color: comparación y casos prácticos"

## Espacios de color implementados

### RGB
- Conversión de BGR a RGB mediante OpenCV
- Aplicación de máscaras
- Ejemplo práctico: resaltar objetos (Señal de STOP)

### HSV
- Conversión de BGR a HSV mediante OpenCV
- Ejemplo práctico: cambios de tono de objetos modificando el canal H (camiseta azul-> camiseta verde)

### CIELAB (Lab)
- Conversión de BGR a Lab mediante OpenCV
- Ejemplo práctico: edición de imagen, mediante la modificación manual del canal L para aclarar la imagen sin alterar colores

### YCrCb
- Conversión de BGR a YCrCb mediante OpenCV
- Separación de los canales de YCrCb y visualización de ellos

### Escala de grises
- Conversión de BGR a Escala de grises mediante OpenCV
- Aplicación de SOBELX
- Ejemplo práctico: detección de barras verticales en un código de barras mediante el uso de SOBEL X

### XYZ 
- Conversión de BGR a XYZ mediante OpenCV
- Separación de los canales XYZ
- Ejemplo práctico: cálculo de las coordenadas cromáticas a partir de una imagen de ejemplo 


## Intrucciones de ejecución

1. Clonar el repositorio
2. Dentro del Notebook modificar la variable de ruta de imagenes
3. Ejecutar celdas dentro del Notebook

## Dependencias necesarias

Las dependencias necesarias son:
- Python
- OpenCV
- Numpy
- Matplotlib

### Instalacion rapida

```bash
pip install opencv-python numpy matplotlib