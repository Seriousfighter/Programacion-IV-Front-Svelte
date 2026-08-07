<script lang="ts">
	import './layout.css';
	import favicon from '$lib/assets/favicon.svg';
    import { page } from '$app/state';

	let { children } = $props();
</script>

<svelte:head><link rel="icon" href={favicon} /></svelte:head>

<div class="app-shell">
	<nav class="top-nav">
		<a href="/" class:active={page.url.pathname === '/'}>Home</a>
		<a href="/users" class:active={page.url.pathname.startsWith('/users')}>Users</a>
	</nav>

	<main class="app-content">
		{@render children()}
	</main>
</div>
