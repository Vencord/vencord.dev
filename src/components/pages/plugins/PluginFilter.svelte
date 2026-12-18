<script lang="ts">
    import { tick } from "svelte";

    interface Props {
        label: string;
        placeholder: string;
        options: string[];
        value: string;
    }

    let { label, placeholder, options, value = $bindable() }: Props = $props();

    const id = $props.id();
    const choices = $derived(["", ...options]);
    let list: HTMLDivElement;
    let trigger: HTMLButtonElement;
    let open = $state(false);
    let highlighted = $state(0);

    async function highlight(index: number) {
        highlighted = index;
        await tick();
        list.children[index].scrollIntoView({ block: "nearest" });
    }

    function toggle() {
        open = !open;
        if (open) {
            trigger.focus();
            highlight(choices.indexOf(value));
        }
    }

    function choose(option: string) {
        value = option;
        open = false;
    }

    function handleKey(event: KeyboardEvent) {
        const { key } = event;
        if (key === "Escape") {
            open = false;
            return;
        }

        if (key === "Enter" || key === " ") {
            if (open) {
                event.preventDefault();
                choose(choices[highlighted]);
            }
            return;
        }

        const last = choices.length - 1;
        if (key === "ArrowDown" || key === "ArrowUp") {
            if (!open) {
                toggle();
            } else {
                const next = highlighted + (key === "ArrowDown" ? 1 : -1);
                highlight(Math.max(0, Math.min(next, last)));
            }
        } else if (key === "Home" || key === "End") {
            open = true;
            highlight(key === "Home" ? 0 : last);
        } else if (key.length === 1 && !event.ctrlKey && !event.metaKey && !event.altKey) {
            const index = choices.findIndex(option => option.toLowerCase().startsWith(key.toLowerCase()));
            if (index !== -1) {
                open = true;
                highlight(index);
            }
        } else {
            return;
        }

        event.preventDefault();
    }
</script>

<button
    bind:this={trigger}
    class="trigger"
    class:active={value}
    role="combobox"
    aria-label={label}
    aria-expanded={open}
    aria-controls={id}
    aria-activedescendant={open ? `${id}-${highlighted}` : undefined}
    onclick={toggle}
    onkeydown={handleKey}
    onblur={() => (open = false)}
>
    {value || placeholder}
</button>
<div
    bind:this={list}
    {id}
    hidden={!open}
    role="listbox"
    tabindex="-1"
    aria-label={label}
    onmousedown={event => event.preventDefault()}
>
    {#each choices as choice, index}
        <button
            id={`${id}-${index}`}
            role="option"
            aria-selected={value === choice}
            tabindex="-1"
            class:highlighted={index === highlighted}
            onpointermove={() => (highlighted = index)}
            onclick={() => choose(choice)}
        >
            {choice || placeholder}
        </button>
    {/each}
</div>

<style>
    button {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 0.75rem;
        width: 100%;
        border: none;
        color: inherit;
        font: inherit;
        background: none;
        cursor: pointer;
    }

    .trigger {
        height: 100%;
        padding: 0 1.25rem 0 1rem;
    }

    .trigger:is(:hover, .active, [aria-expanded="true"]) {
        color: var(--accentBlue);
    }

    .trigger:focus-visible {
        outline-offset: -3px;
        border-radius: var(--border-sm);
    }

    .trigger::after {
        content: "";
        width: 0.4rem;
        height: 0.4rem;
        border: solid currentColor;
        border-width: 0 2px 2px 0;
        transform: translateY(-20%) rotate(45deg);
    }

    .trigger[aria-expanded="true"]::after {
        transform: translateY(20%) rotate(225deg);
    }

    [role="listbox"] {
        position: absolute;
        z-index: 1;
        inset: calc(100% + 0.375rem) 0 auto;
        max-height: min(21rem, 45dvh);
        overflow-y: auto;
        overscroll-behavior: contain;
        scrollbar-width: thin;
        padding: 0.375rem;
        background: var(--bg0);
        color: var(--fg0);
        border: 1px solid var(--fg0-muted2);
        border-radius: var(--border-md);
        box-shadow: 0 6px 20px rgb(0 0 0 / 18%);
    }

    [role="option"] {
        padding: 0.625rem 0.75rem;
        border-radius: var(--border-sm);
    }

    .highlighted {
        background: var(--bg3);
        outline: 2px solid var(--accentBlue);
        outline-offset: -2px;
    }

    [aria-selected="true"] {
        color: var(--accentBlue);
        font-weight: var(--fontWeightSemiBold);
    }

    [aria-selected="true"]::after {
        content: "";
        width: 0.375rem;
        height: 0.6875rem;
        border: solid currentColor;
        border-width: 0 2px 2px 0;
        transform: translateY(-10%) rotate(45deg);
    }
</style>
