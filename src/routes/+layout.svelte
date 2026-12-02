<script>
	import favicon from '#lib/assets/favicon.svg';

	/** @type {{children: import('svelte').Snippet}} */
	let { children } = $props();
</script>
<main>{@render children()}</main>

<style>
	:global(:root) {
		--bg: #f4f5f9; --surface: #fff; --border: #e3e5ee; --text: #1c1e2b;
		--muted: #7a7f95; --accent: #6366f1; --danger: #ef4444; --radius: 12px;
		color-scheme: light dark;
	}
	@media (prefers-color-scheme: dark) {
		:global(:root) { --bg: #12131a; --surface: #1c1e2b; --border: #2b2e40; --text: #eceef7; --muted: #8b90a8; }
	}
	:global(body) {
		margin: 0; min-height: 100vh; background: var(--bg); color: var(--text);
		font-family: system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif;
	}
	:global(input[type='text']), :global(form input) {
		font: inherit; color: inherit; padding: 0.75rem 1rem;
		background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius);
	}
	:global(input:focus-visible), :global(button:focus-visible) {
		outline: 2px solid var(--accent); outline-offset: 2px;
	}
	:global(input[type='checkbox']) { width: 1.2rem; height: 1.2rem; accent-color: var(--accent); cursor: pointer; }
	main { max-width: 560px; margin: 0 auto; padding: 3rem 1rem; }
</style>