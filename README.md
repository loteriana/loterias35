# hora-rd.js — Convertir la hora de un sorteo dominicano a tu zona horaria
Son las 8:55 p. m. en Santo Domingo. ¿A qué hora es eso en Nueva York? En enero son las 7:55 p. m., pero en julio el reloj marca las 8:55 p. m. en ambas ciudades. República Dominicana mantiene UTC−4 durante todo el año, mientras que Nueva York cambia la hora según la temporada. Por eso la fecha importa tanto como la hora del sorteo. timeanddate.com
## Cómo convertir la hora de un sorteo
Guarda hora-rd.js y abre la terminal en la carpeta donde está el archivo. Necesitas Node.js.
Escribe la hora del sorteo tal como aparece en República Dominicana. Puedes usar 20:55 o "8:55 p. m.".
Indica tu zona horaria, como America/New_York o Europe/Madrid. Si la omites, el script usa la zona configurada en tu equipo.
Agrega la fecha en formato AAAA-MM-DD si el sorteo corresponde a otro día. Si la omites, el script toma la fecha actual de República Dominicana.
## Cuándo cambia también el día
En el segundo ejemplo, las 9:00 p. m. del 15 de julio en Santo Domingo corresponden a las 3:00 a. m. del 16 de julio en Madrid. Si vas a poner un recordatorio, copia la hora y el día que muestra el script. Ese detalle evita guardar la alarma para la madrugada equivocada.
## Dónde consultar la hora de partida
El script convierte la hora que introduces. Para encontrar el horario del sorteo, revisa el nombre del juego y la fecha en el sitio del operador o consulta la tabla de Loterías Dominicanas. Si tienes un boleto a mano, usa el nombre impreso para distinguir entre sorteos de la tarde y de la noche.
