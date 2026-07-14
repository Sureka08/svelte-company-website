<script lang="ts">
	let name = $state('');
	let email = $state('');
	let message = $state('');

	let submitted = $state(false);
	let errorMessage = $state('');

	function handleSubmit() {
		submitted = false;
		errorMessage = '';

		if (!name.trim() || !email.trim() || !message.trim()) {
			errorMessage = 'Please complete all fields.';
			return;
		}

		if (!email.includes('@') || !email.includes('.')) {
			errorMessage = 'Please enter a valid email address.';
			return;
		}

		submitted = true;

		name = '';
		email = '';
		message = '';
	}
</script>

<svelte:head>
	<title>SukaTech | Contact</title>
	<meta name="description" content="Contact SukaTech to discuss your next digital project." />
</svelte:head>

<section class="bg-gradient-to-r from-blue-700 to-cyan-500 py-24 text-white">
	<div class="mx-auto max-w-4xl px-4 text-center sm:px-6">
		<p class="font-semibold tracking-wider text-blue-100 uppercase">Contact Us</p>

		<h1 class="mt-4 text-4xl font-bold sm:text-5xl">Let us build something great together.</h1>

		<p class="mx-auto mt-6 max-w-2xl text-lg leading-8 text-blue-50">
			Have a project idea or question? Send us a message and our team will get in touch with you.
		</p>
	</div>
</section>

<section class="py-20 sm:py-24">
	<div class="mx-auto grid max-w-7xl gap-12 px-4 sm:px-6 lg:grid-cols-5 lg:px-8">
		<div class="lg:col-span-2">
			<p class="font-semibold text-blue-600">GET IN TOUCH</p>

			<h2 class="mt-3 text-3xl font-bold text-slate-900">We would love to hear from you</h2>

			<p class="mt-5 leading-7 text-slate-600">
				Contact us using the information below or complete the form to send your message.
			</p>

			<div class="mt-10 space-y-6">
				<div class="flex items-start gap-4">
					<div
						class="flex h-12 w-12 shrink-0 items-center justify-center rounded-xl bg-blue-100 text-xl"
					>
						✉️
					</div>

					<div>
						<h3 class="font-semibold text-slate-900">Email</h3>
						<p class="mt-1 text-slate-600">SukaTech11@.com</p>
					</div>
				</div>

				<div class="flex items-start gap-4">
					<div
						class="flex h-12 w-12 shrink-0 items-center justify-center rounded-xl bg-blue-100 text-xl"
					>
						📞
					</div>

					<div>
						<h3 class="font-semibold text-slate-900">Phone</h3>
						<p class="mt-1 text-slate-600">+94 76 461 7927</p>
					</div>
				</div>

				<div class="flex items-start gap-4">
					<div
						class="flex h-12 w-12 shrink-0 items-center justify-center rounded-xl bg-blue-100 text-xl"
					>
						📍
					</div>

					<div>
						<h3 class="font-semibold text-slate-900">Address</h3>
						<p class="mt-1 text-slate-600">
							Jaffna, Sri Lanka
						</p>
					</div>
				</div>
			</div>
		</div>

		<div class="lg:col-span-3">
			<form
				onsubmit={(event) => {
					event.preventDefault();
					handleSubmit();
				}}
				class="rounded-2xl border border-slate-200 bg-white p-6 shadow-lg sm:p-9"
			>
				<div class="grid gap-6 sm:grid-cols-2">
					<div>
						<label for="name" class="mb-2 block font-medium text-slate-700"> Name </label>

						<input
							id="name"
							type="text"
							bind:value={name}
							placeholder="Enter your name"
							class="w-full rounded-xl border border-slate-300 px-4 py-3 outline-none transition focus:border-blue-500 focus:ring-4 focus:ring-blue-100"
						/>
					</div>

					<div>
						<label for="email" class="mb-2 block font-medium text-slate-700"> Email </label>

						<input
							id="email"
							type="email"
							bind:value={email}
							placeholder="Enter your email"
							class="w-full rounded-xl border border-slate-300 px-4 py-3 outline-none transition focus:border-blue-500 focus:ring-4 focus:ring-blue-100"
						/>
					</div>
				</div>

				<div class="mt-6">
					<label for="message" class="mb-2 block font-medium text-slate-700"> Message </label>

					<textarea
						id="message"
						rows="6"
						bind:value={message}
						placeholder="Write your message"
						class="w-full resize-none rounded-xl border border-slate-300 px-4 py-3 outline-none transition focus:border-blue-500 focus:ring-4 focus:ring-blue-100"
					></textarea>

					<p class="mt-2 text-right text-sm text-slate-500">
						{message.length} characters
					</p>
				</div>

				{#if errorMessage}
					<p class="mt-5 rounded-lg bg-red-50 p-4 text-sm font-medium text-red-700">
						{errorMessage}
					</p>
				{/if}

				{#if submitted}
					<p class="mt-5 rounded-lg bg-green-50 p-4 text-sm font-medium text-green-700">
						Your message has been submitted successfully.
					</p>
				{/if}

				<button
					type="submit"
					class="mt-7 w-full rounded-xl bg-blue-600 px-6 py-3.5 font-semibold text-white transition hover:bg-blue-700 focus:ring-4 focus:ring-blue-200"
				>
					Send Message
				</button>
			</form>
		</div>
	</div>
</section>
