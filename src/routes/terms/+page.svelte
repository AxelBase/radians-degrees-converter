<script lang="ts">
	import { base } from '$app/paths';
</script>

<svelte:head>
	<title>Terms and Conditions | Radians to Degrees Converter</title>
	<meta name="description" content="Read the Terms and Conditions for using the Radians to Degrees Converter web utility." />
	<meta property="og:title" content="Terms and Conditions | Radians to Degrees Converter" />
	<meta property="og:description" content="Read the Terms and Conditions for using the Radians to Degrees Converter web utility." />
	<meta property="og:url" content="{base}/terms" />
	<meta property="og:type" content="article" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container py-5 post-layout">
<nav class="breadcrumbs-container" aria-label="breadcrumb">
    <ol class="breadcrumbs">
        <li class="breadcrumb-item">
            <a href="{base}/.">
                <i class="bi bi-house-door me-1"></i>Home
            </a>
        </li>
        <li class="breadcrumb-separator" aria-hidden="true">
            <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" viewBox="0 0 16 16">
                <path fill-rule="evenodd" d="M4.646 1.646a.5.5 0 0 1 .708 0l6 6a.5.5 0 0 1 0 .708l-6 6a.5.5 0 0 1-.708-.708L10.293 8 4.646 2.354a.5.5 0 0 1 0-.708z"/>
            </svg>
        </li>
        <li class="breadcrumb-item active">
            <span>Terms and Conditions</span>
        </li>
    </ol>
</nav>

	<article class="prose">
		<h1>Terms and Conditions</h1>

		<p class="post-meta">Effective Date: March 31, 2026</p>

		<h2>1. Introduction</h2>
		<p>These Terms and Conditions govern your use of the <strong>Radians to Degrees Converter</strong>, a free, client-side web utility. By accessing or using this tool, you agree to be bound by these terms. If you do not agree, please do not use the converter.</p>

		<h2>2. Description of Service</h2>
		<p>The Radians to Degrees Converter is a simple, browser-based tool that provides <strong>live bidirectional conversion</strong> between radians and degrees with <strong>five decimal places</strong> of precision. All processing occurs locally in your browser. The tool is provided free of charge and “as is” without any warranties.</p>

		<h2>3. Acceptable Use</h2>
		<p>You agree to use the tool only for lawful purposes. You must not attempt to overload, disrupt, or reverse-engineer the converter. Since the tool runs entirely client-side, you are responsible for the security of your own device and browser.</p>

		<h2>4. Intellectual Property</h2>
		<p>The design, layout, and code of the Radians to Degrees Converter are protected by copyright. You may use the tool freely for personal, educational, or professional purposes. However, you may not copy, modify, or redistribute the underlying code without permission, except where permitted by open-source licenses used in the project.</p>

		<h2>5. Accuracy and Limitations</h2>
		<p>While we strive for high accuracy using standard mathematical constants, the tool is provided for convenience only. *Results should be verified for critical applications.* We are not responsible for any errors, inaccuracies, or losses resulting from the use of this converter.</p>

		<h2>6. Privacy</h2>
		<p>Your privacy is important to us. Please refer to our <strong>Privacy Policy</strong> for details. In summary, we collect no personal data because the tool operates entirely in your browser.</p>

		<h2>7. Disclaimers</h2>
		<p>The tool is provided on an “as is” and “as available” basis. We disclaim all warranties, express or implied, including but not limited to warranties of accuracy, reliability, and fitness for a particular purpose. We are not liable for any indirect, incidental, or consequential damages arising from your use of the converter.</p>

		<h2>8. Changes to Terms</h2>
		<p>We reserve the right to update these Terms and Conditions at any time. Continued use of the tool after changes are posted constitutes your acceptance of the new terms.</p>

		<h2>9. Governing Law</h2>
		<p>These terms are governed by the laws of the jurisdiction where the user resides, without regard to conflict of law principles.</p>

		<h2>10. Contact</h2>
		<p>If you have any questions about these Terms and Conditions, please contact us through the GitHub repository linked on the main page.</p>

		<p class="italic-note">By using the Radians to Degrees Converter, you confirm that you have read, understood, and agree to these Terms and Conditions.</p>
	</article>
</div>

<style>
    /* Container & Layout */
    .post-layout {
        max-width: 850px;
        margin: 0 auto;
        padding: 3rem 1.5rem 6rem;
    }

    /* Bubbly Breadcrumbs */
    .breadcrumbs {
        display: flex;
        align-items: center;
        list-style: none;
        padding: 0;
        margin-bottom: 2.5rem;
        gap: 0;
    }

    .breadcrumb-item a {
        color: var(--brand-green);
        text-decoration: none;
        font-weight: 600;
        font-size: 0.9rem;
        padding: 6px 12px;
        border-radius: 10px;
        background: var(--brand-light-green);
        transition: var(--transition-smooth);
    }

    .breadcrumb-item a:hover {
        background: var(--brand-green);
        color: white;
        transform: translateY(-2px);
    }

    .breadcrumb-separator {
        color: #d1d5db;
        display: flex;
        align-items: center;
        padding: 0 10px;
    }

    .breadcrumb-item.active {
        font-size: 0.9rem;
        color: #6b7280;
        font-weight: 500;
        /* Truncate on very small screens to keep it one line */
        white-space: nowrap;
        overflow: hidden;
        text-overflow: ellipsis;
        max-width: 300px;
    }

    /* Enhanced Prose Typography */
    .prose {
        line-height: 1.8;
        font-size: 1.1rem;
    }

    .prose h1 {
        font-size: 3rem;
        font-weight: 800;
        color: #111827;
        line-height: 1.2;
        margin-bottom: 1.5rem;
        letter-spacing: -0.02em;
    }

    .prose .post-meta {
        display: flex;
        align-items: center;
        gap: 1.5rem;
        color: #6b7280;
        font-size: 0.95rem;
        margin-bottom: 3rem;
        padding-bottom: 1.5rem;
        border-bottom: 2px solid #f3f4f6;
    }

    .prose h2 {
        color: #111827;
        font-weight: 700;
        font-size: 1.75rem;
        margin-top: 3.5rem;
        margin-bottom: 1.25rem;
        display: flex;
        align-items: center;
        gap: 0.75rem;
    }

    /* Adding a bubbly accent to H2s */
    .prose h2::before {
        content: "";
        display: inline-block;
        width: 8px;
        height: 24px;
        background: var(--brand-green);
        border-radius: 4px;
    }

    .prose p {
        color: #374151;
        margin-bottom: 1.5rem;
    }

    .prose .italic-note {
        font-style: italic;
        color: #9ca3af;
        text-align: center;
        margin-top: 4rem;
        padding: 2rem;
        background: #f9fafb;
        border-radius: 20px;
        border: 1px dashed #e5e7eb;
    }

    @media (max-width: 768px) {
        .prose h1 { font-size: 2.2rem; }
        .breadcrumb-item.active { max-width: 150px; }
    }
</style>