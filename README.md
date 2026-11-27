Radar de Cargos

Un agente de búsqueda de empleo para Claude. Revisa cada mañana los portales de trabajo, descarta lo que no te sirve, puntúa cada aviso según tu perfil y lo deja en un panel donde marcas tu estado y redactas tu postulación. Tú decides y postulas: el radar solo lee.

(https://github.com/juanfcoconcha23-shepard/radar-de-cargos/actions/workflows/validar.yml/badge.svg)
![Licencia MIT](https://img.shields.io/badge/licencia-MIT-blue)
juanfcoconcha23-shepard OWNER

Qué hace

Busca en LinkedIn (avisos y publicaciones del tipo "buscamos…"), Laborum, Trabajando, Computrabajo, Chiletrabajos, Empleos Públicos, Indeed, Get on Board, bolsas de universidades, municipalidades y agregadores de ONG.

Filtra reemplazos, prácticas, primera línea, avisos vencidos o fuera de tu zona, y lo que tú definas.

Puntúa por niveles: tu prioridad número 1 siempre queda arriba. Cada aviso trae un porque honesto: por qué calza y qué brecha tienes.

Evita duplicados entre portales y no toca lo que ya marcaste.

Panel con pestañas Por cerrar, Me interesa, Postulé y Descartados; filtros; y un botón para redactar cartas y respuestas de formulario con tu experiencia real.
Te avisa solo cuando hay algo nuevo.

Requisitos

Una cuenta de Claude con skills habilitadas.

Para la búsqueda diaria: tareas programadas, y el navegador integrado de la app de escritorio o Claude en Chrome con tu sesión de LinkedIn abierta.

Para el panel: Artifacts con base de datos. Sin Artifacts, el radar usa un modo local con archivos JSON y una página HTML.

Python 3.9+ y `pyyaml`, solo si quieres correr los scripts a mano.


Instalación


Opción A: subir la skill a Claude (claude.ai)
Descarga `radar-de-cargos.skill` desde Releases, o empaquétala tú: `cd skills && zip -r ../radar-de-cargos.skill radar-de-cargos`.
En Claude, ve a Configuración → Capacidades → Skills y sube el archivo (si tu organización lo permite).

Opción B: Claude Code como plugin
```bash
/plugin marketplace add OWNER/radar-de-cargos
/plugin install radar-de-cargos@radar-de-cargos
```

Opción C: Claude Code, copiando la carpeta
```bash
git clone https://github.com/OWNER/radar-de-cargos.git
cp -r radar-de-cargos/skills/radar-de-cargos ~/.claude/skills/
```


Uso
Configura escribiéndole a Claude algo como:
> Quiero armar mi Radar de Cargos. Te adjunto mi CV. Busco cargos de experiencia de clientes en Santiago.
Claude te hará unas pocas preguntas, escribirá tu `perfil.yaml`, publicará el panel y programará la búsqueda diaria.
Revisa el panel cada mañana: marca Me interesa, Postulé o Descartar, y usa Redactar para la carta.
Ajusta cuando quieras: "sube el puntaje de los cargos públicos", "agrega Valparaíso", "deja de buscar en Indeed".
Para correrlo a pedido: "corre mi radar de cargos".
Estructura
```
radar-de-cargos/
├── .claude-plugin/            # manifiestos para instalar como plugin de Claude Code
├── .github/                   # integración continua y plantillas de issues
├── skills/radar-de-cargos/
│   ├── SKILL.md               # instrucciones principales (configurar, ejecutar, ajustar)
│   ├── references/            # seguridad, puntaje, esquema de datos, portales de Chile, panel
│   ├── assets/
│   │   ├── panel.html         # plantilla del panel (sin datos personales)
│   │   └── perfil.ejemplo.yaml
│   └── scripts/
│       ├── validar_perfil.py  # valida un perfil
│       └── generar_prompt.py  # arma el texto de la tarea programada
├── examples/                  # ejemplo de tarea programada generada
└── tools/validar_repo.py      # chequeos que corre la integración continua
```
Otros países
LinkedIn funciona en cualquier país. Para portales locales, crea `skills/radar-de-cargos/references/portales-<pais>.md` con el mismo formato de `portales-chile.md` (URL, cómo leer la lista, cómo leer el detalle, trampas) y agrega sus claves en `portales:` de tu perfil. Las contribuciones son bienvenidas: ver CONTRIBUTING.md.
Privacidad y uso responsable
Solo lectura. El radar nunca postula, nunca inicia sesión, nunca envía mensajes y nunca resuelve captchas. Si un portal muestra una verificación, se detiene ese día. Detalle en `references/seguridad.md`.
Tus datos son tuyos. `perfil.yaml`, la carpeta `radar/` y tus CV están en `.gitignore`. No subas tu perfil a un repositorio público.
Términos de uso. Cada portal tiene sus condiciones. El radar hace consultas moderadas, como una persona navegando, y tú eres responsable de usarlo de acuerdo con ellas.
Los avisos que lee son contenido de terceros: el radar los resume con sus palabras y no los copia.
Licencia
MIT.
