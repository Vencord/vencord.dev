<script lang="ts">
    export let code: string;

    let status: "copied" | "failed" | undefined;
    let codeElement: HTMLElement;

    async function copyCode() {
        try {
            await navigator.clipboard.writeText(code);
            status = "copied";
        } catch {
            window.getSelection()?.selectAllChildren(codeElement);
            status = "failed";
        }

        setTimeout(() => {
            status = undefined;
        }, 2000);
    }
</script>

<div>
    <pre><code bind:this={codeElement}>{code}</code></pre>

    <button on:click={copyCode} aria-label="Copy to clipboard">
        <svg height="24" viewBox="0 -960 960 960" width="24" aria-hidden="true">
            {#if status !== "copied"}
                <title>Copy to Clipboard</title>
                <path
                    fill="currentColor"
                    d="M360-240q-33 0-56.5-23.5T280-320v-480q0-33 23.5-56.5T360-880h360q33 0 56.5 23.5T800-800v480q0 33-23.5 56.5T720-240H360Zm0-80h360v-480H360v480ZM200-80q-33 0-56.5-23.5T120-160v-560h80v560h440v80H200Zm160-240v-480 480Z"
                />
            {:else}
                <title>Code copied!</title>
                <path fill="currentColor" d="M382-240 154-468l57-57 171 171 367-367 57 57-424 424Z" />
            {/if}
        </svg>
    </button>
    <span role="status" class="visually-hidden">
        {#if status === "copied"}
            Code copied to clipboard.
        {:else if status === "failed"}
            Copy failed. Code selected for manual copying.
        {/if}
    </span>
</div>

<style>
    div {
        display: flex;
        align-items: center;
        gap: 0.5rem;
        margin-top: 0.75rem;
        padding: 0.5rem 0.5rem 0.5rem 1rem;
        border: 1px solid var(--fg0-muted2);
        border-radius: var(--border-sm);
        background: var(--bg0);
        color: var(--fg1);
    }

    pre {
        margin: 0;
        overflow-wrap: anywhere;
        white-space: pre-wrap;
        font-size: 0.9375rem;
    }

    button {
        display: flex;
        border: none;
        border-radius: var(--border-xs);
        background: none;
        margin-left: auto;
        padding: 0.5rem;
        cursor: pointer;
        color: var(--accentBlue);
    }

    button:is(:hover, :focus-visible) {
        background: var(--bgVisualBlue);
    }

    @media (scripting: none) {
        button {
            display: none;
        }
    }
</style>
