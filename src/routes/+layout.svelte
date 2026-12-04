<script lang="ts">
	import './layout.css';
	import { page } from '$app/state';
	import { browser, dev } from '$app/environment';
	import BottomNav from '$lib/components/BottomNav.svelte';
	import PeekingKitten from '$lib/components/PeekingKitten.svelte';
	import { syncThemeColor } from '$lib/utils/theme';

	let { children } = $props();

	const showChrome = $derived(!!page.data.user);
	// The assistant is a full-height chat: it owns the space between header and nav and manages its own
	// scrolling, so main becomes a flex column and drops the usual bottom-nav padding.
	const isAssistant = $derived(page.url.pathname === '/assistant');

	// app.html applies the saved theme before paint; once styles are live, point the browser
	// chrome colour at that theme's background too.
	$effect(() => syncThemeColor());

	if (browser && !dev && 'serviceWorker' in navigator) {
		navigator.serviceWorker.register('/service-worker.js');
	}
</script>

<svelte:head>
	<link rel="icon" href="/icons/favicon-32.png" sizes="32x32" />
	<link rel="icon" href="/icons/icon-192.png" sizes="192x192" />
</svelte:head>

<!-- Phone: column with the nav pinned to the bottom. Wide (unfolded foldable, tablet, desktop): row
     with the nav as a rail on the right — see the `wide` variant in layout.css. -->
<div class={`flex flex-col wide:flex-row ${isAssistant ? 'h-dvh' : 'min-h-dvh'}`}>
	<main
		class={`flex-1 min-h-0 min-w-0 ${isAssistant ? 'flex flex-col' : showChrome ? 'pb-24 wide:pb-8' : ''}`}
	>
		{@render children()}
	</main>
	{#if showChrome}
		<BottomNav />
		<PeekingKitten />
	{/if}
</div>
