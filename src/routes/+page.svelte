<script>
  const techStack = ['SvelteKit', 'Svelte 4', 'Vite 5', 'adapter-static'];
</script>

<svelte:head>
  <title>AfiaCloud — SvelteKit Template</title>
</svelte:head>

<div class="container">
  <div class="logo">🔥</div>
  <h1>SvelteKit on AfiaCloud</h1>
  <p class="subtitle">
    This SvelteKit application was statically built with adapter-static and deployed
    to AfiaCloud Hosting. Edit <code>src/routes/+page.svelte</code> to get started.
  </p>
  <div class="badge">
    <span class="dot"></span>
    Live on AfiaCloud
  </div>
  <div class="tech">
    {#each techStack as t}
      <span>{t}</span>
    {/each}
  </div>
</div>

<style>
  :global(*),
  :global(*::before),
  :global(*::after) { box-sizing: border-box; margin: 0; padding: 0; }
  :global(body) {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
    background: #0a0e1a; color: #e2e8f0; min-height: 100vh;
    display: flex; align-items: center; justify-content: center;
  }
  .container { text-align: center; padding: 2rem; max-width: 640px; }
  .logo { font-size: 3rem; margin-bottom: 1rem; }
  h1 {
    font-size: 2.5rem; font-weight: 800;
    background: linear-gradient(135deg, #ff3e00, #ff6d00, #ff9500);
    -webkit-background-clip: text; -webkit-text-fill-color: transparent;
    background-clip: text; margin-bottom: 0.75rem;
  }
  .subtitle { font-size: 1.125rem; color: #94a3b8; margin-bottom: 2rem; line-height: 1.6; }
  .subtitle :global(code) {
    background: rgba(255,255,255,0.1); padding: 0.15rem 0.4rem;
    border-radius: 4px; font-size: 0.9em;
  }
  .badge {
    display: inline-flex; align-items: center; gap: 0.5rem;
    background: rgba(255,62,0,0.1); border: 1px solid rgba(255,62,0,0.2);
    color: #ff3e00; padding: 0.5rem 1.25rem; border-radius: 9999px;
    font-size: 0.875rem; font-weight: 600;
  }
  .dot { width: 8px; height: 8px; background: #10b981; border-radius: 50%; animation: pulse 2s ease-in-out infinite; }
  .tech { margin-top: 2rem; display: flex; gap: 0.75rem; justify-content: center; flex-wrap: wrap; }
  .tech span {
    background: rgba(255,255,255,0.05); border: 1px solid rgba(255,255,255,0.1);
    padding: 0.375rem 0.875rem; border-radius: 8px; font-size: 0.8rem; color: #cbd5e1;
  }
  @keyframes pulse { 0%,100% { opacity: 1; } 50% { opacity: 0.4; } }
</style>
