# Colocacions

App web para colocar coros, bandas e orquestras no escenario, a escala real: gradas, divisi, alturas, vista do público, pasar lista e exportación a imaxe ou PDF. En galego, catalán, éuscaro e castelán.

- Nun mesmo escenario poden convivir varios grupos (orquestra, coros, coro infantil, metais fóra de escena…), cada un coa súa posición, xiro e altura.
- Todo está en `index.html`; non hai que compilar nada nin fai falta base de datos.
- Os planos gárdanse no navegador de cada dispositivo. Para pasalos a outro: «Copia (.json)» e «Abrir copia».
- `sw.js` fai que funcione sen conexión despois da primeira visita.

En Vercel: importar o repositorio, *Framework Preset* «Other» e sen *Build Command*.
