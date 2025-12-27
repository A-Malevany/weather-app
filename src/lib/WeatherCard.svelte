<script lang="ts">
    export let city: string;

    let temperature: number | null = null;
    let description: string = '';
    let icon: string = '';
    let loading = true;
    let error: string = '';

    const API_KEY = '639bdce43078c713fdb8ef6db670caa3';

    async function fetchWeather() {
        loading = true;
        try {
            const res = await fetch(
                `https://api.openweathermap.org/data/2.5/weather?q=${city}&units=metric&appid=${API_KEY}`
            );

            if (!res.ok) {
                throw new Error(`Error fetching weather: ${res.statusText}`);
            }

            const data = await res.json();
            temperature = Math.round(data.main.temp);
            description = data.weather[0].description;
            icon = `https://openweathermap.org/img/wn/${data.weather[0].icon}@2x.png`;
            error = '';
        } catch (err) {
            console.error(err);
            error = 'Failed to fetch weather. Please check city name or API key.';
            temperature = null;
            description = 'Error fetching weather';
            icon = '';
        } finally {
            loading = false;
        }
    }
    fetchWeather();

    $: if (city) fetchWeather();
</script>

<div class="weather-card">
    {#if loading}
        <p>Loading...</p>
    {:else if error}
        <p>{error}</p>
    {:else}
        <h2>{city}</h2>
        <img src={icon} alt={description}>
        <p>{temperature}°C — {description}</p>
    {/if}
</div>

<style>
    .weather-card {
        flex: 1 1 auto;
        border: 1px solid #ccc;
        padding: 16px;
        border-radius: 8px;
        width: 200px;
        text-align: center;
    }

    .weather-card img {
        width: 80px;
        height: 80px;
        margin-bottom: 8px;
    }
</style>