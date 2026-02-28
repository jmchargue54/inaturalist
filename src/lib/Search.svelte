<script>
    import ItemList from './ItemList.svelte';

    const API_URL = import.meta.env.VITE_API_URL;

    let query = '';
    let places = [];
    let selectedPlace = null;

    async function searchPlaces() {
        if (!query.trim()) return;
        const response = await fetch(`${API_URL}places/autocomplete?q=${encodeURIComponent(query)}`);
        const data = await response.json();
        places = data.results;
    }

    function selectPlace(place) {
        selectedPlace = place;
        places = []; // hide dropdown
        query = place.display_name;
    }
</script>

<div>
    <input
        type="text"
        placeholder="Search for a place"
        bind:value={query}
        on:input={searchPlaces}
    />

    {#if places.length > 0}
        <ul class="dropdown">
            {#each places as place}
                <button on:click={() => selectPlace(place)}>
                    {place.display_name}
                </button>
            {/each}
        </ul>
    {/if}

    {#if selectedPlace}
        <p>Showing observations in: <strong>{selectedPlace.display_name}</strong></p>
        <ItemList placeId={selectedPlace.id} />
    {/if}
</div>

<style>
    .dropdown {
        list-style: none;
        padding: 0;
        margin: 0;
        border: 1px solid #ccc;
        border-radius: 4px;
        max-width: 400px;
    }
    button {
        display: block;
        width: 100%;
        padding: 0.5rem;
        text-align: left;
        background: none;
        border: none;
        border-bottom: 1px solid #eee;
        cursor: pointer;
    }
    button:hover {
        background: #f0f0f0;
    }
</style>