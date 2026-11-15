<script lang="ts">
	import '../app.css';
	import Header from '#lib/Header.svelte';
	import type { LayoutProps } from './$types';

	let { children }: LayoutProps = $props();
</script>

<svelte:head>
	<title>Daniel Kerrigan</title>
</svelte:head>

<div id="content">
	<header>
		<Header />
	</header>

	<main>
		{@render children()}
	</main>
</div>

<style>
	header {
		margin-top: 2rem;
	}

	main {
		max-width: 35rem;
		margin-top: 2rem;
		margin-bottom: 2rem;
	}
</style>
