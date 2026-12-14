# 🌋 Equipo 5 — Ruta Segura: Asistente de Evacuación Comunitaria (Valle de los Chillos)

> ⚠️ **Ejercicio académico.** Este proyecto simula una alerta volcánica para fines de aprendizaje del Semillero de Inteligencia Artificial. No reemplaza a los canales oficiales. Ante una emergencia real, siga las indicaciones de la Secretaría de Gestión de Riesgos, del Municipio de Quito y del ECU 911.

## Integrantes y Empresa Asignada
- **Empresa asignada:** Ruta Segura (Centro de Coordinación Comunitaria — Valle de los Chillos)
- **Integrantes:** Alex Erick Salazar Soto *(agrega aquí los nombres de tus compañeros si trabajas en equipo)*

## Instalación y Ejecución
1. Clonar el repositorio y entrar a la carpeta `Equipo_5_Ruta_Segura/`.
2. Instalar dependencias:
   ```bash
   pip install -r requirements.txt
   ```
3. Crear un archivo `.env` en la raíz del proyecto (excluido en `.gitignore`) con tu clave gratuita de Google AI Studio:
   ```text
   GOOGLE_API_KEY=tu_api_key_aqui
   ```
4. Abrir `proyecto_ruta_segura.ipynb` en VS Code o Jupyter y ejecutar las celdas en orden.
5. *(Opcional)* Abrir `http://localhost:6006` para ver las trazas y costos en Arize Phoenix.

## Arquitectura de la Solución
```text
                     ┌─────────────────────────────┐
   Usuario (chat) ──►│        ORQUESTADOR           │  create_agent + Gemini + InMemorySaver
                     └──────────────┬──────────────┘
      ┌──────────────┬──────────────┼──────────────┬──────────────┐
      ▼              ▼              ▼              ▼              ▼
 🧠 Normativa    📍 Lugares     🗺️ Rutas       🖼️ Multimodal   ✍️ Acción
 (RAG .txt)     (RAG fichas)   (OSMnx+Dijkstra) (Gemini visión) (registro .txt)
```

- **🧠 Agente de Normativa (RAG):** Indexa `01_Protocolo_Evacuacion_Lahares.txt` y `02_Plan_Brigadas_Comunitarias.txt` en ChromaDB (coseno). Responde citando documento y sección; ante dudas fuera de alcance responde `"No tengo esa información"` y deriva al ECU 911.
- **📍 Agente de Lugares:** Indexa las 30 fichas reales de `fichas_puntos_seguros.txt` guardando `LATITUD`, `LONGITUD` y `capacidad` en metadata. Incluye desambiguación por distancia coseno y mitigación de nombres populares/referencias locales del Valle de los Chillos.
- **🗺️ Agente de Rutas (`ruta_evacuacion` y `ruta_brigada`):** Filtra `zonas_amenaza_volcanica.geojson` por `nam == "Cotopaxi"`, elimina las aristas en riesgo en los grafos reales (`grafo_chillos_walk.graphml` y `grafo_chillos_drive.graphml`) y calcula rutas seguras con visualización en `folium`.
- **🖼️ Agente Multimodal:** Extrae en formato JSON (usando Few-Shot) los registros manuscritos de `imagenes/lista_brigada_conocoto.png`.
- **✍️ Agente de Acción (`registrar_evacuado`):** Valida los 6 campos obligatorios (Sección 8 del Plan de Brigadas) y descuenta en vivo el cupo disponible en `registro_evacuados.txt`.
- **🔭 Observabilidad, Hardening y Evaluación (Bonus):** Instrumentación automática con Arize Phoenix, validación de entrada + *System Prompt Hardening* contra *prompt injection*, y evaluación LLM-as-Judge (factualidad, seguridad y claridad).

## Algoritmo de Rutas y Comparación
- **Evacuación ciudadana:** Dijkstra multi-destino sobre el grafo peatonal sin aristas en zona de amenaza, eligiendo el punto seguro con cupo más cercano y validando las reglas del protocolo (velocidad 4/2 km/h, límite de 30 min y vehículo de brigada si es silla de ruedas a > 1 km).
- **Brigadas comunitarias:** TSP voraz (vecino más cercano sobre Dijkstra) con restricción de capacidad (`camioneta = 4`, `furgoneta = 6`, silla de ruedas = `2` lugares), priorizando sillas de ruedas y cercanía al cauce del río, desde la base **Parque La Armenia**.
- **Comparación obligatoria:** En `mapa_comparacion_amenaza.html` se contrasta la ruta más corta sobre el grafo completo (roja punteada, que cruza la zona de lahar) frente a la ruta sobre el grafo seguro (verde sólida, que rodea el polígono de amenaza).

## Decisiones de Diseño (Clases 1–7)
- **Tokens (Clase 1):** Los grafos `.graphml` superan varios millones de tokens; por eso se procesan en Python (`osmnx`/`networkx`) y solo se consultan chunks relevantes vía RAG.
- **Modelo y Parámetros (Clase 2):** `gemini-3.1-flash-lite` con `temperature=0` para respuestas deterministas, rápidas, multimodales y de bajo costo (`$0.10` in / `$0.40` out por 1M tokens).
- **Prompts (Clase 3):** System prompt estructurado y endurecido + Few-Shot JSON en el agente multimodal.
- **Chunking y `top_k` (Clases 4–5):** Chunking por sección numerada (normativa) y por ficha (lugares) con métrica coseno. Se probó `top_k=1` vs `top_k=4`, eligiendo `top_k=3` como balance entre cobertura y precisión.

## Limitaciones Conocidas
- Las velocidades de planificación son fijas según el protocolo y no incorporan tráfico en tiempo real ni bloqueos dinámicos de vías.
- Las referencias populares que no figuran como puntos seguros dependen del diccionario local de mitigación.
- La lectura manuscrita puede verse afectada por caligrafía muy borrosa, requiriendo confirmación del brigadista cuando faltan datos (como teléfonos).

##LINK DEl VIDEO 
https://ugye-my.sharepoint.com/:f:/r/personal/alex_salazars_ug_edu_ec/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Falex%5Fsalazars%5Fug%5Fedu%5Fec%2FDocuments%2Fsemillero%20netlife&share=cgrDQ0y1U8BiR4ua2%5Fw6wKryEgUDobNTgdwZhvM1yUpbgh5xyQ
  
