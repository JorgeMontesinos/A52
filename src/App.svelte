<script>
    import InteractiveImageMap from "./components/InteractiveImageMap.svelte";
</script>

<main>
    <div class="header">
        <h1>Anatomía Interactiva del Esternón</h1>
        <p>
            Haz clic en las diferentes áreas del esternón para ver sus
            propiedades
        </p>
    </div>

    <InteractiveImageMap />
</main>

<style>
    :global(body) {
        margin: 0;
        padding: 0;
    }

    main {
        min-height: 100vh;
    }

    .header {
        position: absolute;
        top: 2rem;
        left: 50%;
        transform: translateX(-50%);
        text-align: center;
        z-index: 10;
        color: white;
        text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
    }

    .header h1 {
        margin: 0;
        font-size: 2.5rem;
        font-weight: 700;
    }

    .header p {
        margin: 0.5rem 0 0 0;
        font-size: 1.1rem;
        opacity: 0.9;
    }
</style>
