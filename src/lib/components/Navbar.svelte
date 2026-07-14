<script lang="ts">
	import { page } from '$app/state';
	import { resolve } from '$app/paths';

	let mobileMenuOpen = $state(false);

	const links = [
		{ name: 'Home', href: '/' },
		{ name: 'About', href: '/about' },
		{ name: 'Contact', href: '/contact' }
	] as const;

	function closeMobileMenu() {
		mobileMenuOpen = false;
	}
</script>

<header class="sticky top-0 z-50 border-b border-slate-200 bg-white/95 shadow-sm backdrop-blur">
	<nav
		class="mx-auto flex h-20 max-w-7xl items-center justify-between px-5 sm:px-6 lg:px-8"
	>
		<a
			href={resolve('/')}
			class="text-4xl font-bold tracking-tight hover:scale-105 transition-transform"
		>
			<span class="text-blue-600">Suka</span><span class="text-slate-900">Tech</span>
		</a>

		<div class="hidden items-center gap-2 md:flex">
			{#each links as link (link.href)}
				<a
					href={resolve(link.href)}
					class={`rounded-full px-5 py-2 text-base font-medium transition-all duration-200 ${
						page.url.pathname === link.href
							? 'bg-blue-600 text-white shadow-sm'
							: 'text-slate-600 hover:bg-blue-50 hover:text-blue-600'
					}`}
				>
					{link.name}
				</a>
			{/each}
		</div>

		<button
			type="button"
			class="rounded-lg p-2 text-slate-700 hover:bg-slate-100 md:hidden"
			onclick={() => (mobileMenuOpen = !mobileMenuOpen)}
			aria-label="Toggle navigation menu"
		>
			{#if mobileMenuOpen}
				<svg class="h-7 w-7" fill="none" stroke="currentColor" viewBox="0 0 24 24">
					<path
						stroke-linecap="round"
						stroke-linejoin="round"
						stroke-width="2"
						d="M6 18L18 6M6 6l12 12"
					/>
				</svg>
			{:else}
				<svg class="h-7 w-7" fill="none" stroke="currentColor" viewBox="0 0 24 24">
					<path
						stroke-linecap="round"
						stroke-linejoin="round"
						stroke-width="2"
						d="M4 6h16M4 12h16M4 18h16"
					/>
				</svg>
			{/if}
		</button>
	</nav>

	{#if mobileMenuOpen}
		<div class="border-t border-slate-200 bg-white px-4 py-4 md:hidden">
			<div class="flex flex-col gap-2">
				{#each links as link (link.href)}
					<a
						href={resolve(link.href)}
						onclick={closeMobileMenu}
						class={`rounded-xl px-4 py-3 font-medium transition ${
							page.url.pathname === link.href
								? 'bg-blue-600 text-white'
								: 'text-slate-600 hover:bg-blue-50 hover:text-blue-600'
						}`}
					>
						{link.name}
					</a>
				{/each}
			</div>
		</div>
	{/if}
</header>
