<script lang="ts">
    import { decodeHash, splitPluginName } from "@scripts/text";
    import type { PluginData } from "@scripts/types";
    import { onMount } from "svelte";

    import PluginFilter from "./PluginFilter.svelte";
    import PluginTags from "./PluginTags.svelte";

    let { plugins }: { plugins: PluginData[] } = $props();

    const platforms: Record<string, string[]> = {
        Desktop: ["desktop", "discordDesktop"],
        Vesktop: ["desktop", "web", "vesktop"],
        Web: ["web", "browser"]
    };

    const categories = $derived([...new Set(plugins.flatMap(plugin => plugin.tags))].sort());

    let searchInput: HTMLInputElement;
    let search = $state("");
    let category = $state("");
    let platform = $state("");
    let showFilters = $state(false);

    const filterCount = $derived([category, platform].filter(Boolean).length);

    function readSearch() {
        search = decodeHash(location.hash);
    }

    onMount(readSearch);

    function updateSearch(value: string) {
        search = value;
        const hash = value ? "#" + encodeURIComponent(value) : "";
        history.replaceState(history.state, "", location.pathname + location.search + hash);
    }

    function resetFilters() {
        updateSearch("");
        category = "";
        platform = "";
        searchInput.focus();
    }

    const query = $derived(search.trim().toLowerCase());
    const escapedQuery = $derived(query.replace(/[.*+?^${}()|[\]\\]/g, "\\$&"));
    const matches = $derived(new RegExp(`(${escapedQuery})`, "gi"));

    const filteredPlugins = $derived(
        plugins.filter(plugin => {
            if (category && !plugin.tags.includes(category)) {
                return false;
            }
            if (platform && plugin.target && !platforms[platform].includes(plugin.target)) {
                return false;
            }

            return (
                !query ||
                plugin.name.toLowerCase().includes(query) ||
                plugin.description.toLowerCase().includes(query) ||
                plugin.tags.some(tag => tag.toLowerCase().includes(query)) ||
                plugin.authors.some(author => author.name.toLowerCase().includes(query))
            );
        })
    );
</script>

<svelte:window onhashchange={readSearch} />

{#snippet highlight(text: string, wrapName = false)}
    {#each query ? text.split(matches) : [text] as part, index}
        {#if index % 2}
            <mark>{part}</mark>
        {:else if wrapName}
            {#each splitPluginName(part) as word}
                {word}<wbr />
            {/each}
        {:else}
            {part}
        {/if}
    {/each}
{/snippet}

<div class="filters" role="search" aria-label="Plugins">
    <label class="search">
        <svg viewBox="0 0 24 24" aria-hidden="true">
            <circle cx="10" cy="10" r="7" />
            <path d="m15 15 6 6" />
        </svg>
        <input
            bind:this={searchInput}
            type="search"
            placeholder="Search by Name, Author or Description..."
            aria-label="Search plugins by name, author, description or tag"
            value={search}
            oninput={event => updateSearch(event.currentTarget.value)}
        />
    </label>

    <button
        class="toggle"
        aria-expanded={showFilters}
        aria-controls="plugin-filters"
        aria-label={filterCount ? `Filter plugins, ${filterCount} active` : "Filter plugins"}
        onclick={() => (showFilters = !showFilters)}
    >
        <svg viewBox="0 0 24 24" aria-hidden="true">
            <path d="M3 7h3m5 0h10M3 17h10m5 0h3" />
            <circle cx="8.5" cy="7" r="2.5" />
            <circle cx="15.5" cy="17" r="2.5" />
        </svg>
        {#if filterCount}{filterCount}{/if}
    </button>

    <div id="plugin-filters" class="options" class:expanded={showFilters}>
        <div class="dropdown">
            <PluginFilter label="Category" placeholder="All categories" options={categories} bind:value={category} />
        </div>

        <div class="dropdown">
            <PluginFilter
                label="Platform"
                placeholder="All platforms"
                options={Object.keys(platforms)}
                bind:value={platform}
            />
        </div>
    </div>
</div>

<div class="results" class:visually-hidden={!query && !filterCount}>
    <span role="status">{filteredPlugins.length} of {plugins.length} plugins</span>
    {#if query || filterCount}
        <button onclick={resetFilters}>Clear filters</button>
    {/if}
</div>

<div class="plugins-grid">
    {#each filteredPlugins as plugin (plugin.name)}
        {@const authors = plugin.authors.map(author => author.name).join(", ")}
        <a href={`/plugins/${encodeURIComponent(plugin.name)}`}>
            <h2>{@render highlight(plugin.name, true)}</h2>
            <PluginTags tags={plugin.tags} {query} />
            <p>{@render highlight(plugin.description)}</p>
            <span class="author" title={authors}>by {@render highlight(authors)}</span>
        </a>
    {:else}
        <p class="empty">No plugins match your search.</p>
    {/each}
</div>

<style>
    p {
        margin: 0;
        line-height: 1.5;
    }

    .filters {
        display: flex;
        align-items: stretch;
        margin-block: 1.75rem 1.5rem;
        background: var(--bg0);
        border: 1px solid var(--fg0-muted2);
        border-radius: var(--border-md);
    }

    .search,
    .toggle {
        display: flex;
        align-items: center;
        gap: 0.75rem;
        padding-inline: 1rem;
    }

    .search {
        flex: 1;
        min-width: 0;
        color: var(--secondary-text);
    }

    button,
    input {
        padding: 0;
        border: 0;
        background: transparent;
        font: inherit;
        color: inherit;
        cursor: pointer;
    }

    input[type="search"] {
        width: 100%;
        min-width: 0;
        height: 3.25rem;
        color: var(--fg1);
        cursor: text;
        text-overflow: ellipsis;
        outline: none;
    }

    input::placeholder {
        color: var(--secondary-text);
    }

    .toggle {
        display: none;
    }

    svg {
        width: 1.125rem;
        flex: none;
        fill: none;
        stroke: currentColor;
        stroke-width: 2;
        stroke-linecap: round;
        stroke-linejoin: round;
    }

    .options {
        display: grid;
        grid-template-columns: repeat(2, minmax(12rem, 1fr));
        font-size: 0.9375rem;
    }

    .dropdown,
    .toggle {
        position: relative;
    }

    .dropdown::before,
    .toggle::before {
        content: "";
        position: absolute;
        inset: 25% auto 25% 0;
        border-left: 1px solid var(--fg0-muted2);
    }

    .toggle[aria-expanded="true"] {
        color: var(--accentBlue);
    }

    .filters:has(input[type="search"]:focus),
    :is(a, button):focus-visible {
        outline: 2px solid var(--accentBlue);
        outline-offset: 2px;
    }

    .results {
        display: flex;
        align-items: baseline;
        gap: 1rem;
        margin: -0.5rem 0 1rem;
        font-size: 0.875rem;
        color: var(--secondary-text);
    }

    .results button {
        color: var(--accentBlue);
        text-decoration: underline;
        text-underline-offset: 0.2em;
    }

    .plugins-grid {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(min(100%, 18.5rem), 1fr));
        gap: 1rem;
    }

    a {
        display: flex;
        flex-direction: column;
        gap: 0.625rem;
        padding: 1.25rem;
        border-radius: var(--border-md);
        background: var(--surface);
        color: var(--fg0);
        text-decoration: none;
        overflow-wrap: anywhere;
    }

    @media not (pointer: coarse) {
        a:hover {
            box-shadow: 0 4px 12px rgb(0 0 0 / 16%);
        }

        @media (prefers-reduced-motion: no-preference) {
            a {
                transition:
                    transform 150ms ease-out,
                    box-shadow 150ms ease-out;
            }

            a:hover {
                transform: translateY(-2px);
            }

            /* Keep the bottom edge clickable while the card lifts. */
            a:hover::after {
                content: "";
                position: absolute;
                inset: 100% 0 -2px;
            }
        }
    }

    h2 {
        color: var(--fg1);
        margin: 0;
        font-size: 1.1875rem;
        line-height: 1.3;
    }

    a p {
        font-size: 0.9375rem;
    }

    .author {
        margin-top: auto;
        padding-top: 0.25rem;
        color: var(--secondary-text);
        font-size: 0.875rem;
        overflow: hidden;
        text-overflow: ellipsis;
        white-space: nowrap;
    }

    .empty {
        grid-column: 1 / -1;
        text-align: center;
        padding-block: 3rem;
    }

    @media (max-width: 58rem) {
        .filters {
            flex-wrap: wrap;
        }

        .options {
            width: 100%;
            min-height: 3rem;
            border-top: 1px solid var(--fg0-muted2);
        }

        .dropdown:first-child::before {
            display: none;
        }
    }

    @media (max-width: 40rem) {
        .filters {
            margin-block: 1.25rem;
        }

        .toggle {
            display: flex;
        }

        .options {
            display: none;
        }

        .options.expanded {
            display: grid;
            grid-template-columns: 1fr;
            grid-auto-rows: 3rem;
        }

        .options > :not(:first-child) {
            border-top: 1px solid var(--fg0-muted2);
        }

        .options > *::before {
            display: none;
        }

        a {
            padding: 1rem;
        }
    }
</style>
