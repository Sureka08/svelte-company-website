<script lang="ts">
	import ServiceCard from '$lib/components/ServiceCard.svelte';
	import { resolve } from '$app/paths';

	let projectCount = $state(0);

	const services = [
		{
			icon: '💻',
			title: 'Web Development',
			description:
				'Responsive and user-friendly websites designed to work smoothly across every device.'
		},
		{
			icon: '🎨',
			title: 'UI/UX Design',
			description:
				'Clean and modern interfaces focused on delivering a simple and enjoyable user experience.'
		},
		{
			icon: '📱',
			title: 'Mobile Solutions',
			description:
				'Modern mobile-first solutions that help businesses connect with customers anywhere.'
		},
		{
			icon: '🚀',
			title: 'Digital Growth',
			description:
				'Practical digital strategies created to increase your reach and grow your online presence.'
		}
	];
</script>

<svelte:head>
	<title>SukaTech | Home</title>
	<meta
		name="description"
		content="SukaTech creates modern websites and digital solutions for growing businesses."
	/>
</svelte:head>

<section
	class="relative overflow-hidden bg-gradient-to-br from-blue-200 via-blue-600 to-cyan-200 text-white"
>
	<div class="absolute inset-0 bg-black/10"></div>

	<div
		class="relative mx-auto grid min-h-[680px] max-w-7xl items-center gap-12 px-4 py-24 sm:px-6 lg:grid-cols-2 lg:px-8"
	>
		<div>
			<span
				class="mb-6 inline-block rounded-full border border-white/30 bg-white/10 px-4 py-2 text-sm font-medium"
			>
				Building better digital experiences
			</span>

			<h1 class="max-w-2xl text-4xl leading-tight font-bold sm:text-5xl lg:text-6xl">
				We bring your digital ideas to life.
			</h1>

			<p class="mt-6 max-w-xl text-lg leading-8 text-blue-50">
				We create beautiful, responsive and powerful digital solutions that help modern businesses
				achieve their goals.
			</p>

			<div class="mt-9 flex flex-col gap-4 sm:flex-row">
				<a
					href={resolve('/contact')}
					class="rounded-xl bg-white px-7 py-3.5 text-center font-semibold text-blue-600 shadow-lg transition hover:bg-blue-50"
				>
					Start a Project
				</a>

				<a
					href="#services"
					class="rounded-xl border border-white/40 px-7 py-3.5 text-center font-semibold transition hover:bg-white/10"
				>
					Explore Services
				</a>
			</div>
		</div>

		<div class="rounded-3xl bg-white/10 backdrop-blur-md p-6 shadow-2xl">
    <img
        src="/images/hero-dashboard.png"
        alt="Dashboard"
        class="w-full max-w-lg object-contain"
    />
</div>
	</div>
</section>

<section id="services" class="py-20 sm:py-24">
	<div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
		<div class="mx-auto mb-14 max-w-2xl text-center">
			<p class="font-semibold text-blue-600">OUR SERVICES</p>

			<h2 class="mt-3 text-3xl font-bold text-slate-900 sm:text-4xl">
				Everything you need to grow online
			</h2>

			<p class="mt-5 leading-7 text-slate-600">
				From design to development, we provide modern digital services for businesses of all sizes.
			</p>
		</div>

		<div class="grid gap-7 sm:grid-cols-2 lg:grid-cols-4">
			{#each services as service (service.title)}
				<ServiceCard icon={service.icon} title={service.title} description={service.description} />
			{/each}
		</div>
	</div>
</section>

<section class="bg-blue-600 py-16 text-white">
	<div
		class="mx-auto flex max-w-7xl flex-col items-center justify-between gap-8 px-4 text-center sm:px-6 md:flex-row md:text-left lg:px-8"
	>
		<div>
			<h2 class="text-3xl font-bold">Ready to start your next project?</h2>
			<p class="mt-3 text-blue-100">Let us create something amazing together.</p>
		</div>

		<a
			href={resolve('/contact')}
			class="rounded-xl bg-white px-7 py-3.5 font-semibold text-blue-600 transition hover:bg-blue-50"
		>
			Contact Us
		</a>
	</div>
</section>
