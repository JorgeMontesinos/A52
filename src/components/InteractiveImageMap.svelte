<script>
    import img1 from "./imagenes/sternum1.png";
    import img2 from "./imagenes/sternum4.png";
    let selectedArea = null;
    let hoveredArea = null;
    let currentView = "anterior";
    // Definición de las áreas del esternón con sus propiedades
    const areas = [
        {
            id: "manubrium",
            name: "Manubrio",
            path:
                "M 150 50 L 180 50 L 190 80 L 185 120 L 165 120 L 160 120 L 155 120 L 135 120 L 130 80 L 140 50 Z",
            color: "#FF6B6B",
            properties: {
                description:
                    "Porción superior del esternón, de forma cuadrangular",
                articulations: [
                    "Clavículas",
                    "Primera costilla",
                    "Segunda costilla",
                ],
                landmarks: ["Escotadura yugular", "Escotaduras claviculares"],
                clinicalNote: "Punto de referencia para procedimientos médicos",
            },
        },
        {
            id: "body",
            name: "Cuerpo (Corpus)",
            path: "M 135 120 L 185 120 L 180 250 L 160 250 L 140 250 Z",
            color: "#4ECDC4",
            properties: {
                description: "Porción media y más larga del esternón",
                articulations: ["Costillas 3-7"],
                features: [
                    "Cuatro segmentos esternales fusionados",
                    "Superficie anterior convexa",
                ],
                clinicalNote: "Sitio común para biopsia de médula ósea",
            },
        },
        {
            id: "xiphoid",
            name: "Proceso Xifoides",
            path:
                "M 140 250 L 160 250 L 165 270 L 160 290 L 150 290 L 145 270 Z",
            color: "#95E1D3",
            properties: {
                description: "Porción inferior y más pequeña del esternón",
                characteristics: [
                    "Cartilaginoso en jóvenes",
                    "Se osifica con la edad",
                    "Forma variable",
                ],
                clinicalNote:
                    "Punto de referencia para RCP (reanimación cardiopulmonar)",
                warning: "Puede fracturarse durante compresiones torácicas",
            },
        },
        {
            id: "jugular-notch",
            name: "Escotadura Yugular",
            path:
                "M 140 50 L 150 50 L 155 45 L 160 40 L 165 45 L 180 50 L 175 55 L 165 60 L 155 60 L 145 55 Z",
            color: "#F38181",
            properties: {
                description: "Depresión en el borde superior del manubrio",
                location: "Entre las articulaciones esternoclaviculares",
                palpation: "Fácilmente palpable en la base del cuello",
                clinicalUse: "Punto de referencia anatómico importante",
            },
        },
        {
            id: "sternal-angle",
            name: "Ángulo Esternal (Ángulo de Louis)",
            path: "M 130 115 L 190 115 L 190 125 L 130 125 Z",
            color: "#FFA07A",
            properties: {
                description: "Unión entre el manubrio y el cuerpo del esternón",
                significance: "Punto de referencia clínico crucial",
                landmarks: [
                    "Nivel de la segunda costilla",
                    "Bifurcación traqueal",
                    "Arco aórtico",
                ],
                clinicalUse: "Conteo de costillas y espacios intercostales",
            },
        },
    ];

    function handleAreaClick(area) {
        selectedArea = selectedArea?.id === area.id ? null : area;
    }

    function handleAreaHover(area) {
        hoveredArea = area;
    }

    function handleAreaLeave() {
        hoveredArea = null;
    }

    function getAreaOpacity(area) {
        if (selectedArea?.id === area.id) return 0.6;
        if (hoveredArea?.id === area.id) return 0.4;
        return 0.2;
    }
</script>

<div class="interactive-container">
    <div class="image-wrapper">
        <div class="image-container">
            <!-- Imagen real del esternón -->
            <img
                src={currentView === "anterior" ? img1 : img2}
                alt="Esternón humano"
                class="sternum-image"
            />

            <!-- SVG overlay para áreas interactivas -->
            <svg viewBox="0 0 320 340" class="sternum-svg-overlay">
                <!-- Áreas interactivas -->
                {#each areas as area}
                    <path
                        d={area.path}
                        fill={area.color}
                        opacity={getAreaOpacity(area)}
                        stroke={selectedArea?.id === area.id
                            ? "#000"
                            : area.color}
                        stroke-width={selectedArea?.id === area.id ? "3" : "1"}
                        class="interactive-area"
                        on:click={() => handleAreaClick(area)}
                        on:mouseenter={() => handleAreaHover(area)}
                        on:mouseleave={handleAreaLeave}
                        role="button"
                        tabindex="0"
                        aria-label={area.name}
                    />
                {/each}
            </svg>
        </div>

        <!-- Etiqueta flotante al hacer hover -->
        {#if hoveredArea && !selectedArea}
            <div class="hover-label">
                {hoveredArea.name}
            </div>
        {/if}
    </div>

    <!-- Panel de propiedades -->
    <div class="properties-panel" class:visible={selectedArea}>
        {#if selectedArea}
            <div class="panel-header">
                <h2>{selectedArea.name}</h2>
                <button class="close-btn" on:click={() => (selectedArea = null)}
                    >✕</button
                >
            </div>

            <div class="panel-content">
                <div class="property-section">
                    <h3>Descripción</h3>
                    <p>{selectedArea.properties.description}</p>
                </div>

                {#if selectedArea.properties.articulations}
                    <div class="property-section">
                        <h3>Articulaciones</h3>
                        <ul>
                            {#each selectedArea.properties.articulations as articulation}
                                <li>{articulation}</li>
                            {/each}
                        </ul>
                    </div>
                {/if}

                {#if selectedArea.properties.landmarks}
                    <div class="property-section">
                        <h3>Puntos de Referencia</h3>
                        <ul>
                            {#each selectedArea.properties.landmarks as landmark}
                                <li>{landmark}</li>
                            {/each}
                        </ul>
                    </div>
                {/if}

                {#if selectedArea.properties.features}
                    <div class="property-section">
                        <h3>Características</h3>
                        <ul>
                            {#each selectedArea.properties.features as feature}
                                <li>{feature}</li>
                            {/each}
                        </ul>
                    </div>
                {/if}

                {#if selectedArea.properties.characteristics}
                    <div class="property-section">
                        <h3>Características</h3>
                        <ul>
                            {#each selectedArea.properties.characteristics as characteristic}
                                <li>{characteristic}</li>
                            {/each}
                        </ul>
                    </div>
                {/if}

                {#if selectedArea.properties.location}
                    <div class="property-section">
                        <h3>Ubicación</h3>
                        <p>{selectedArea.properties.location}</p>
                    </div>
                {/if}

                {#if selectedArea.properties.palpation}
                    <div class="property-section">
                        <h3>Palpación</h3>
                        <p>{selectedArea.properties.palpation}</p>
                    </div>
                {/if}

                {#if selectedArea.properties.significance}
                    <div class="property-section">
                        <h3>Importancia</h3>
                        <p>{selectedArea.properties.significance}</p>
                    </div>
                {/if}

                {#if selectedArea.properties.clinicalNote || selectedArea.properties.clinicalUse}
                    <div class="property-section clinical">
                        <h3>Nota Clínica</h3>
                        <p>
                            {selectedArea.properties.clinicalNote ||
                                selectedArea.properties.clinicalUse}
                        </p>
                    </div>
                {/if}

                {#if selectedArea.properties.warning}
                    <div class="property-section warning">
                        <h3>⚠️ Advertencia</h3>
                        <p>{selectedArea.properties.warning}</p>
                    </div>
                {/if}
            </div>
        {/if}
    </div>
</div>

<style>
    .interactive-container {
        display: flex;
        gap: 2rem;
        padding: 2rem;
        min-height: 100vh;
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
    }

    .image-wrapper {
        flex: 1;
        display: flex;
        align-items: center;
        justify-content: center;
        position: relative;
    }

    .image-container {
        position: relative;
        width: 100%;
        max-width: 400px;
        background: white;
        border-radius: 20px;
        padding: 2rem;
        box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
    }

    .sternum-image {
        width: 100%;
        height: auto;
        display: block;
        border-radius: 10px;
    }

    .sternum-svg-overlay {
        position: absolute;
        top: 2rem;
        left: 2rem;
        width: calc(100% - 4rem);
        height: calc(100% - 4rem);
        pointer-events: none;
    }

    .interactive-area {
        cursor: pointer;
        transition: all 0.3s ease;
        pointer-events: all;
    }

    .interactive-area:hover {
        filter: brightness(1.1);
    }

    .interactive-area:focus {
        outline: 3px solid #000;
        outline-offset: 2px;
    }

    .hover-label {
        position: absolute;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
        background: rgba(0, 0, 0, 0.8);
        color: white;
        padding: 0.5rem 1rem;
        border-radius: 8px;
        font-size: 1.2rem;
        font-weight: bold;
        pointer-events: none;
        animation: fadeIn 0.2s ease;
    }

    @keyframes fadeIn {
        from {
            opacity: 0;
            transform: translate(-50%, -50%) scale(0.9);
        }
        to {
            opacity: 1;
            transform: translate(-50%, -50%) scale(1);
        }
    }

    .properties-panel {
        width: 400px;
        background: rgba(255, 255, 255, 0.95);
        backdrop-filter: blur(10px);
        border-radius: 20px;
        padding: 2rem;
        box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
        max-height: 90vh;
        overflow-y: auto;
        transform: translateX(100%);
        opacity: 0;
        transition: all 0.4s cubic-bezier(0.68, -0.55, 0.265, 1.55);
    }

    .properties-panel.visible {
        transform: translateX(0);
        opacity: 1;
    }

    .panel-header {
        display: flex;
        justify-content: space-between;
        align-items: center;
        margin-bottom: 1.5rem;
        padding-bottom: 1rem;
        border-bottom: 2px solid #667eea;
    }

    .panel-header h2 {
        margin: 0;
        color: #667eea;
        font-size: 1.8rem;
    }

    .close-btn {
        background: none;
        border: none;
        font-size: 1.5rem;
        cursor: pointer;
        color: #666;
        width: 32px;
        height: 32px;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        transition: all 0.2s ease;
    }

    .close-btn:hover {
        background: #f0f0f0;
        color: #333;
    }

    .panel-content {
        display: flex;
        flex-direction: column;
        gap: 1.5rem;
    }

    .property-section {
        background: #f8f9fa;
        padding: 1rem;
        border-radius: 12px;
        border-left: 4px solid #667eea;
    }

    .property-section.clinical {
        background: #e3f2fd;
        border-left-color: #2196f3;
    }

    .property-section.warning {
        background: #fff3e0;
        border-left-color: #ff9800;
    }

    .property-section h3 {
        margin: 0 0 0.5rem 0;
        color: #333;
        font-size: 1rem;
        font-weight: 600;
        text-transform: uppercase;
        letter-spacing: 0.5px;
    }

    .property-section p {
        margin: 0;
        color: #555;
        line-height: 1.6;
    }

    .property-section ul {
        margin: 0;
        padding-left: 1.5rem;
        color: #555;
    }

    .property-section li {
        margin: 0.3rem 0;
        line-height: 1.5;
    }

    /* Scrollbar personalizado */
    .properties-panel::-webkit-scrollbar {
        width: 8px;
    }

    .properties-panel::-webkit-scrollbar-track {
        background: rgba(0, 0, 0, 0.1);
        border-radius: 10px;
    }

    .properties-panel::-webkit-scrollbar-thumb {
        background: #667eea;
        border-radius: 10px;
    }

    .properties-panel::-webkit-scrollbar-thumb:hover {
        background: #764ba2;
    }

    /* Responsive */
    @media (max-width: 768px) {
        .interactive-container {
            flex-direction: column;
            padding: 1rem;
        }

        .properties-panel {
            width: 100%;
            max-height: 50vh;
        }

        .image-container {
            max-width: 300px;
        }
    }
</style>
