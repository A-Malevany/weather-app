<script lang="ts">
    import WeatherCard from "./WeatherCard.svelte";

    let cityInput = '';
    let city: string = '';
</script>

<div class="weather-input">
    <input 
        type="text" 
        bind:value={cityInput} 
        placeholder="Enter city"
        on:keydown={(e) => e.key === 'Enter' && (city = cityInput.trim())}
    />
    <button on:click={() => city = cityInput.trim()}>Get Weather</button>
</div>

{#if city}
    <WeatherCard {city} />
{/if}

<style>
    .weather-input {
        margin-bottom: 16px;
        display: flex;
        gap: 8px;
    }

    .weather-input input {
        flex: 1;
        padding: 6px 8px;
        border-radius: 4px;
        border: 1px solid #ccc;
    }

    .weather-input button {
        padding: 6px 12px;
        border-radius: 4px;
        border: none;
        background-color: #007bff;
        color: white;
        cursor: pointer;
    }

    .weather-input button:hover {
        background-color: #0056b3;
    }
</style>