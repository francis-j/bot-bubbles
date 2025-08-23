<script lang="ts">
	import ChatInput from './ChatInput.svelte';
	import Conversations from './Conversations.svelte';
</script>

<svelte:head>
	<title>Home</title>
	<meta name="description" content="Svelte demo app" />
</svelte:head>

<section>
    <ChatInput chatState="NotStarted" />
</section>

<aside>
    <Conversations />
</aside>

<style>
	section {
		display: flex;
		flex-direction: column;
		justify-content: center;
		align-items: center;
		flex: 0.6;
	}
</style>
