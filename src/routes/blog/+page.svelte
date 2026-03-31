<script lang="ts">
  import { base } from '$app/paths';
  import { fly, fade } from 'svelte/transition';

  const posts = [
    {
      href: '/blog/posts/post1',
      title: 'Why Radians Matter More Than Degrees',
      category: 'Mathematics',
      description: 'Discover why radians are the natural unit for calculus, trigonometry, and physics formulas.'
    },
    {
      href: '/blog/posts/post2',
      title: 'Understanding the Precise Formula',
      category: 'Technical',
      description: 'A clear breakdown of the mathematical relationship and why the ratio delivers exact results.'
    },
    {
      href: '/blog/posts/post3',
      title: 'Achieving 5-Decimal-Place Accuracy',
      category: 'Precision',
      description: 'Explore how floating-point precision and proper rounding ensure extremely accurate results.'
    },
    {
      href: '/blog/posts/post4',
      title: 'Live Bidirectional Conversion Explained',
      category: 'User Experience',
      description: 'How real-time updates work when typing in either field for a seamless user experience.'
    },
    {
      href: '/blog/posts/post5',
      title: 'Practical Engineering Applications',
      category: 'Physics',
      description: 'Real-world examples from rotational motion and waveforms to robotics and signal processing.'
    },
    {
      href: '/blog/posts/post6',
      title: 'Common Pitfalls with Angular Units',
      category: 'Guide',
      description: 'Avoid mistakes like forgetting the π factor or losing precision during repeated conversions.'
    },
    {
      href: '/blog/posts/post7',
      title: 'Tips for Using the Converter Effectively',
      category: 'Tips',
      description: 'Best practices for handling large values, negative angles, and partial inputs.'
    }
  ];
</script>

<svelte:head>
  <title>Blog | AxelBase Insights</title>
  <meta name="description" content="In-depth articles explaining the technical aspects of radians and degrees conversion." />
</svelte:head>

<div class="container py-5">
  <header class="text-center mb-5" in:fade={{ duration: 800 }}>
    <span class="badge rounded-pill px-3 py-2 mb-3 blog-badge">Resource Center</span>
    <h1 class="display-4 fw-bold mb-3" style="color: var(--brand-green)">
      AxelBase Blog
    </h1>
    <p class="lead text-muted mx-auto" style="max-width: 700px;">
      Deep dives into mathematics, engineering precision, and the technical logic behind our conversion tools.
    </p>
  </header>

  <div class="posts-grid">
    {#each posts as post, i}
      <div in:fly={{ y: 20, duration: 600, delay: i * 100 }}>
        <a href="{base}{post.href}" class="card bubbly-card h-100 text-decoration-none border-0">
          <div class="card-body d-flex flex-column p-4">
            <div class="d-flex justify-content-between align-items-center mb-3">
              <span class="category-tag">{post.category}</span>
              <i class="bi bi-arrow-up-right text-muted"></i>
            </div>
            
            <h3 class="post-title mb-3">{post.title}</h3>
            <p class="post-description flex-grow-1 mb-4">{post.description}</p>
            
            <div class="read-more-wrapper mt-auto">
              <span class="read-more-text">Read Article</span>
              <div class="read-more-line"></div>
            </div>
          </div>
        </a>
      </div>
    {/each}
  </div>
</div>

<style>
  /* Reuse variables from app.css or define locally for safety */
  .blog-badge {
    background: var(--brand-light-green);
    color: var(--brand-green);
    font-weight: 600;
    letter-spacing: 0.5px;
  }

  .posts-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
    gap: 2rem;
    padding-bottom: 5rem;
  }

  .category-tag {
    font-size: 0.75rem;
    font-weight: 700;
    text-transform: uppercase;
    color: var(--brand-green);
    background: rgba(16, 185, 129, 0.05);
    padding: 4px 12px;
    border-radius: 8px;
  }

  .post-title {
    font-size: 1.25rem;
    font-weight: 700;
    line-height: 1.4;
    color: #1f2937;
    transition: color 0.3s ease;
  }

  .post-description {
    color: #6b7280;
    font-size: 0.95rem;
    line-height: 1.6;
  }

  /* Interactive Hover Effects */
  .bubbly-card:hover .post-title {
    color: var(--brand-green);
  }

  .read-more-wrapper {
    display: inline-flex;
    align-items: center;
    gap: 10px;
  }

  .read-more-text {
    font-weight: 600;
    font-size: 0.9rem;
    color: var(--brand-green);
  }

  .read-more-line {
    height: 2px;
    width: 20px;
    background: var(--brand-green);
    transition: width 0.4s var(--transition-smooth);
    border-radius: 2px;
  }

  .bubbly-card:hover .read-more-line {
    width: 50px;
  }

  /* Responsive Adjustments */
  @media (max-width: 768px) {
    .posts-grid {
      grid-template-columns: 1fr;
    }
    
    .display-4 {
      font-size: 2.5rem;
    }
  }
</style>