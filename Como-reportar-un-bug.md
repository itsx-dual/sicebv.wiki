# ¿Que es un reporte de bug?
Es un informe, escrito o hablado sobre uno o mas problemas de un producto de software.

Un reporte debe ser capaz de contestar las siguientes preguntas:
- ¿Cual es el problema?
- ¿Como puede el desarrollador reproducir el bug?
- ¿En donde se encuentra el problema o donde fue descubierto?

# Recomendaciones
## Titulos concisos pero descriptivos.
En terminos generales, el titulo debe ser capaz de responder rapidamente a cual es el problema y donde se encuentra este.

### Mala practica:
~El programa crasheo~

### Buena practica:
NullReferenceException al dar seleccionar valor en ComboBox `submarcas` de Vehiculos desaparecidos.

## Una imagen vale mas que mil palabras
De ser posible, incluir una o mas imagenes, videos o GIFs para poder observar el error directamente, estas pueden ir en cualquier parte del issue siempre y cuando ayuden a describir de mejor manera el bug.

![Screencast From 2025-01-17 15-31-48 mp4](https://github.com/user-attachments/assets/4ac3b9ab-a872-42bb-bf4f-b45e75e007b1)

## Descripcion detalladamente el error sin caer en la obviedad.
La descripcion debe contener suficientes detalles como para comprender el error en su totalidad, sin caer en excesivo uso de tecnisismos, obviedades o verborrea sin sentido.

### Mala practica:
~El programa se congelo y no hace nada~

### Buena practica:
Al seleccionar el valor `Alfa Romeo` en el catalogo de submarcas que se muestra en la pestaña de vehiculos desaparecidos se produce un NullReferenceException. Este no se da si se seleccionan otros valores.

## Describir pasos para reproducir el error
La descripcion debe ser, de preferencia, en una lista numerada, donde con lujo de detalle se describen los pasos para la reproduccion del error, esto es fundamental para que el programador pueda arreglar el error.

### Mala practica:
~Seleccionar valor `alfa romeo`~

~No puedo reproducir~

### Buena practica:
1. Llenar el formulario hasta la pestaña de vehiculos desaparecidos con los datos minimos requeridos, guardando en cada pestaña.
2. Llenar los campos minimos requeridos hasta el punto de seleccionar la submarca.
3. Seleccionar la submarca `Alfa Romeo`.

## Describir el comportamiento esperado.
Se debe describir lo que se espera que realice el programa en lugar del error.

### Mala practica:
~Que funcione~

~El programa no debe crashear~

### Buena practica
Al seleccionar la marca, se espera que el programa sea capaz de seguir con el flujo normal de registro

## Definir severidad
La severidad se evalua mediante la siguiente tabla, esta se pondra en el apartado correcto de github projects.

|Nivel de severidad|Descripcion|
|:-|:-|
|1|Error cosmetico que no afecta en el funcionamiento del programa|
|2|Error cosmetico o de funcionalidad que afecta minimamente a un conjunto de usuarios, hay 'truco' para evitar el error|
|3|Error cosmetico o de funcionalidad que afecta minimamente a un conjunto de usuarios, __no__ hay 'truco' para evitar el error|
|4|Error cosmetico o de funcionalidad que afecta a todos los usuarios. No hay manera de evitar el error|
|5|Error que impide la correcta funcionalidad de todo un modulo. Hay manera de evitarlo|
|6|Error que impide la correcta funcionalidad de todo un modulo. __No__ hay manera de evitarlo pero no bloquea el sistema|
|7|Error que bloquea el sistema|

Este valor se pondra en el campo `Priority` en la seccion de Projects en el issue.

![image](https://github.com/user-attachments/assets/f591cfb1-4221-4ff5-a3b6-31f994a5dbab)


# Plantilla recomendada
Para hacer mas facil la creacion de nuevos issues para los testers, pueden utilizar esta plantilla para iniciar rapidamente a capturar el bug. El titulo debe ser el nombre del issue. Las imagenes pueden ser simplemente arrastradas a GitHub. El nivel de severidad estara definido tambien al momento del registro del issue acerca del bug.

Pueden referirse [aqui](https://www.markdownguide.org/basic-syntax) para conocer mas acerca de como escribir mejores documentos en Markdown, formato que se utiliza mucho en este sitio.

```md
# Descripcion
# Como reproducir
1. 
# Comportamiento esperado.
```


