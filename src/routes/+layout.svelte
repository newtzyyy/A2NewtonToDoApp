<script>
	import favicon from '#lib/assets/pwa-512x512.png';
	import { onMount } from 'svelte';

	/** @type {{children: import('svelte').Snippet}} */
	let { children } = $props();

	onMount(() => {
		if (!('serviceWorker' in navigator)) return;

		navigator.serviceWorker.register('/service-worker.js').catch((error) => {
			console.error('Failed to register the service worker', error);
		});
	});
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<link rel="manifest" href="/manifest.json" />
	<title>Todos</title>
</svelte:head>

<main>
	{@render children()}
</main>

<style>
	:global(:root) {
		--bg: #f4f5f9;
		--surface: #ffffff;
		--border: #e3e5ee;
		--text: #1c1e2b;
		--muted: #7a7f95;
		--accent: #6366f1;
	}
	:global(body) {
		margin: 0;
		background: var(--bg);
		color: var(--text);
		font-family: system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif;
	}
	main {
		max-width: 520px;
		margin: 0 auto;
		padding: 3rem 1rem;
	}
</style>