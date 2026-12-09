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
