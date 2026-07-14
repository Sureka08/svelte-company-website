<script lang="ts">
	import { resolve } from '$app/paths';
</script>

<footer class="border-t border-slate-700 bg-slate-900 text-slate-300">
	<div class="mx-auto grid max-w-7xl gap-10 px-4 py-12 sm:px-6 md:grid-cols-3 lg:px-8">
		<div>
			<h2 class="mb-4 text-2xl font-bold text-white">
				Suka<span class="text-blue-400">Tech</span>
			</h2>

			<p class="max-w-sm leading-7 text-slate-400">
				We build clean, modern and responsive digital experiences that help businesses grow.
			</p>
		</div>

		<div>
			<h3 class="mb-4 font-semibold text-white">Quick Links</h3>

			<div class="flex flex-col gap-3">
				<a href={resolve('/')} class="transition hover:text-blue-400">Home</a>
				<a href={resolve('/about')} class="transition hover:text-blue-400">About</a>
				<a href={resolve('/contact')} class="transition hover:text-blue-400">Contact</a>
			</div>
		</div>

		<div>
			<h3 class="mb-4 font-semibold text-white">Contact</h3>

			<div class="space-y-3 text-slate-400">
				<p>SukaTech11@gmail.com</p>
				<p>+94 76 461 7927</p>
				<p>Jaffna, Sri Lanka</p>
			</div>
		</div>
	</div>

	<div class="border-t border-slate-800 py-5 text-center text-sm text-slate-500">
		<p>© {new Date().getFullYear()} SukaTech. All rights reserved.</p>
	</div>
</footer>
