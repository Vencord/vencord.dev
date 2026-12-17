<script lang="ts">
    interface Props {
        tags: string[];
        query?: string;
        linked?: boolean;
    }

    let { tags, query = "", linked = false }: Props = $props();
</script>

{#if tags.length}
    <ul aria-label="Tags">
        {#each tags as tag}
            <li>
                {#if linked}
                    <a href={`/plugins#${encodeURIComponent(tag)}`}>{tag}</a>
                {:else}
                    <span class:match={query && tag.toLowerCase().includes(query)}>{tag}</span>
                {/if}
            </li>
        {/each}
    </ul>
{/if}

<style>
    ul {
        display: flex;
        flex-wrap: wrap;
        gap: 0.375rem;
        margin: 0;
        padding: 0;
        list-style: none;
    }

    a,
    span {
        display: block;
        background: color-mix(in srgb, var(--fg0) 10%, transparent);
        color: var(--fg0);
        border-radius: 1rem;
        padding: 0.125rem 0.625rem;
        font-size: 0.8125rem;
        line-height: 1.25rem;
    }

    a {
        text-decoration: none;
    }

    a:is(:hover, :focus-visible) {
        color: var(--bg0);
        background: var(--accentBlue);
    }

    .match {
        background: var(--accentPurple);
        color: var(--bg0);
    }
</style>
