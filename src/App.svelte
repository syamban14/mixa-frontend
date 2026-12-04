<script>
  import { onMount } from 'svelte';
  import Sidebar from './lib/Sidebar.svelte';
  import TopNav from './lib/TopNav.svelte';
  import Dashboard from './lib/Dashboard.svelte';
  import History from './lib/History.svelte';
  import Management from './lib/Management.svelte';
  import Config from './lib/Config.svelte';
  import Logs from './lib/Logs.svelte';
  import Backtest from './lib/Backtest.svelte';
  import Performance from './lib/Performance.svelte';
  import Login from './lib/Login.svelte';
  import AdminPanel from './lib/AdminPanel.svelte';
  import SuperAdmin from './lib/SuperAdmin.svelte';

  let isAuthenticated = $state(false);
  let viewMode = $state(localStorage.getItem('mixa_view_mode') || '3d');
  let officeBriefing = $state(null);
  let Office3DComponent = $state(null);
  let loading3DChunk = $state(false);
  let sseSource = null;

  let states = $state([]);
  let activeStates = $derived(states.filter(c => c.is_active));
  let loading = $state(true);
  let activeCoinIndex = $state(0);

  function setViewMode(mode) {
    viewMode = mode;
    localStorage.setItem('mixa_view_mode', mode);
  }

  $effect(() => {
    if (isAuthenticated && viewMode === '3d' && !Office3DComponent && !loading3DChunk) {
      loading3DChunk = true;
      import('./lib/TradingOffice3D.svelte')
        .then(mod => {
          Office3DComponent = mod.default;
        })
        .catch(err => {
          console.error('Gagal memuat modul 3D:', err);
        })
        .finally(() => {
          loading3DChunk = false;
        });
    }
  });
  
  $effect(() => {
    if (activeStates.length > 0 && activeCoinIndex >= activeStates.length) {
      activeCoinIndex = activeStates.length - 1;
    }
  });

  let activePage = $state('dashboard');

  async function fetchStatus() {
    try {
      const response = await fetch('/api/status');
      states = await response.json();
    } catch (e) {
      console.error('Gagal terhubung ke FastAPI backend', e);
    } finally {
      loading = false;
    }
  }

  async function fetchOfficeBriefing(overrideSnapshot = null) {
    if (overrideSnapshot) {
      officeBriefing = overrideSnapshot;
      return;
    }
    try {
      const res = await fetch('/api/office/briefing');
      if (res.ok) {
        officeBriefing = await res.json();
      }
    } catch (e) {
      console.error('Gagal mengambil briefing 3D office', e);
    }
  }

  function startOfficeStream() {
    if (sseSource) {
      sseSource.close();
      sseSource = null;
    }
    const token = localStorage.getItem('mixa_token');
    if (!token) return;
    try {
      sseSource = new EventSource(`/api/office/stream?token=${encodeURIComponent(token)}`);
      sseSource.onmessage = event => {
        try {
          const parsed = JSON.parse(event.data);
          if (parsed && !parsed.error) {
            officeBriefing = parsed;
          }
        } catch (err) {}
      };
      sseSource.onerror = () => {
        if (sseSource) {
          sseSource.close();
          sseSource = null;
        }
      };
    } catch (err) {}
  }

  onMount(() => {
    // Global fetch interceptor to append Auth token
    const originalFetch = window.fetch;
    window.fetch = async (...args) => {
      let [resource, config] = args;
      config = config || {};
      
      const token = localStorage.getItem('mixa_token');
      if (token && typeof resource === 'string' && resource.startsWith('/api/') && resource !== '/api/login') {
        config.headers = { ...config.headers, 'Authorization': `Bearer ${token}` };
      }
      
      const response = await originalFetch(resource, config);
      if (response.status === 401) {
        isAuthenticated = false;
        localStorage.removeItem('mixa_token');
        if (sseSource) {
          sseSource.close();
          sseSource = null;
        }
      }
      return response;
    };

    if (localStorage.getItem('mixa_token')) {
      isAuthenticated = true;
      fetchOfficeBriefing();
      startOfficeStream();
    }

    fetchStatus();
    const interval = setInterval(() => {
      if (isAuthenticated) {
        fetchStatus();
        if (!sseSource) fetchOfficeBriefing();
      }
    }, 10000);
    return () => {
      clearInterval(interval);
      if (sseSource) sseSource.close();
    };
  });
</script>

{#if !isAuthenticated}
  <Login onLogin={() => { isAuthenticated = true; fetchStatus(); fetchOfficeBriefing(); startOfficeStream(); }} />
{:else if viewMode === '3d'}
  {#if Office3DComponent}
    <Office3DComponent
      coins={activeStates}
      allCoins={states}
      bind:activeCoinIndex
      {officeBriefing}
      onSwitchTo2D={() => setViewMode('2d')}
      onRefreshBriefing={fetchOfficeBriefing}
    />
  {:else}
    <div class="w-screen h-screen bg-[#091122] flex flex-col items-center justify-center p-6 text-center">
      <div class="w-12 h-12 border-4 border-primary/30 border-t-primary rounded-full animate-spin mb-4"></div>
      <h2 class="text-lg font-bold text-on-surface">Menyiapkan Engine 3D Trading Office...</h2>
      <button
        onclick={() => setViewMode('2d')}
        class="mt-4 px-4 py-2 rounded-xl bg-white/10 hover:bg-white/15 text-xs font-bold text-on-surface-variant hover:text-white cursor-pointer"
      >
        Masuk ke 2D Classic
      </button>
    </div>
  {/if}
{:else}
  <div class="flex min-h-screen">
    <Sidebar bind:activePage />

    <main class="flex-1 ml-64 min-h-screen flex flex-col">
      <TopNav coins={activeStates} bind:activeCoinIndex bind:activePage onSwitchTo3D={() => setViewMode('3d')} />

      <div class="mt-16 p-6 space-y-4 flex-1">
        {#if loading}
          <div class="flex flex-col items-center justify-center h-[60vh]">
            <div class="w-12 h-12 border-4 border-primary/30 border-t-primary rounded-full animate-spin mb-4"></div>
            <h2 class="text-headline-md text-on-surface">Menghubungkan ke Mesin Utama...</h2>
            <p class="text-on-surface-variant mt-2">Pastikan FastAPI berjalan di <code class="text-primary">port 8000</code></p>
          </div>
        {:else if activePage === 'superadmin'}
          <SuperAdmin />
        {:else if activePage === 'admin'}
          <AdminPanel />
        {:else if states.length === 0}
          <div class="glass rounded-xl p-8 flex flex-col items-center justify-center h-[60vh]">
            <span class="material-symbols-outlined text-[64px] text-on-surface-variant mb-4">database</span>
            <h2 class="text-headline-md text-on-surface">Database Kosong</h2>
            <p class="text-on-surface-variant mt-2">Jalankan <code class="text-primary">python main.py</code> terlebih dahulu.</p>
          </div>
        {:else if activePage !== 'management' && activeStates.length === 0}
          <div class="glass rounded-xl p-8 flex flex-col items-center justify-center h-[60vh]">
            <span class="material-symbols-outlined text-[64px] text-tertiary mb-4">power_off</span>
            <h2 class="text-headline-md text-on-surface">Tidak Ada Koin Aktif</h2>
            <p class="text-on-surface-variant mt-2">Masuk ke menu <button class="text-primary font-bold hover:underline" onclick={() => activePage = 'management'}>Bot Management</button> untuk mengaktifkan koin.</p>
          </div>
        {:else}
          {#key `${activePage}-${activeStates[activeCoinIndex]?.symbol}`}
            {#if activePage === 'dashboard'}
              <Dashboard coin={activeStates[activeCoinIndex]} coins={activeStates} onRefreshStatus={fetchStatus} />
            {:else if activePage === 'history'}
              <History coin={activeStates[activeCoinIndex]} />
            {:else if activePage === 'management'}
              <Management coins={states} />
            {:else if activePage === 'config'}
              <Config />
            {:else if activePage === 'backtest'}
              <Backtest coins={states} />
            {:else if activePage === 'performance'}
              <Performance />
            {:else if activePage === 'logs'}
              <Logs />
            {/if}
          {/key}

          <div class="flex items-center justify-between px-2 pt-4 opacity-50">
            <div class="flex items-center gap-4 text-[10px] uppercase tracking-widest font-bold">
              <span class="flex items-center gap-1"><span class="w-1.5 h-1.5 rounded-full bg-primary"></span> System Online</span>
              <span>Exchange: Indodax</span>
              <span>API Status: Stable</span>
            </div>
            <div class="text-[10px] text-right">
              Last sync: {activeStates[activeCoinIndex]?.last_update
                ? new Date(activeStates[activeCoinIndex].last_update).toLocaleString('id-ID')
                : '-'} WIB
            </div>
          </div>
        {/if}
      </div>
    </main>
  </div>
{/if}
