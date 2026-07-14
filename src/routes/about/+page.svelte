<script lang="ts">
	const values = [
		{
			icon: '💡',
			title: 'Innovation',
			description: 'We explore modern ideas and technologies to create better solutions.'
		},
		{
			icon: '🤝',
			title: 'Teamwork',
			description: 'We believe strong collaboration leads to successful results.'
		},
		{
			icon: '⭐',
			title: 'Quality',
			description: 'We focus on clean, dependable and high-quality work.'
		}
	];

	const team = [
		{
			name: 'Sureka Appuththurai',
			role: 'Founder & Developer',
			initials: 'SA'
		},
		{
			name: 'Jalany Kaneswaran',
			role: 'UI/UX Designer',
			initials: 'JK'
		},
		{
			name: 'Vaishnavi Sutharsan',
			role: 'Project Manager',
			initials: 'VS'
		}
	];
</script>

<svelte:head>
	<title>SukaTech | About</title>
	<meta name="description" content="Learn more about SukaTech, our mission, vision and team." />
</svelte:head>

<section class="bg-gradient-to-r from-blue-700 to-cyan-500 py-24 text-white">
	<div class="mx-auto max-w-4xl px-4 text-center sm:px-6">
		<p class="font-semibold tracking-wider text-blue-100 uppercase">About Us</p>

		<h1 class="mt-4 text-4xl font-bold sm:text-5xl">
			We create digital experiences that make a difference.
		</h1>

		<p class="mx-auto mt-6 max-w-2xl text-lg leading-8 text-blue-50">
			SukaTech is a creative digital team focused on developing modern and reliable solutions for
			businesses.
		</p>
	</div>
</section>

<section class="py-20 sm:py-24">
	<div class="mx-auto grid max-w-7xl items-center gap-14 px-4 sm:px-6 lg:grid-cols-2 lg:px-8">
		<div>
			<p class="font-semibold text-blue-600">WHO WE ARE</p>

			<h2 class="mt-3 text-3xl font-bold text-slate-900 sm:text-4xl">
				A passionate team building meaningful solutions
			</h2>

			<p class="mt-6 leading-8 text-slate-600">
				We are a group of developers, designers and creative thinkers who enjoy solving problems
				using technology. We work closely with clients to understand their ideas and transform them
				into useful digital products.
			</p>

			<p class="mt-4 leading-8 text-slate-600">
				Our goal is to make technology simple, accessible and valuable for every business.
			</p>
		</div>

		<div class="grid grid-cols-2 gap-5">
			<div class="rounded-2xl bg-blue-600 p-8 text-white">
				<p class="text-4xl font-bold">50+</p>
				<p class="mt-2 text-blue-100">Projects Completed</p>
			</div>

			<div class="mt-8 rounded-2xl bg-slate-900 p-8 text-white">
				<p class="text-4xl font-bold">30+</p>
				<p class="mt-2 text-slate-300">Happy Clients</p>
			</div>

			<div class="-mt-8 rounded-2xl bg-cyan-500 p-8 text-white">
				<p class="text-4xl font-bold">5+</p>
				<p class="mt-2 text-cyan-50">Years Experience</p>
			</div>

			<div class="rounded-2xl border border-slate-200 bg-white p-8 shadow-sm">
				<p class="text-4xl font-bold text-blue-600">100%</p>
				<p class="mt-2 text-slate-600">Commitment</p>
			</div>
		</div>
	</div>
</section>

<section class="bg-slate-100 py-20">
	<div class="mx-auto grid max-w-7xl gap-8 px-4 sm:px-6 md:grid-cols-2 lg:px-8">
		<article class="rounded-2xl bg-white p-8 shadow-sm">
			<div class="mb-5 text-4xl">🎯</div>
			<h2 class="text-2xl font-bold text-slate-900">Our Mission</h2>
			<p class="mt-4 leading-7 text-slate-600">
				To provide clean, accessible and effective digital solutions that support business growth
				and create positive user experiences.
			</p>
		</article>

		<article class="rounded-2xl bg-white p-8 shadow-sm">
			<div class="mb-5 text-4xl">👁️</div>
			<h2 class="text-2xl font-bold text-slate-900">Our Vision</h2>
			<p class="mt-4 leading-7 text-slate-600">
				To become a trusted digital partner known for innovation, quality and meaningful technology
				solutions.
			</p>
		</article>
	</div>
</section>

<section class="py-20">
	<div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
		<div class="mb-12 text-center">
			<p class="font-semibold text-blue-600">OUR VALUES</p>
			<h2 class="mt-3 text-3xl font-bold text-slate-900">What guides our work</h2>
		</div>

		<div class="grid gap-7 md:grid-cols-3">
			{#each values as value (value.title)}
				<article class="rounded-2xl border border-slate-200 bg-white p-7 text-center shadow-sm">
					<div class="mb-4 text-4xl">{value.icon}</div>
					<h3 class="text-xl font-bold">{value.title}</h3>
					<p class="mt-3 leading-7 text-slate-600">{value.description}</p>
				</article>
			{/each}
		</div>
	</div>
</section>

<section class="bg-slate-950 pt-20 pb-32 text-white">
	<div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
		<div class="mb-12 text-center">
			<p class="font-semibold text-blue-400">OUR TEAM</p>
			<h2 class="mt-3 text-3xl font-bold">Meet the people behind SukaTech</h2>
		</div>

		<div class="grid gap-7 sm:grid-cols-2 lg:grid-cols-3">
			{#each team as member (member.name)}
				<article class="rounded-2xl border border-slate-800 bg-slate-900 p-8 text-center">
					<div
						class="mx-auto flex h-24 w-24 items-center justify-center rounded-full bg-blue-600 text-2xl font-bold"
					>
						{member.initials}
					</div>

					<h3 class="mt-5 text-xl font-bold">{member.name}</h3>
					<p class="mt-2 text-blue-400">{member.role}</p>
				</article>
			{/each}
		</div>
	</div>
</section>
