<script lang="ts">
    import { IS_SERVER } from "@scripts/constants";
    import { onMount, type Snippet } from "svelte";

    interface Props {
        children?: Snippet;
        windowsTab?: Snippet;
        linuxTab?: Snippet;
        macTab?: Snippet;
        browserTab?: Snippet;
    }

    const { windowsTab, linuxTab, macTab, browserTab }: Props = $props();

    const options = $derived([
        { label: "Windows", accent: "var(--accentBlue)", render: windowsTab },
        { label: "Linux", accent: "var(--accentGreen)", render: linuxTab },
        { label: "macOS", accent: "var(--accentYellow)", render: macTab },
        { label: "Browser", accent: "var(--accentOrange)", render: browserTab }
    ] as const);

    function normalizePlatform(value: string | null | undefined) {
        if (!value) return undefined;

        const lower = value.toLowerCase();
        if (lower === "mac") return "macOS";

        return options.find(o => o.label.toLowerCase() === lower)?.label;
    }

    const initialValue: string = IS_SERVER
        ? "Windows"
        : (() => {
              const hashOption = normalizePlatform(location.hash.slice(1));
              if (hashOption) return hashOption;

              const stored = normalizePlatform(localStorage.platform);
              if (stored) return stored;

              const platform = navigator.platform.toLowerCase();
              if (platform.includes("linux")) return "Linux";
              if (platform.includes("mac")) return "macOS";
              return "Windows";
          })();

    let selected = $state(initialValue);
    const tabs: Record<string, HTMLButtonElement> = {};

    onMount(() => {
        history.replaceState(history.state, "", "#" + selected.toLowerCase());
    });

    $effect(() => {
        localStorage.platform = selected;
    });

    function onNavigate() {
        const match = normalizePlatform(location.hash.slice(1));
        if (!match || match === selected) {
            return;
        }

        const focus = document.activeElement;
        if (focus === tabs[selected] || focus?.closest('[role="tabpanel"]')) {
            tabs[match].focus();
        }
        selected = match;
    }

    function selectPlatform(label: string) {
        if (selected === label) {
            return;
        }

        selected = label;
        history.pushState(null, "", "#" + label.toLowerCase());
    }

    function handleKey(event: KeyboardEvent, index: number) {
        if (event.altKey || event.ctrlKey || event.metaKey) {
            return;
        }

        const count = options.length;
        let next: number;
        switch (event.key) {
            case "ArrowLeft":
                next = (index + count - 1) % count;
                break;
            case "ArrowRight":
                next = (index + 1) % count;
                break;
            case "Home":
                next = 0;
                break;
            case "End":
                next = count - 1;
                break;
            default:
                return;
        }

        event.preventDefault();
        const { label } = options[next];
        selectPlatform(label);
        tabs[label].focus();
    }
</script>

<svelte:window onhashchange={onNavigate} />

<div class="platforms" role="tablist" aria-label="Platform">
    {#each options as { label, accent }, index}
        <button
            bind:this={tabs[label]}
            role="tab"
            id="tab-{label}"
            aria-controls="panel-{label}"
            aria-selected={selected === label}
            style:--platform-color={accent}
            onclick={() => selectPlatform(label)}
            onkeydown={event => handleKey(event, index)}
        >
            <svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
                {#if label === "Windows"}
                    <path
                        d="M2 4.5 10 3.4V11H2Zm9.5-1.3L22 1.7V11H11.5ZM2 12.5h8v8.1l-8-1.1Zm9.5 0H22v9.8l-10.5-1.5Z"
                    />
                {:else if label === "Linux"}
                    <path
                        fill-rule="evenodd"
                        d="M12 1C6 1 8 7 6 10c-1 2-3 4-2 7l-2 2c-1 2 3 2 5 3 2 1 3-1 5-1s3 2 5 1c2-1 6-1 5-3l-2-2c1-3-1-5-2-7-2-3 0-9-6-9ZM9 10l3 1.5 3-1.5c2 2 3 5 2 7-2-1-3 0-3 2h-4c0-2-1-3-3-2-1-2 0-5 2-7Zm.5-1.7L12 7l2.5 1.3L12 10ZM9 5.5a1 1.5 0 1 0 2 0 1 1.5 0 1 0-2 0Zm4 0a1 1.5 0 1 0 2 0 1 1.5 0 1 0-2 0Z"
                    />
                {:else if label === "macOS"}
                    <path
                        d="M12 6C12 3 14 1 17 1c0 3-2 5-5 5Zm9 11c-2 5-4 6-5.5 6-1 0-2-1-3.5-1s-2.5 1-3.5 1C6 23 3 17 3 12c0-4 3-6 5.5-6 1.5 0 2.5 1 3.5 1s2.5-1 4.5-1q3 0 4.5 2.5c-4 2-4 7 0 8.5Z"
                    />
                {:else}
                    <g fill="none" stroke="currentColor" stroke-width="1.8">
                        <circle cx="12" cy="12" r="10" />
                        <ellipse cx="12" cy="12" rx="4.25" ry="10" />
                        <path d="M2 12h20" />
                    </g>
                {/if}
            </svg>
            {label}
        </button>
    {/each}
</div>

{#each options as { label, accent, render }}
    <div
        role="tabpanel"
        id="panel-{label}"
        aria-labelledby="tab-{label}"
        hidden={selected !== label}
        style:--platform-color={accent}
    >
        <h2 class="visually-hidden">{label}</h2>
        {@render render!()}
    </div>
{/each}

<style>
    .platforms {
        display: grid;
        grid-template-columns: repeat(4, minmax(0, 1fr));
        border-bottom: 1px solid var(--fg0-muted2);
    }

    button,
    [role="tabpanel"] {
        --platform-accent: light-dark(color-mix(in srgb, var(--platform-color) 82%, black), var(--platform-color));
    }

    button {
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 0.625rem;
        padding: 1.125rem 0;
        border: none;
        background: none;
        color: inherit;
        font: inherit;
        font-weight: var(--fontWeightSemiBold);
        cursor: pointer;
        user-select: none;
    }

    button:hover,
    button[aria-selected="true"] {
        color: var(--platform-accent);
    }

    button[aria-selected="true"] {
        position: relative;
    }

    button[aria-selected="true"]::after {
        content: "";
        position: absolute;
        inset: auto 0 0;
        border-bottom: 3px solid currentColor;
    }

    button:focus-visible {
        outline: 2px solid var(--platform-accent);
        outline-offset: -4px;
    }

    svg {
        width: 1.5rem;
    }

    [role="tabpanel"] {
        padding-top: 1.75rem;
    }

    h2 {
        margin: 0;
    }

    @media (scripting: none) {
        .platforms {
            display: none;
        }

        [role="tabpanel"] {
            display: block;
            padding-top: 0.75rem;
        }

        [role="tabpanel"] + [role="tabpanel"] {
            margin-top: 2.5rem;
            border-top: 1px solid var(--fg0-muted);
            padding-top: 2rem;
        }

        h2 {
            position: static;
            width: auto;
            height: auto;
            clip-path: none;
            margin-bottom: 1.25rem;
            font-size: 1.75rem;
            line-height: 1.25;
            color: var(--platform-accent);
        }
    }

    @media (max-width: 40rem) {
        button {
            flex-direction: column;
            gap: 0.375rem;
            padding: 0.875rem 0;
            font-size: clamp(0.75rem, 3.5vw, 0.9375rem);
        }
    }
</style>
