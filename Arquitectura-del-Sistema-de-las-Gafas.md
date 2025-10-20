```mermaid
graph TD
    %% --- Definición de Estilos (Colores) ---
    classDef input output fill:#3498db,stroke:#2980b9,stroke-width:2px,color:#fff;
    classDef processing fill:#9b59b6,stroke:#8e44ad,stroke-width:2px,color:#fff;
    classDef privacy fill:#e74c3c,stroke:#c0392b,stroke-width:2px,color:#fff;
    classDef sensors fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff;
    %% Estilo para spacers invisibles
    classDef invisible stroke-width:0px,fill:transparent,color:transparent;

    %% --- Diagrama de Arquitectura ---
    subgraph GAFAS ["Dispositivo Físico: GAFAS (Procesamiento 100% Local)"]
        direction TB

        A["Input: Módulo de Cámara<br/>(Vídeo en tiempo real)"] --> B("Módulo de Contexto y Privacidad");
        
        subgraph SENS ["Sensores Adicionales"]
            S1["Giroscopio/Acelerómetro"]
            S2["GPS/Baliza (Zonas sensibles)"]
        end

        SENS --"Datos de Contexto"--> B;

        B --"Vídeo Filtrado/Permitido"--> C{"Edge AI Chip"};

        subgraph C ["Motor de IA"]
            direction TB
            D["1. Visión por Computador (CV)"]
            D --"Datos Estructurados<br/>(Objetos, Texto, Caras)"--> E["2. Modelo de Lenguaje (LLM)"]
            E --"Descripción Generada (Texto)"--> F["3. Síntesis de Voz (TTS)"]
        end

        B --"Acción de control<br/>(ej. Desactivar Cámara)"--> A;
        
        F --"Audio Descriptivo"--> G["Output: Altavoz de Hueso"];

        %% --- MODIFICACIÓN AQUÍ ---
        subgraph PRIV ["Bucle de Privacidad<br/>(Datos Volátiles)"]
            direction TB
            PRIV_SPACER( )
            P1("NO Almacenamiento")
            P2("NO Identificación")
            P3("Eliminación Inmediata")
        end
        
        C --"Procesa Datos"--> PRIV;

    end

    %% --- Aplicación de Estilos ---
    class A,G input;
    class S1,S2 sensors;
    class C,D,E,F processing;
    class B,P1,P2,P3 privacy;
    class PRIV_SPACER invisible; 