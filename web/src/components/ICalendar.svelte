<script>
    import {onMount} from "svelte";
    import {m} from "$lib/paraglide/messages.js"
    import {CalendarFold} from "lucide-svelte";

    let events = $state([
        {
            "desc": "",
            "duration": "",
            "end": "",
            "hasEnded": false,
            "location": "",
            "start": "",
            "title": "Loading your calendar...",
        }
    ]);
    let message = $state();
    let d = new Date();

    onMount(() => {
        fetch("http://localhost:4000/api/v1/ical/", { signal: AbortSignal.timeout(8000) })
            .then(response => response.json())
            .then(data => {

                events = data.next_events;
                // console.log(events);
                message = data.error;

            })
    });

    function Coie (hasEnded) {
        if (hasEnded) {
            return "line-through"
        }
    }

</script>

<section class="h-fit w-100 max-w-127 rounded-md bg-gradient-to-tr from-blue-800 to-blue-300">

    <div class="pt-2 px-3 pb-1 flex flex-row text-white font-bold text-lg">
        <CalendarFold size="25" />
<!--        <span class="pl-1 underline">{m.ical_today()}, {d.getDate()} {d.toLocaleString(getLocale(), { month: 'long' })} {d.getFullYear()}</span>-->
        <span class="pl-1 underline w-70">{m.ical_today()}</span>
        <span class="pl-1 text-xs text-right tracking-tighter animate-pulse">Try to be ready 10 minutes BEFORE leaving!</span>

    </div>

    <div class="flex flex-col rounded-lg pl-2 pb-4 pt-1 pr-2 text-white">
        <div class="flex flex-col max-w-160">

            {#each events as e}
                <div class="{Coie(e.hasEnded)} pb-1">

                    {#if e.start !== "" && e.end !== ""}
                        <!--Normal event-->
                        <div class="flex flex-col bg-gradient-from-tr from-blue-800 to-blue-300 rounded-md pb-1">
                            <div class="flex flex-row justify-between pr-2">
                                <span class="w-67 truncate font-semibold pl-2">{e.title}</span>
                                <span>{e.start} - {e.end}</span>
                            </div>

                            {#if e.desc.length > 0}
                                <div class="flex flex-row w-94 font-thin pl-2 gap-1">
                                    <span>{m.ical_desc()}:</span>
                                    <span class="line-clamp-2">{e.desc}</span>
                                </div>
                            {/if}

                            {#if e.location.length > 0}
                                {#if e.start !== "" && e.end !== ""}
                                    <div class="flex flex-row font-thin tracking-tighter pl-2 gap-1">
                                        <span>{m.ical_location()}:</span>
                                        <span class="line-clamp-2">{e.location}</span>
                                    </div>
                                {/if}
                            {/if}
                        </div>

                    {:else }
                        <!--All-day event-->

                        <div class="flex flex-col bg-gradient-from-tr from-blue-800 to-blue-300 rounded-md pb-1">
                            <div class="flex flex-row justify-between pr-2">
                                <span class="w-67 truncate font-semibold pl-2">{e.title}</span>
                                {#if e.title !== "Loading your calendar..."}
                                    <span>All day</span>
                                {/if}
                            </div>

                            {#if e.desc.length > 0}
                                <div class="flex flex-row w-94 font-thin pl-2 gap-1">
                                    <span>{m.ical_desc()}:</span>
                                    <span class="line-clamp-2">{e.desc}</span>
                                </div>
                            {/if}

                            {#if e.location.length > 0}
                                {#if e.start !== "" && e.end !== ""}
                                    <div class="flex flex-row w-70 truncate font-thin tracking-tighter pl-2 gap-1">
                                        <span>{m.ical_location()}:</span>
                                        <span class="line-clamp-2">{e.location}</span>
                                    </div>
                                {/if}
                            {/if}
                        </div>

                    {/if}
                </div>
            {/each}

        </div>
    </div>

</section>