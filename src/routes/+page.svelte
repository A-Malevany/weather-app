<script lang="ts">
    import WeatherCard from "$lib/WeatherCard.svelte";
    import WeatherInput from "$lib/WeatherInput.svelte";

    const popularCities = ['Moscow', 'New York', 'London', 'Tokyo', 'Paris'];
</script>

<main>
    <h1>Weather Forecast</h1>

    <h2>Popular Cities</h2>
    <div class="cities-grid">
        {#each popularCities as city}
            <WeatherCard city={city} />
        {/each}
    </div>

    <h2>Search City</h2>
    <WeatherInput />
</main>

<style>
    .cities-grid {
        display: flex;
        flex-wrap: wrap;
        gap: 16px;
    }
</style>