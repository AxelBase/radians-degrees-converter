<script>
	import { base } from '$app/paths';

	import { fly } from 'svelte/transition';

	let radians = '';
	let degrees = '';

	function updateFromRadians() {
		if (radians === '' || isNaN(Number(radians))) {
			degrees = '';
		} else {
			const value = Number(radians) * (180 / Math.PI);
			degrees = Number(value.toFixed(5)).toString();
		}
	}

	function updateFromDegrees() {
		if (degrees === '' || isNaN(Number(degrees))) {
			radians = '';
		} else {
			const value = Number(degrees) * (Math.PI / 180);
			radians = Number(value.toFixed(5)).toString();
		}
	}
</script>

<svelte:head>
	<title>Radians to Degrees Converter - Live & Precise</title>
	<meta name="description" content="Free live bidirectional radians to degrees converter with exact 5 decimal places accuracy. Instant updates, fully client-side, and 100% private. Perfect for students, engineers, and scientists." />
	<meta property="og:title" content="Radians to Degrees Converter - Live & Precise" />
	<meta property="og:description" content="Free live bidirectional radians to degrees converter with exact 5 decimal places accuracy. Instant updates, fully client-side, and 100% private." />
	<meta property="og:url" content="{base}/" />
	<meta property="og:type" content="website" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container">
	<section id="converter" class="section-padding" in:fly={{ y: 30, duration: 800 }}>
		<div class="text-center mb-5">
			<span class="badge rounded-pill px-3 py-2 mb-3" style="background: var(--brand-light-green); color: var(--brand-green)">Smart Converter</span>
			<h1 class="display-5 fw-bold mb-3">Radians ↔ Degrees</h1>
			<p class="text-muted mx-auto" style="max-width: 500px;">
				A professional tool for precise mathematical conversions in real-time.
			</p>
		</div>

		<div class="row justify-content-center">
			<div class="col-12 col-md-8 col-lg-5">
				<div class="card bubbly-card p-4 p-md-5">
					<div class="mb-4">
						<label for="radians-input" class="form-label fw-bold small text-uppercase">Radians (rad)</label>
						<input
							id="radians-input"
							type="number"
							class="form-control form-control-lg text-center"
							placeholder="0.00000"
							bind:value={radians}
							on:input={updateFromRadians}
						/>
					</div>

					<div class="text-center my-3">
						<div class="swap-icon">⇅</div>
					</div>

					<div class="mb-4">
						<label for="degrees-input" class="form-label fw-bold small text-uppercase">Degrees (°)</label>
						<input
							id="degrees-input"
							type="number"
							class="form-control form-control-lg text-center"
							placeholder="0.00000"
							bind:value={degrees}
							on:input={updateFromDegrees}
						/>
					</div>

					<div class="formula-pill text-center mt-2">
						180° = π rad
					</div>
				</div>
			</div>
		</div>
	</section>

<!-- About Section -->
<section id="about" class="section-padding border-top">
	<div class="row align-items-center">
		<div class="col-md-6">
			<h2 class="fw-bold mb-4">About the Radians to Degrees Converter</h2>
			<p class="lead text-muted">A precise, live, and completely private web utility for instant conversion between radians and degrees with five decimal places of accuracy.</p>
			
			<p>This tool was built for students, engineers, physicists, programmers, and anyone who needs fast and reliable angular unit conversion. Unlike traditional calculators that require button clicks or suffer from limited precision, our converter updates <strong>live and bidirectionally</strong> — type in radians and degrees appear instantly, or type in degrees and radians update in real time.</p>
			
			<p>The converter uses the exact mathematical relationship: <strong>degrees = radians × (180 / π)</strong> and <strong>radians = degrees × (π / 180)</strong>. All calculations are performed with full floating-point precision before rounding the displayed result to exactly five decimal places using standard rounding rules. This guarantees extremely high accuracy across a wide range of values, from very small angles to large rotations.</p>
			
			<p>Running entirely in your browser with no server communication, the tool is fully stateless and privacy-focused. No data is collected, no cookies are used, and nothing is stored — your inputs disappear when you refresh the page. This makes it ideal for sensitive calculations or use in restricted environments.</p>
			
			<p>The clean, responsive interface built with Bootstrap ensures a comfortable experience on both desktop and mobile devices. Large input fields, clear labels, and instant visual feedback help users stay focused on their work rather than fighting with the tool.</p>
			
			<p>Whether you are solving calculus problems, analyzing waveforms, programming robotic movements, or verifying engineering designs, this converter provides the precision and speed you need without unnecessary features or distractions.</p>
		</div>
		<div class="col-md-6">
			<div class="bubbly-card p-4 bg-white text-center">
				<div class="display-1 text-success mb-3">π</div>
				<p class="fw-semibold">Precise • Live • Private</p>
				<small class="text-muted">Client-side conversion with 5 decimal accuracy</small>
			</div>
		</div>
	</div>
</section>

<!-- How to Use Section -->
<section id="how-to-use" class="section-padding border-top">
	<h2 class="fw-bold mb-5 text-center">How to Use the Converter</h2>
	<div class="row g-4">
		<div class="col-md-4">
			<div class="bubbly-card p-4 h-100 text-center">
				<div class="step-number mb-3">1</div>
				<h5>Enter Your Value</h5>
				<p class="small text-muted">Type any number into either the Radians or Degrees field. You can enter positive or negative values, decimals, or even partial numbers. The large input fields make typing comfortable and accurate.</p>
			</div>
		</div>
		<div class="col-md-4">
			<div class="bubbly-card p-4 h-100 text-center">
				<div class="step-number mb-3">2</div>
				<h5>Watch Live Sync</h5>
				<p class="small text-muted">As you type, the opposite field updates instantly with no delay. This bidirectional live conversion lets you switch freely between units while maintaining full control over both fields at all times.</p>
			</div>
		</div>
		<div class="col-md-4">
			<div class="bubbly-card p-4 h-100 text-center">
				<div class="step-number mb-3">3</div>
				<h5>Copy or Continue</h5>
				<p class="small text-muted">Results are displayed to exactly five decimal places. Use the precise value directly in your calculations, documentation, or code. Refresh the page anytime to start fresh — no data is saved.</p>
			</div>
		</div>
	</div>

	<div class="mt-5 text-center">
		<p class="text-muted">The converter handles empty or invalid input gracefully by clearing the opposite field, preventing confusion and maintaining a clean workflow.</p>
	</div>
</section>

<!-- FAQ Section -->
<section id="faq" class="section-padding border-top mb-5">
	<h2 class="fw-bold mb-5 text-center">Frequently Asked Questions</h2>
	<div class="accordion bubbly-card overflow-hidden" id="faqAccordion">

		<div class="accordion-item border-0">
			<h2 class="accordion-header">
				<button class="accordion-button bg-white fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#faq1" aria-expanded="true">
					Is the converter completely free to use?
				</button>
			</h2>
			<div id="faq1" class="accordion-collapse collapse show" data-bs-parent="#faqAccordion">
				<div class="accordion-body text-muted">
					Yes. The Radians to Degrees Converter is completely free with no limits, no registration, and no hidden fees. It is a fully open tool designed to help students, educators, and professionals.
				</div>
			</div>
		</div>

		<div class="accordion-item border-0">
			<h2 class="accordion-header">
				<button class="accordion-button bg-white fw-bold collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq2">
					How accurate is the conversion?
				</button>
			</h2>
			<div id="faq2" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
				<div class="accordion-body text-muted">
					The tool performs calculations using full JavaScript floating-point precision and then rounds the final result to exactly five decimal places. This level of accuracy is more than sufficient for virtually all engineering, physics, programming, and educational needs.
				</div>
			</div>
		</div>

		<div class="accordion-item border-0">
			<h2 class="accordion-header">
				<button class="accordion-button bg-white fw-bold collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq3">
					Does it work offline?
				</button>
			</h2>
			<div id="faq3" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
				<div class="accordion-body text-muted">
					Yes. Once the page loads, the entire converter works offline because all logic runs in your browser. No internet connection is required after the initial load.
				</div>
			</div>
		</div>

		<div class="accordion-item border-0">
			<h2 class="accordion-header">
				<button class="accordion-button bg-white fw-bold collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq4">
					Is my data private?
				</button>
			</h2>
			<div id="faq4" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
				<div class="accordion-body text-muted">
					Absolutely. The converter is 100% client-side and stateless. No values you enter are sent to any server, stored, or tracked. Your inputs disappear when you refresh or close the page.
				</div>
			</div>
		</div>

		<div class="accordion-item border-0">
			<h2 class="accordion-header">
				<button class="accordion-button bg-white fw-bold collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq5">
					Can I use negative angles?
				</button>
			</h2>
			<div id="faq5" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
				<div class="accordion-body text-muted">
					Yes. The converter fully supports negative values in both radians and degrees, preserving direction correctly for physics and engineering calculations.
				</div>
			</div>
		</div>

	</div>
</section>
</div>

<style>
	.swap-icon {
		width: 45px;
		height: 45px;
		background: var(--brand-light-green);
		color: var(--brand-green);
		border-radius: 50%;
		display: inline-flex;
		align-items: center;
		justify-content: center;
		font-weight: bold;
		box-shadow: 0 4px 10px rgba(16, 185, 129, 0.2);
	}

	.formula-pill {
		background: #f8fafc;
		padding: 10px;
		border-radius: 12px;
		font-size: 0.85rem;
		color: #64748b;
		border: 1px dashed #e2e8f0;
	}

	.step-number {
		width: 40px;
		height: 40px;
		background: var(--brand-green);
		color: white;
		border-radius: 50%;
		display: flex;
		align-items: center;
		justify-content: center;
		margin: 0 auto;
		font-weight: bold;
	}

	.accordion-button:not(.collapsed) {
		background-color: var(--brand-light-green);
		color: var(--brand-green);
	}
</style>