<script>
    const API_URL = import.meta.env.VITE_API_URL;
    const API_TOKEN = import.meta.env.VITE_API_TOKEN;

    let { placeId } = $props();

    let items = $state([]);

    async function fetchObservations() {
        if (!placeId) return;
        try {
            const response = await fetch(`${API_URL}observations?place_id=${placeId}&photos=true&per_page=20`, {
                headers: { 'Authorization': API_TOKEN }
            });
            if (!response.ok) throw new Error(`HTTP error! status: ${response.status}`);
            const data = await response.json();
            items = data.results.map(obs => ({
                name: obs.taxon?.preferred_common_name || obs.taxon?.name || 'Unknown',
                image: obs.photos?.[0]?.url?.replace('square', 'medium') ?? null
            }));
        } catch (err) {
            console.error('Error fetching observations:', err);
        } 
    }

    $effect(() => {
        fetchObservations(); 
    });
</script>


<div class="grid">
    {#each items as item}
        <div class="card">
            {#if item.image}
                <img src={item.image} alt="image of {item.name}">
            {/if}
            <p>{item.name}</p>
        </div>
    {/each}
</div>

<style>
    .grid {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
        gap: 1rem;
        margin-top: 1rem;
    }
    .card {
        border: 1px solid #ddd;
        border-radius: 8px;
        overflow: hidden;
        text-align: center;
    }
    img {
        width: 100%;
        height: 140px;
        object-fit: cover;
    }
</style>