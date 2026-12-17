<script module lang="ts">
    export const enum CardKind {
        Warning = "var(--accentYellow)",
        Error = "var(--accentRed)",
        Success = "var(--accentGreen)",
        Info = "var(--accentBlue)",
        Blank = "var(--grey2)"
    }
</script>

<script lang="ts">
    export let kind: CardKind;
</script>

<div style:--accent={kind}>
    <slot />
</div>

<style>
    div {
        border-left: 3px solid var(--accent);
        border-radius: var(--border-xs);
        padding: 0.75rem 1rem;
        background-color: color-mix(in srgb, var(--accent) 10%, transparent);
    }
</style>
