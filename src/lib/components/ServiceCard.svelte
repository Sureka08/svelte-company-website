<script lang="ts">
	let {
		icon,
		title,
		description
	}: {
		icon: string;
		title: string;
		description: string;
	} = $props();
</script>

<article
	class="rounded-2xl border border-slate-200 bg-white p-7 shadow-sm transition duration-300 hover:-translate-y-2 hover:shadow-xl"
>
	<div class="mb-5 flex h-14 w-14 items-center justify-center rounded-xl bg-blue-100 text-3xl">
		{icon}
	</div>

	<h3 class="mb-3 text-xl font-bold text-slate-900">{title}</h3>

	<p class="leading-7 text-slate-600">{description}</p>
</article>
