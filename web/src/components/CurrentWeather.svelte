<script>
    import {
        Cloud, Sun, CloudRain, CloudLightning,
        CloudDrizzle, CloudSnow, CloudFog, CloudAlert,
        Droplet, Wind, Sunrise, Sunset, TriangleAlert
    } from "lucide-svelte";
    import { m } from '$lib/paraglide/messages.js'; // i18n
    import AirQuality from "./AirQuality.svelte";
    let alerts_int = $state(0);

    import {onMount} from "svelte";

    let desc =       $state("Loading...");
    let loc =        $state("Loading...");
    let humidity =   $state(0);
    let sunrise =    $state(0);
    let sunset =     $state(0);
    let temp =       $state(0.0);
    let temp_str =   $state('??');
    let wind =       $state(0.00);
    let icon =       $state("01d");
    let unit =       $state('fuck knows');
    let temp_cel =   $state(0.0);

    let bg_gradient = $state("")
    let lucide_icon = $state("")

    onMount(() => {
        fetch("http://localhost:4000/api/v1/weather/current/", { signal: AbortSignal.timeout(5000) })
            .then(response => response.json())
            .then(data => {
                // console.log(data);
                desc =     data.data.weather.description;
                loc =      data.data.location.name;
                humidity = data.data.weather.humidity;
                sunrise =  data.data.weather.sunrise;
                sunset =   data.data.weather.sunset;
                temp =     data.data.weather.temperature;
                unit =     data.data.format;
                wind =     data.data.weather.wind_speed;
                icon =     data.data.weather.icon;

                if (unit === 'imperial') {
                    temp_cel = temp - 32
                    temp_cel = temp_cel / 1.8
                    console.log(temp_cel)
                    //68f = 20c
                }

                // process weather data
                desc = desc[0].toUpperCase() + desc.slice(1); // uppercase first letter :3
                loc = loc[0].toUpperCase() + loc.slice(1);
                temp_str = Math.round(temp).toString() // :3c

                if (["01d", "01n", "02d", "02n"].includes(icon)) {
                    if (temp_cel >= 18) {
                        bg_gradient = "from-yellow-400 to-amber-600 bg-linear-150";
                        if (icon[2] === 'd') {lucide_icon = 'sun'} else {
                            lucide_icon = 'cloud'
                        }
                    }
                    else {
                        bg_gradient = "from-gray-400 to-gray-600 bg-linear-150";lucide_icon = 'cloud'
                    }
                }

                else if (["03d", "03n", "04d", "04n"].includes(icon)) {
                    if (temp_cel>=22) { // if temp_cel higher or == to 22, show sun
                        bg_gradient = "from-yellow-400 to-amber-600 bg-linear-150";lucide_icon='sun'
                    } else {
                        bg_gradient = "from-gray-400 to-gray-600 bg-linear-150";lucide_icon = 'cloud'
                    }
                }

                else if (["09d", "09n"].includes(icon)) {bg_gradient = "from-blue-400 to-gray-600 bg-linear-150";lucide_icon = 'rain'}

                else if (["10d", "10n"].includes(icon)) {bg_gradient = "from-blue-400 to-gray-400 bg-linear-150";lucide_icon = 'shower'}

                else if (["11d", "11n",].includes(icon)) {bg_gradient = "from-yellow-600 to-blue-200 to-blue-400 bg-linear-150";lucide_icon = 'thunder'}

                else if (["50d", "50n", "13d", "13n"].includes(icon)) {
                    bg_gradient = "from-gray-200 to-gray-500 bg-linear-160";
                    if (['50d', '50n'].includes(icon)) {lucide_icon = 'mist'} else {lucide_icon = 'snow'}
                }

                else {bg_gradient = "from-gray-400 to-gray-600 bg-linear-150";lucide_icon="cloud_err"}

            });

        // Secondly, get the amount of weather alerts
        fetch("http://localhost:4000/api/v1/weather/warnings/", { signal: AbortSignal.timeout(5000) })
            .then(response => response.json())
            .then(data => {
                alerts_int = data.warnings.length;
            });
    });

</script>


<section class="flex flex-col min-w-75 max-w-110 h-70 rounded-2xl grad p-4 font-sans {bg_gradient} text-white">

    <div class="flex flex-row gap-2 text-lg">
        <div class="flex flex-col">
            <div class="flex flex-row">
                {#if lucide_icon === "cloud"}
                    <Cloud size="30"/>
                {/if}
                {#if lucide_icon === "sun"}
                    <Sun size="30"/>
                {/if}
                {#if lucide_icon === "rain"}
                    <CloudDrizzle size="30"/>
                {/if}
                {#if lucide_icon === "shower"}
                    <CloudRain size="30"/>
                {/if}
                {#if lucide_icon === "thunder"}
                    <CloudLightning size="30"/>
                {/if}
                {#if lucide_icon === "mist"}
                    <CloudFog size="30"/>
                {/if}
                {#if lucide_icon === "snow"}
                    <CloudSnow size="30"/>
                {/if}
                {#if lucide_icon === "cloud_err"}
                    <CloudAlert size="30"/>
                {/if}
                <span class="italic text-gray-100 pl-2">{m.weather_current_weather_in()}</span>
            </div>
            <div class="flex flex-row gap-2">
                <span class="font-bold text-xl">{loc}</span>
                {#if alerts_int > 0}
                    <TriangleAlert class="animate-pulse bg-red-500 rounded-md p-1" size="30" />
                {/if}
            </div>

        </div>


    </div>

    <div class="flex flex-row gap-2 ">

        <span class="text-7xl animate-pulse font-semibold">{temp_str}°</span>

        <div class="flex flex-col">

            <span>{desc}</span>

            <div class="flex flex-row">
                <div class="flex flex-row">
                    <Droplet size="23"/>
                    <span>{humidity}%</span>
                </div>
                <div class="flex flex-row pl-2">
                    <Wind size="23"/>
                    <span class="pl-1">{wind}&nbsp;</span>
<!--                    <span>{m.weather_kmh_unit()}</span>-->
                </div>
            </div>
            <div class="text-gray-200">
                <span>Temp in {unit}</span>
            </div>
        </div>

    </div>

    <div class="flex flex-row p-2 pl-1 gap-3">
        <div class="flex flex-row">
            <Sunrise />
            <span>{(new Date(sunrise*1000).toTimeString().substring(0,5))}</span>
        </div>
        <div class="flex flex-row">
            <Sunset />
            <span>{(new Date(sunset*1000).toTimeString().substring(0,5))}</span>
        </div>


    </div>

    <!-- Embed other air quality component-->
    <AirQuality />
    <div class="flex flex-row gap-1 pt-1 pl-1">
        <span class="text-gray-300">{m.weather_last_updated()}</span>
        <span class="text-gray-300">{new Date().toLocaleTimeString([], { hour12: false }).toString().substring(0,5)}</span>
    </div>

</section>
