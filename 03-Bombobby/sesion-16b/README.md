# sesion-16b

## apuntes sesión

hola, estoy probando los diagramas de flujo ya que no me carga el preview. Gracias

## Diagramas de flujo

<details>
<summary><b>Flujo general</b></summary>

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial','lineColor':'#888780','primaryTextColor':'#222222'}}}%%
flowchart TD
    A([Inicio]) --> B["<b>Encender el sistema</b><br/>Botón 1 mantenido 2 segundos"]
    B --> C["<b>Menú de personajes</b><br/>Pantalla: «Elige tu vida»<br/>Encoder elige entre cuatro"]
    C --> D{"<b>¿Botón 2 presionado?</b><br/>Selección de personaje"}
    D -- No --> C
    D -- Sí --> E["<b>Iniciar reproducción</b><br/>Primera infancia (0–5 años)<br/>Audio base de 20 s en bucle"]

    E --> F["<b>Navegar por las etapas</b><br/>Encoder: adelante o atrás<br/>Anita, Sofía y Nicolás se detienen<br/>en su última etapa"]
    F --> X{"<b>¿Giliano sigue avanzando<br/>después de su vejez?</b>"}
    X -- Sí --> W["<b>Vuelve a la primera etapa</b><br/>Primera infancia (0–5 años)<br/>El encoder se posiciona ahí"]
    W --> G
    X -- No --> G["<b>Reproducir paisaje sonoro</b><br/>Audio base de la etapa en bucle<br/>Volumen con Perilla 1"]

    G --> H{"<b>¿Presionó un botón<br/>de capa (3, 4 o 5)?</b>"}
    H -- Sí --> I["<b>Reproducir capa</b><br/>Casa, Escuela/Trabajo o País<br/>10 a 20 s · reemplaza la capa anterior"]
    I --> J
    H -- No --> J{"<b>¿Giliano en<br/>su vejez?</b>"}

    J -- Sí --> K["<b>Audio distorsionado</b><br/>Recuerdo borroso"]
    K --> L["<b>Presionar Recordar</b><br/>Pulsador del encoder: la vejez<br/>se repite con audio nítido"]
    L --> O
    J -- No --> O{"<b>¿Botón 1 con<br/>presión corta?</b>"}

    O -- Sí --> P["<b>Pausar o reanudar</b><br/>El sistema sigue encendido"]
    P --> F
    O -- No --> Q{"<b>¿Botón 1 mantenido<br/>por 2 segundos?</b>"}

    Q -- Sí --> R["<b>Apagar el sistema</b><br/>Detiene todo el audio"]
    R --> S([Fin])
    Q -- No --> T{"<b>¿Botón 2 mantenido<br/>por 2 segundos?</b>"}

    T -- Sí --> U["<b>Reiniciar</b><br/>Regresa al menú de personajes"]
    U --> C
    T -- No --> F

    subgraph LEY ["Leyenda"]
        direction TB
        L1["Acción con perilla o encoder"]:::perilla
        L2["Acción con botón"]:::boton
        L3["Proceso del sistema"]:::proceso
    end

    classDef inicio fill:#EEEBE3,stroke:#B4B2A9,stroke-width:1px,color:#2C2C2A;
    classDef perilla fill:#E1F5EE,stroke:#5DCAA5,stroke-width:1.5px,color:#085041;
    classDef boton fill:#FAECE7,stroke:#F0997B,stroke-width:1.5px,color:#712B13;
    classDef proceso fill:#FAFAF8,stroke:#D3D1C7,stroke-width:1.5px,color:#2C2C2A;

    class A,S inicio;
    class B,L,P,R,U boton;
    class C,F perilla;
    class D,E,G,H,I,J,K,O,Q,T,W,X proceso;

    linkStyle default stroke:#888780,stroke-width:1.5px;
```

</details>

<details>
<summary><b>Flujo de botones</b></summary>

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial','lineColor':'#888780','primaryTextColor':'#222222'}}}%%
flowchart TD
    A([Inicio]) --> B["<b>Esperar pulsación</b><br/>Botones 1 a 5 y pulsador del encoder"]

    B --> C{"<b>¿Botón 1?</b>"}
    C -- Sí --> C1{"<b>¿Mantenido 2 s?</b>"}
    C1 -- Sí --> C2["<b>Encender o apagar</b><br/>Botón 1 mantenido 2 s"]
    C1 -- No --> C3["<b>Pausar o reanudar</b><br/>Presión corta de Botón 1"]
    C -- No --> D{"<b>¿Botón 2?</b>"}

    D -- Sí --> D1{"<b>¿Mantenido 2 s?</b>"}
    D1 -- Sí --> D2["<b>Reiniciar</b><br/>Cambia de personaje<br/>y regresa al menú"]
    D1 -- No --> D4{"<b>¿Está en el menú<br/>de personajes?</b>"}
    D4 -- Sí --> D3["<b>Seleccionar personaje</b><br/>Confirma lo elegido"]
    D4 -- No --> D5["<b>Sin cambios</b><br/>Se mantiene en la misma pantalla"]
    D -- No --> E{"<b>¿Botón 3, 4 o 5?</b>"}

    E -- Sí --> E1{"<b>¿Hay otra capa<br/>sonando?</b>"}
    E1 -- Sí --> E2["<b>Detener la capa anterior</b>"]
    E2 --> E3
    E1 -- No --> E3["<b>Reproducir la capa</b><br/>Botón 3: Casa · Botón 4: Escuela/Trabajo<br/>Botón 5: País · dura 10 a 20 s"]
    E -- No --> F{"<b>¿Pulsador<br/>del encoder?</b>"}

    F -- Sí --> F1{"<b>¿Vejez de Giliano<br/>con audio distorsionado?</b>"}
    F1 -- Sí --> F2["<b>Recordar</b><br/>La vejez se repite sin distorsión"]
    F1 -- No --> F3["<b>Sin cambios</b><br/>El audio ya es nítido"]
    F -- No --> B

    C2 --> B
    C3 --> B
    D2 --> B
    D3 --> B
    D5 --> B
    E3 --> B
    F2 --> B
    F3 --> B

    subgraph LEY ["Leyenda"]
        direction TB
        L1["Función del botón"]:::boton
        L2["Decisión o espera"]:::proceso
    end

    classDef inicio fill:#EEEBE3,stroke:#B4B2A9,stroke-width:1px,color:#2C2C2A;
    classDef boton fill:#FAECE7,stroke:#F0997B,stroke-width:1.5px,color:#712B13;
    classDef proceso fill:#FAFAF8,stroke:#D3D1C7,stroke-width:1.5px,color:#2C2C2A;

    class A inicio;
    class C2,C3,D2,D3,E2,E3,F2 boton;
    class B,C,C1,D,D1,D4,D5,E,E1,F,F1,F3 proceso;

    linkStyle default stroke:#888780,stroke-width:1.5px;
```

</details>

<details>
<summary><b>Flujo de perillas</b></summary>

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Arial','lineColor':'#888780','primaryTextColor':'#222222'}}}%%
flowchart TD
    A([Inicio]) --> B["<b>Menú de personajes</b><br/>Encoder: cuatro opciones"]
    B --> P1["<b>Giliano</b><br/>1956"]
    B --> P2["<b>Anita</b><br/>1991"]
    B --> P3["<b>Sofía</b><br/>2004"]
    B --> P4["<b>Nicolás</b><br/>2013"]

    P1 --> C
    P2 --> C
    P3 --> C
    P4 --> C
    C{"<b>¿Botón 2 presionado?</b><br/>Confirma personaje"}
    C -- No --> B
    C -- Sí --> D["<b>Reproducir primera etapa</b><br/>Primera infancia (0–5 años)"]

    D --> E["<b>Encoder: línea de tiempo</b><br/>Hasta seis rangos de edad"]
    E --> T1["<b>Primera infancia</b><br/>0–5"]
    E --> T2["<b>Infancia</b><br/>6–11"]
    E --> T3["<b>Adolescencia</b><br/>12–18"]
    E --> T4["<b>Juventud</b><br/>19–29"]
    E --> T5["<b>Adultez</b><br/>30–59"]
    E --> T6["<b>Vejez</b><br/>60–80"]

    T1 --> F
    T2 --> F
    T3 --> F
    T4 --> F
    T5 --> F
    T6 --> F
    F{"<b>¿El encoder avanza más allá de<br/>la última etapa del personaje?</b><br/>Giliano 6 · Anita 5<br/>Sofía 4 · Nicolás 3"}
    F -- No --> H["<b>Reproducir etapa</b><br/>Audio base de 20 s en bucle"]
    F -- Sí --> G{"<b>¿El personaje<br/>es Giliano?</b>"}
    G -- Sí --> M["<b>Vuelve a la primera etapa</b><br/>Primera infancia (0–5 años)<br/>El encoder se posiciona ahí"]
    M --> D
    G -- No --> N["<b>Fin del recorrido</b><br/>No hay más etapas<br/>El encoder no avanza"]
    N -- Encoder retrocede --> E

    H --> I{"<b>¿Giliano en<br/>su vejez?</b>"}
    I -- Sí --> J["<b>Audio borroso</b><br/>Recuerdo difuso"]
    J --> K["<b>Recordar</b><br/>Pulsador del encoder: nitidez"]
    K --> E
    I -- No --> E

    V1([Perilla 1: volumen]) --> V2["<b>Leer potenciómetro</b><br/>Valor de 0 a 100"]
    V2 --> V3{"<b>¿El volumen cambió?</b>"}
    V3 -- Sí --> V4["<b>Ajustar volumen</b><br/>Izquierda: 0 · Derecha: 100"]
    V3 -- No --> V5["<b>Sin cambios</b>"]
    V4 --> V2
    V5 --> V2

    subgraph LEY ["Leyenda"]
        direction TB
        L1["Acción con perilla o encoder"]:::perilla
        L2["Acción con botón"]:::boton
        L3["Proceso del sistema"]:::proceso
    end

    classDef inicio fill:#EEEBE3,stroke:#B4B2A9,stroke-width:1px,color:#2C2C2A;
    classDef perilla fill:#E1F5EE,stroke:#5DCAA5,stroke-width:1.5px,color:#085041;
    classDef boton fill:#FAECE7,stroke:#F0997B,stroke-width:1.5px,color:#712B13;
    classDef proceso fill:#FAFAF8,stroke:#D3D1C7,stroke-width:1.5px,color:#2C2C2A;

    class A,V1 inicio;
    class B,E,P1,P2,P3,P4,T1,T2,T3,T4,T5,T6,V2,V4 perilla;
    class K boton;
    class C,D,F,G,H,I,J,M,N,V3,V5 proceso;

    linkStyle default stroke:#888780,stroke-width:1.5px;
```
</details>


# Declaración de IA
## Uso de IA en el desarrollo

El proyecto se trabajó con Claude (Anthropic) como apoyo en una conversación larga, en la que se le fue explicando la idea y los avances del grupo. La idea, los personajes, los sonidos y el armado físico fueron decisiones del grupo. Claude ayudó a explorar opciones, ordenar la información, escribir y probar código y resolver dudas de electrónica y carcasa.

<details>
<summary><b>Búsqueda de la idea inicial</b></summary>

> "para un ramo de programación me están pidiendo de proyecto trabajar con parlantes y la libertad de crear lo que sea a base de eso, dame algunas ideas"

> "tenemos una idea de trabajar con las temperaturas, ¿Cómo suena el día? [...] ¿tú crees que se podría hacer con una raspberry pi pico?"

> "tengo otra idea, es como la vida promedio de una persona chilena, como que sea muy experiencia sonora desde la nostalgia y recuerdo [...] pero no sé cómo profundizar en la idea y que sea interactiva"

**Respuesta de Claude:** Dio una lista de ideas con sensores, pantallas y botones. Sobre la idea de las temperaturas, dijo que era posible con una Pico W y sugirió usar la temperatura para definir el tono y no la amplitud. Para la idea de la vida chilena propuso una perilla como línea de tiempo, botones como capas de sonido, un efecto de "nitidez del recuerdo" y el uso de bancos de sonido libres.

**Decisión del grupo:** Elegimos la idea de la vida de personas chilenas y la desarrollamos con nuestros propios personajes y ajustes.

</details>

<details>
<summary><b>Personajes y comprensión del público</b></summary>

> "esta es como una idea de personajes" (se adjuntó el archivo con los cuatro personajes)

> "pero tú crees que esto lo puede entender a la sencilla una persona de público?"

> "sabes que decidimos que la gente no se cruce porque confunde a la experiencia"

**Respuesta de Claude:** Ordenó las etapas de cada personaje en una línea de tiempo y propuso que la perilla recorriera años calendario. Reconoció que, tal como estaba, el público podría no entender el proyecto. Recomendó simplificar los controles, hacer que la pantalla explique lo que ocurre, dejar una placa con instrucciones en la carcasa y probar la radio con personas que no conocieran el proyecto.

**Decisión del grupo:** Los personajes y sus historias son del grupo. Descartamos los encuentros entre personajes y dejamos que cada persona recorra una vida a su gusto.

</details>

<details>
<summary><b>Referentes</b></summary>

> "con todo este proyecto tienes idea de algún referente de lenguaje?"

> "[lista de 10 referentes] ¿qué rescatamos de estos 10 referentes para el proyecto?"

**Respuesta de Claude:** Buscó en la web referentes internacionales y chilenos de sonido y memoria, y los usamos como punto de partida. Después el grupo aportó su propia lista de 10 referentes, y Claude armó una tabla con lo que se rescata de cada uno y cómo se traduce al proyecto. Aclaró que había que verificar algunas atribuciones antes de citarlas.

**Decisión del grupo:** La selección final y la bibliografía del informe las revisamos nosotras. [Completar: cómo se verificaron las fuentes.]

</details>

<details>
<summary><b>Materiales y organización del trabajo</b></summary>

> "me podrías hacer un bill of materials sobre este proyecto" / "en lenguaje readme"

> "tengo una semana para hacer este proyecto, ¿cómo me recomiendas organizarme con mi grupo de 4?"

**Respuesta de Claude:** Armó la lista de materiales con precios estimados, avisando que no verificó precios ni enlaces. Para la semana propuso un reparto de roles (electrónica, código, audio y carcasa), un cronograma y un alcance mínimo.

**Decisión del grupo:** Los componentes se compraron según nuestro diseño final, que cambió respecto a la primera lista (por ejemplo, 2 módulos DFPlayer en vez de 4). [Completar: confirmar precios finales.]

</details>

<details>
<summary><b>Ordenar los audios de cada personaje</b></summary>

> "te pedí ayuda para ordenar las ideas de audio para cada personaje"

> "pero quiero que me ayudes con ideas para los que faltan"

**Respuesta de Claude:** Ordenó los sonidos que el grupo ya había definido por personaje, etapa y capa (casa, escuela/trabajo y país) y marcó lo que faltaba. Movió algunos sonidos entre categorías y propuso ideas para los huecos. Pidió confirmar los cambios.

**Decisión del grupo:** Revisamos y elegimos los sonidos. [Completar: de dónde salieron los audios finales (grabación propia, bancos libres, etc.).]

</details>

<details>
<summary><b>Primeras pruebas: lenguaje y conexiones</b></summary>

> "si el lenguaje de todo este proyecto es C++"

> "yo no entiendo nada de conexiones, ¿podrías hacerme un esquema o dibujo de esto?"

**Respuesta de Claude:** Orientó el trabajo hacia C++ con el SDK de la Raspberry Pi Pico 2 W en VS Code y dejó un proyecto de prueba listo para compilar. Explicó cómo funciona la protoboard y entregó tablas de conexión paso a paso entre la Pico, el DFPlayer, la pantalla, el encoder y los botones.

**Decisión del grupo:** Armamos y probamos el cableado físico en el taller. Las conexiones las fuimos corrigiendo con las pruebas reales.

</details>

<details>
<summary><b>Volumen, amplificador y energía</b></summary>

> "funcionó súper bien, ahora necesito que el parlante suene más fuerte y mi profe me recomendó esto para subirle el volumen y también ocupar una batería"

> "si tengo 2 dfplayer, ¿necesito 2 pam?"

**Respuesta de Claude:** Explicó cómo usar un amplificador PAM8403 y un regulador LM2596 para alimentar con una power bank, y cómo ajustarlo a 5 V antes de conectar nada. Ayudó a diagnosticar por qué no sonaba el parlante, probando el DFPlayer sin el amplificador.

**Decisión del grupo:** Elegimos los componentes siguiendo también la recomendación de nuestro profesor, y las pruebas se hicieron con el hardware real.

</details>

<details>
<summary><b>Carcasa</b></summary>

> "me recomiendas hacer una carcasa de madera?" / "este es mi moodboard"

> "ya no haremos la idea de esquinas curveadas al interior, solo haremos un marco [...] ¿me recomiendas hacer un rectángulo con tarugos y de ahí curvear las esquinas?"

**Respuesta de Claude:** Sugirió medidas aproximadas (30 × 18 × 12 cm), propuso tres distribuciones de los controles según nuestro moodboard y explicó con dibujos cómo cortar el marco de madera.

**Decisión del grupo:** El diseño final, los materiales y la construcción de la carcasa son nuestros.

</details>

<details>
<summary><b>Estructura del código y proceso de programación</b></summary>

> "dime todo el proceso para hacer el código de todo el proyecto, ya tenemos los audios y todos los materiales"

> "nosotras como grupo definimos estas clases para hacer el código: Main.cpp, Boton, Perilla, Pantalla, Parlante, SonidosCapas, SonidosBase, Personajes, CMakeLists.txt, Library"

**Respuesta de Claude:** Propuso programar por etapas, probando cada pieza sola antes de juntarlas: controles, audio con dos módulos, datos, lógica y pantalla. Con las clases que definió el grupo generó el proyecto, incluidas las clases Boton, Perilla, Pantalla, Parlante y Encoder, y fue entregando versiones en carpetas comprimidas.

**Decisión del grupo:** Definimos la estructura de clases y probamos y cargamos el código en la Pico. [Completar: qué parte entendimos, modificamos o reescribimos.]

</details>

<details>
<summary><b>Actualización del diseño y lógica del recorrido</b></summary>

> "hicimos una descripción con algunos cambios del proyecto, revisalo y dime si tienes dudas"

> "1. lactante no va, son 6 etapas 2. ya no existe la capa calle 3. tenemos 2 dfplayer 4. pasa a la siguiente etapa [...] 6. primero se reproduce borroso y al apretar recordar se reproduce de nuevo la vejez pero con sonido claro"

> "lo que nosotras queremos es que uno recorra la etapa de vida a su gusto, sin que la máquina guíe el recorrido"

**Respuesta de Claude:** Detectó contradicciones en la descripción (cantidad de etapas, función del botón 2, qué pasa al terminar una etapa) y las planteó como preguntas. Con nuestras respuestas armó el programa completo y lo probó en simulación en el computador, aclarando que no pudo probar el audio real.

**Decisión del grupo:** Resolvimos las contradicciones y fijamos las reglas finales de funcionamiento: 6 etapas, 3 capas, 2 DFPlayer y 5 botones.

</details>

<details>
<summary><b>Capas sobre las etapas</b></summary>

> "Como tengo 2 DFPlayer, si presiono una capa encima de una etapa, ¿la etapa se mantiene reproduciendo donde quedó o se reinicia?"

> "si quiero eso que la capa se superponga a la etapa, pero que solo una capa se reproduzca, no que varias se reproduzcan"

**Respuesta de Claude:** Explicó cómo se comportan los dos módulos al pausar y reanudar. Después modificó el código para que la capa suene encima de la etapa, bajando el volumen de la etapa al 40 %, con una sola capa a la vez.

**Decisión del grupo:** Elegimos el comportamiento de superposición. Claude avisó que lo probó solo en simulación y que había que verificarlo con los dos DFPlayer conectados.

</details>

<details>
<summary><b>Efecto de audio borroso y botón "Recordar"</b></summary>

> "necesito que en las capas de recuerdo haya una especie de 'borrosidad' en los audios de Giliano. Estos efectos de sonido deben crearse con la misma raspberry, sin crear nuevos archivos de audio."

> "El botón que funciona como recordar no está funcionando [...] La corrupción del audio se genera con intervenciones con el código, que se suba y baje el volumen, que se corte por breves segundos, que se sature el audio, que se vuelva inaudible"

**Respuesta de Claude:** Explicó que la Pico no puede filtrar el audio real. Lo simuló con órdenes al DFPlayer (vaivén de volumen, cortes breves y cambio de ecualizador). Corrigió el botón Recordar suponiendo que fallaba por buscar un archivo que no existía, y actualizó la pantalla con los bocetos del grupo. Avisó que no compiló esas versiones con el SDK de la Pico ni las escuchó en hardware real.

**Decisión del grupo:** Ajustamos la intensidad del efecto escuchándolo, probamos las versiones en la radio y pedimos cambios de diseño en la pantalla.

</details>
