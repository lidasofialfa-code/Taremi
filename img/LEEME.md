# Imágenes del prototipo

Versión 2 · 4 nov 2026, 11:40 p. m. Si un archivo falta, el prototipo muestra lo de antes.

Los archivos con espacios en el nombre (`Hoja mesa.png`, `Sin Flash.png`, etc.) son los originales de Lida: el código no los usa.

## img/camara/
| Archivo | Qué es | Dónde se ve |
| --- | --- | --- |
| `orden_desencuadrada.png` | La orden corrida, cortada a la izquierda (390×844) | Visor al abrir la cámara, con «Enfoca la hoja completa» |
| `orden_mesa.png` | La orden bien encuadrada en la mesa (390×844) | Visor después de enfocar, y en todas las fotos siguientes |
| `hoja.jpg` | La hoja recortada y derecha | Miniaturas (reducida por el código), «Revisa las hojas», «Revisa los datos» |
| `hoja_borrosa.jpg` | La misma hoja con desenfoque | Solo en «Revisa las hojas», para la hoja que salió borrosa |

Las fotos del visor llenan la pantalla; la barra de abajo (degradado, miniaturas, obturador, «Revisar») la dibuja el código encima. No hay archivo de miniatura: el código reduce `hoja.jpg`.

Sin flash: la simulación arranca con buena luz. `Sin Flash.png` y `Escaneo borroso.png` no se usan.

## img/galeria/
Como el lienzo de la fase 11, fila 39: la pantalla para elegir fotos con cuadros de color para lo que no es documento (no se pueden tocar).
