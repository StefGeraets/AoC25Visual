<script lang="ts">
	const slugs = new Array(12);

	const modules = import.meta.glob('../routes/days/*/**.svelte');

	const allRoutes = Object.keys(modules).map((r) => r.split('/').at(2));
	console.log(allRoutes);
</script>

<section class="m-4">
	<div class="grid grid-cols-4 gap-4">
		{#each slugs as _, i}
			<a
				href="/days/{i + 1}"
				class="bg-zinc-900 ring ring-zinc-700/50 rounded-xl p-4"
				class:opacity-50={!allRoutes.includes(`${i + 1}`)}
				class:pointer-events-none={!allRoutes.includes(`${i + 1}`)}
				class:cursor-none={!allRoutes.includes(`${i + 1}`)}
			>
				<div>Advent of Code</div>
				<span>Day {i + 1}</span>
			</a>
		{/each}
	</div>
</section>
