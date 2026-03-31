<script lang="ts">
	import "../app.css";
	import { base } from '$app/paths';
	import { fly, fade } from 'svelte/transition';
	
	const currentYear = new Date().getFullYear();
	let isDropdownOpen = false;
	
	function toggleDropdown() { isDropdownOpen = !isDropdownOpen; }
	function closeDropdown() { isDropdownOpen = false; }
	
	function clickOutside(node: HTMLElement) {
		const handleClick = (event: MouseEvent) => {
			if (node && !node.contains(event.target as Node)) {
				node.dispatchEvent(new CustomEvent('click_outside'));
			}
		};
		document.addEventListener('click', handleClick, true);
		return {
			destroy() { document.removeEventListener('click', handleClick, true); }
		};
	}
</script>

<header class="fixed-top header-container">
    <nav class="container bubbly-nav d-flex justify-content-between align-items-center py-2 px-4 mt-3">
        <div class="d-flex align-items-center gap-3">
            <a href="{base}/" class="d-flex align-items-center text-decoration-none brand-wrapper">
                <img src="{base}/AxelLab-Logo.ico" alt="Logo" class="logo-img" />
                <span class="brand-name ms-2">AxelBase</span>
            </a>

            <div class="position-relative ms-2" use:clickOutside on:click_outside={closeDropdown}>
                <button 
                    class="bmac-pill"
                    on:click={toggleDropdown}
                >
                    <span class="d-none d-md-inline">Buy me a coffee</span>
                </button>

                {#if isDropdownOpen}
                    <div class="bmac-dropdown" transition:fly={{ y: 15, duration: 400, opacity: 0 }}>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener">
                            <span class="amount">$3</span> <span>One Coffee</span>
                        </a>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener">
                            <span class="amount">$5</span> <span>Two Coffees</span>
                        </a>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener">
                            <span class="amount">$10</span> <span>Three Coffees</span>
                        </a>
                        <div class="dropdown-divider"></div>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener" class="text-center justify-content-center fw-bold">
                            Custom Amount
                        </a>
                        <a href="bitcoin:bc1q3p0e6vt492m4w4fpz5m2cl4zcfuqqkgaj6myc9" class="crypto-link text-center justify-content-center">
                            Crypto (BTC)
                        </a>
                    </div>
                {/if}
            </div>
        </div>

        <ul class="nav-links d-none d-lg-flex m-0 list-unstyled gap-2">
            <li><a class="nav-item-link" href="{base}/">Home</a></li>
            <li><a class="nav-item-link" href="{base}/#about">About</a></li>
            <li><a class="nav-item-link" href="{base}/#how-to-use">How to Use</a></li>
            <li><a class="nav-item-link" href="{base}/#faq">FAQ</a></li>
            <li><a href="{base}/blog" class="blog-btn ms-2">Blog</a></li>
        </ul>
    </nav>
</header>

<main style="margin-top: 100px;">
	<slot />
</main>

<footer class="releative footer-container">
    <div class="container bubbly-footer d-flex flex-column flex-md-row justify-content-between align-items-center py-3 px-4 mb-3">
        <p class="m-0 small text-muted">
            &copy; {currentYear} <strong class="brand-accent">AxelBase</strong> Markdown to HTML Converter
        </p>
        
        <div class="d-flex gap-2 mt-2 mt-md-0">
            <a href="{base}/privacy" class="footer-pill-link">Privacy</a>
            <a href="{base}/terms" class="footer-pill-link">Terms</a>
        </div>
    </div>
</footer>

<style>
    /* --- Bubbly Header Styles (Preserved) --- */
    .header-container {
        pointer-events: none;
    }

    .bubbly-nav {
        pointer-events: auto;
        background: rgba(255, 255, 255, 0.8);
        backdrop-filter: blur(12px);
        -webkit-backdrop-filter: blur(12px);
        border: 1px solid rgba(255, 255, 255, 0.4);
        border-radius: 100px;
        box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
        transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
    }

    .logo-img { 
        height: 38px; 
        transition: transform 0.5s ease;
    }
    
    .brand-wrapper:hover .logo-img { 
        transform: rotate(-15deg) scale(1.15);
    }

    .brand-name {
        font-weight: 800;
        font-size: 1.4rem;
        color: var(--brand-green);
        letter-spacing: -0.5px;
    }

    .bmac-pill {
        background: var(--brand-green);
        color: white;
        border: none;
        padding: 10px 22px;
        border-radius: 50px;
        font-weight: 600;
        font-size: 0.85rem;
        display: flex;
        align-items: center;
        gap: 8px;
        transition: all 0.3s ease;
        box-shadow: 0 4px 15px rgba(16, 185, 129, 0.2);
    }

    .bmac-pill:hover {
        background: var(--brand-green-hover);
        transform: translateY(-2px) scale(1.02);
        box-shadow: 0 6px 20px rgba(16, 185, 129, 0.3);
    }

    .bmac-dropdown {
        position: absolute;
        top: calc(100% + 15px);
        left: 0;
        width: 240px;
        background: white;
        border-radius: 24px;
        box-shadow: 0 20px 40px rgba(0,0,0,0.12);
        padding: 12px;
        z-index: 1000;
        border: 1px solid rgba(0,0,0,0.05);
    }

    .bmac-dropdown a {
        display: flex;
        justify-content: space-between;
        padding: 12px 18px;
        color: #4b5563;
        text-decoration: none;
        border-radius: 16px;
        font-size: 0.9rem;
        font-weight: 500;
        transition: all 0.2s ease;
    }

    .bmac-dropdown a:hover {
        background: var(--brand-light-green);
        color: var(--brand-green);
        transform: translateX(5px);
    }

    .amount { 
        font-weight: 800; 
        color: var(--brand-green);
        background: white;
        padding: 2px 8px;
        border-radius: 8px;
    }

    .nav-item-link {
        text-decoration: none;
        color: #4b5563;
        font-weight: 600;
        font-size: 0.9rem;
        padding: 8px 15px;
        border-radius: 50px;
        transition: all 0.3s ease;
    }

    .nav-item-link:hover {
        color: var(--brand-green);
        background: var(--brand-light-green);
    }

    .blog-btn {
        background: var(--brand-light-green);
        color: var(--brand-green) !important;
        padding: 8px 20px;
        border-radius: 50px;
        font-weight: 700;
        text-decoration: none;
        transition: all 0.3s ease;
        border: 1px solid rgba(16, 185, 129, 0.1);
    }

    .blog-btn:hover {
        background: var(--brand-green);
        color: white !important;
        transform: scale(1.05);
    }

    /* --- New Bubbly Footer Styles --- */
    .footer-container {
        pointer-events: none;
    }

    .bubbly-footer {
        pointer-events: auto;
        background: rgba(255, 255, 255, 0.85);
        backdrop-filter: blur(10px);
        -webkit-backdrop-filter: blur(10px);
        border: 1px solid rgba(255, 255, 255, 0.5);
        border-radius: 100px;
        box-shadow: 0 -5px 25px rgba(0, 0, 0, 0.05);
        transition: all 0.4s ease;
    }

    .bubbly-footer:hover {
        background: rgba(255, 255, 255, 0.95);
        box-shadow: 0 -8px 30px rgba(16, 185, 129, 0.1);
    }

    .brand-accent {
        color: var(--brand-green);
    }

    .footer-pill-link {
        text-decoration: none;
        color: #6b7280;
        font-size: 0.85rem;
        font-weight: 600;
        padding: 6px 16px;
        border-radius: 50px;
        transition: all 0.3s ease;
        background: transparent;
    }

    .footer-pill-link:hover {
        color: var(--brand-green);
        background: var(--brand-light-green);
        transform: translateY(-2px);
    }

    /* Responsive adjustments for the bubbly layout */
    @media (max-width: 992px) {
        .bubbly-nav, .bubbly-footer {
            margin-left: 15px;
            margin-right: 15px;
            border-radius: 25px;
        }
    }

    @media (max-width: 768px) {
        .bubbly-footer {
            border-radius: 30px;
            text-align: center;
        }
    }
</style>