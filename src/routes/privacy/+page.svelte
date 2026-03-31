<script lang="ts">
	import { base } from '$app/paths';
</script>

<svelte:head>
	<title>Privacy Policy | Radians to Degrees Converter</title>
	<meta name="description" content="Learn how the Radians to Degrees Converter protects your privacy with a completely client-side, no-data-collection approach." />
	<meta property="og:title" content="Privacy Policy | Radians to Degrees Converter" />
	<meta property="og:description" content="Learn how the Radians to Degrees Converter protects your privacy with a completely client-side, no-data-collection approach." />
	<meta property="og:url" content="{base}/privacy" />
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
            <span>Privacy Policy</span>
        </li>
    </ol>
</nav>


	<article class="prose">
		<h1>Privacy Policy</h1>

		<p class="post-meta">Effective Date: March 31, 2026</p>

		<h2>1. Introduction</h2>
		<p>Welcome to the <strong>Radians to Degrees Converter</strong>, a simple, client-side web utility. This Privacy Policy explains our practices regarding any information related to your use of the tool. We are strongly committed to user privacy and operate under a strict <strong>privacy-first principle</strong>. Because the entire application runs locally in your browser, <strong>we collect, store, or process absolutely no personal data</strong>.</p>

		<h2>2. Information We Do Not Collect</h2>
		<p>The Radians to Degrees Converter is designed to be fully stateless and private. We do not collect:</p>
		<ul>
			<li><strong>Personal Identifiable Information (PII)</strong> such as names, email addresses, or any other identifying details.</li>
			<li><strong>Usage Data</strong> including IP addresses, browser type, device information, or location.</li>
			<li><strong>Input Data</strong> — all angle values you enter are processed only in your browser and are never transmitted anywhere.</li>
			<li><strong>Analytics or Tracking Data</strong> — we do not use cookies, Google Analytics, tracking pixels, or any monitoring tools.</li>
		</ul>
		<p>All calculations happen <strong>entirely client-side</strong>. Your inputs remain on your device at all times.</p>

		<h2>3. How the Tool Works</h2>
		<p>When you use the converter:</p>
		<ul>
			<li>You type values into the radians or degrees fields.</li>
			<li>The browser performs the conversion instantly using JavaScript and <strong>Math.PI</strong>.</li>
			<li>Results are displayed to five decimal places locally.</li>
			<li>No data is sent to any server, and no persistent storage is used.</li>
		</ul>
		<p>The tool is completely <strong>stateless</strong>. Refreshing the page clears all temporary values.</p>

		<h2>4. Third-Party Services</h2>
		<p>We do not integrate any third-party services that could collect data. The site uses Bootstrap via CDN for styling only. These CDNs do not track individual users on this site. No advertising networks or external analytics providers are present.</p>

		<h2>5. Cookies and Tracking Technologies</h2>
		<p>The Radians to Degrees Converter <strong>does not use cookies</strong> or any tracking technologies. Your session is fully stateless, ensuring maximum privacy.</p>

		<h2>6. Data Security</h2>
		<p>Since we do not collect or store any data, there is no risk of data breach from our side. We still recommend that you follow good security practices on your own device, such as keeping your browser updated and avoiding public computers for sensitive calculations.</p>

		<h2>7. Children’s Privacy</h2>
		<p>This tool is suitable for general audiences and is not directed at children under the age of 13. We do not knowingly collect any information from children.</p>

		<h2>8. International Users</h2>
		<p>Because no personal data is collected, the tool complies by design with major privacy regulations including <strong>GDPR</strong>, <strong>CCPA</strong>, and similar laws worldwide.</p>

		<h2>9. Changes to This Privacy Policy</h2>
		<p>We may occasionally update this Privacy Policy. Any changes will be posted on this page with a new effective date. Continued use of the tool after changes constitutes acceptance of the updated policy.</p>

		<h2>10. Contact Us</h2>
		<p>If you have any questions about this Privacy Policy, feel free to reach out via the GitHub repository linked on the main page.</p>

		<p class="italic-note">By using the Radians to Degrees Converter, you acknowledge and agree to this Privacy Policy. Your privacy and data security remain our top priority.</p>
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