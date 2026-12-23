<script>
  import { onMount } from 'svelte';
  import { createChart, CandlestickSeries } from 'lightweight-charts';

  let { coin, coins = [], onRefreshStatus = () => {} } = $props();

  let chartContainer = $state(null);
  let chart;
  let candleSeries;
  let initialBalance = $state(0);
  let isSyncingBalance = $state(false);
  let syncedOverride = $state(null);
  let openOrders = $state([]);
  let isLoadingOrders = $state(false);
  let cancellingOrderId = $state('');
  let orderFeedback = $state('');

  async function fetchOpenOrders(force = false) {
    if (isLoadingOrders) return;
    isLoadingOrders = true;
    try {
      const res = await fetch(`/api/orders/open?refresh=${force ? 'true' : 'false'}`);
      if (res.ok) {
        const data = await res.json();
        openOrders = Array.isArray(data.orders) ? data.orders : [];
      }
    } catch (e) {
      console.error('Gagal mengambil open orders Indodax:', e);
    } finally {
      isLoadingOrders = false;
    }
  }

  async function cancelOpenOrder(order) {
    if (!order || cancellingOrderId) return;
    cancellingOrderId = order.order_id;
    orderFeedback = '';
    try {
      const res = await fetch('/api/orders/cancel', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          order_id: order.order_id,
          symbol: order.symbol,
          side: order.side,
        }),
      });
      const data = await res.json();
      if (res.ok) {
        openOrders = Array.isArray(data.orders) ? data.orders : [];
        if (data.balance) syncedOverride = data.balance;
        orderFeedback = data.message || 'Order berhasil dibatalkan.';
        await onRefreshStatus();
      } else {
        orderFeedback = data.detail || 'Gagal membatalkan order.';
      }
    } catch (e) {
      orderFeedback = 'Koneksi gagal saat membatalkan order.';
    } finally {
      cancellingOrderId = '';
    }
  }

  async function syncBalance() {
    if (isSyncingBalance) return;
    isSyncingBalance = true;
    try {
      const res = await fetch('/api/balance/sync', { method: 'POST' });
      if (res.ok) {
        syncedOverride = await res.json();
        await onRefreshStatus();
      }
      await fetchOpenOrders(true);
    } catch (e) {
      console.error('Gagal sinkronisasi saldo Indodax:', e);
    } finally {
      isSyncingBalance = false;
    }
  }

  let activeOverride = $derived(
    syncedOverride && (syncedOverride.synced_at || 0) >= (coin?.balance_synced_at || 0)
      ? syncedOverride
      : null
  );

  // Saldo Koin Spesifik
  let specificCoinBalance = $derived.by(() => {
    if (!coin || !coin.balances) return 0;
    const koin_utama = coin.symbol.split('/')[0];
    return coin.balances?._total?.[koin_utama] ?? coin.balances[koin_utama] ?? 0;
  });

  let hasActivePosition = $derived(
    specificCoinBalance > 0 && coin?.entry_price > 0
  );

  // P&L per Koin
  let pnlPct = $derived(
    hasActivePosition
      ? ((coin.current_price - coin.entry_price) / coin.entry_price) * 100
      : 0
  );

  // Global Portfolio (gunakan valuasi live Indodax dari backend agar sinkron dengan aplikasi Indodax)
  let totalAsset = $derived.by(() => {
    if (typeof activeOverride?.total_asset_idr === 'number') return activeOverride.total_asset_idr;
    if (typeof coin?.portfolio_total_asset_idr === 'number') return coin.portfolio_total_asset_idr;
    if (typeof coins[0]?.portfolio_total_asset_idr === 'number') return coins[0].portfolio_total_asset_idr;
    if (!coins || coins.length === 0) return 0;
    let idr = coins[0].balances?._total?.IDR ?? coins[0].balances?.IDR ?? 0;
    let cryptoValue = 0;
    for (const c of coins) {
      const koin_utama = c.symbol.split('/')[0];
      const crypto_amt = c.balances?._total?.[koin_utama] ?? c.balances?.[koin_utama] ?? 0;
      cryptoValue += crypto_amt * c.current_price;
    }
    return idr + cryptoValue;
  });

  let globalPnlPct = $derived(
    initialBalance > 0 
      ? ((totalAsset - initialBalance) / initialBalance) * 100 
      : 0
  );

  let globalPnlIdr = $derived(
    totalAsset - initialBalance
  );

  // Saldo IDR bebas & tertahan di open order
  let idrBalance = $derived.by(() => {
    if (typeof activeOverride?.idr_free === 'number') return activeOverride.idr_free;
    if (typeof coin?.idr_free === 'number') return coin.idr_free;
    if (!coin || !coin.balances) return 0;
    return coin.balances['IDR'] || 0;
  });

  let idrUsed = $derived.by(() => {
    if (typeof activeOverride?.idr_used === 'number') return activeOverride.idr_used;
    if (typeof coin?.idr_used === 'number') return coin.idr_used;
    return coin?.balances?._used?.IDR || 0;
  });

  let coinPnlIdr = $derived(
    hasActivePosition
      ? specificCoinBalance * (coin.current_price - coin.entry_price)
      : 0
  );

  onMount(async () => {
    fetchOpenOrders(false);
    try {
      const res = await fetch('/api/config');
      if (res.ok) {
        const data = await res.json();
        initialBalance = data.initial_balance || 0;
      }
    } catch (e) {
      console.error(e);
    }
    if (!chartContainer) return;

    // === LIGHTWEIGHT CHARTS v5 INIT ===
    chart = createChart(chartContainer, {
      width: chartContainer.clientWidth,
      height: 300,
      layout: {
        background: { type: 'solid', color: 'transparent' },
        textColor: '#dae2fd',
        fontFamily: "'Geist', monospace",
        fontSize: 11,
      },
      grid: {
        vertLines: { color: 'rgba(255,255,255,0.05)' },
        horzLines: { color: 'rgba(255,255,255,0.05)' },
      },
      crosshair: {
        mode: 0,
        vertLine: { color: '#4edea3', width: 1, style: 2, labelBackgroundColor: '#171f33' },
        horzLine: { color: '#4edea3', width: 1, style: 2, labelBackgroundColor: '#171f33' },
      },
      timeScale: {
        timeVisible: true,
        secondsVisible: false,
        borderColor: 'rgba(255,255,255,0.05)',
      },
      rightPriceScale: {
        borderColor: 'rgba(255,255,255,0.05)',
      },
    });

    // v5: addSeries(CandlestickSeries, options)
    candleSeries = chart.addSeries(CandlestickSeries, {
      upColor: '#4edea3',
      downColor: '#ffb3ad',
      borderVisible: false,
      wickUpColor: '#4edea3',
      wickDownColor: '#ffb3ad',
    });

    // Fetch OHLCV data dari FastAPI
    try {
      const symbolPath = coin.symbol.replace('/', '%2F');
      const response = await fetch(`/api/chart/${symbolPath}`);
      const data = await response.json();

      if (data && data.length > 0) {
        const chartData = data
          .map(d => {
            // Timestamp dari database sudah dalam bentuk WIB.
            // Agar chart menampilkan waktu WIB, kita parse seolah-olah itu UTC (tambahkan 'Z')
            // sehingga Lightweight Charts (yang default-nya merender dalam UTC)
            // akan merender angka jam/menit persis seperti di database.
            const isoString = d.timestamp.replace(' ', 'T') + 'Z';
            const ts = Math.floor(new Date(isoString).getTime() / 1000);
            return { time: ts, open: d.open, high: d.high, low: d.low, close: d.close };
          })
          .sort((a, b) => a.time - b.time);

        candleSeries.setData(chartData);
        chart.timeScale().fitContent();
      }
    } catch (e) {
      console.error('Gagal memuat data chart:', e);
    }

    const handleResize = () => chart.applyOptions({ width: chartContainer.clientWidth });
    window.addEventListener('resize', handleResize);
    return () => {
      window.removeEventListener('resize', handleResize);
      chart.remove();
    };
  });
</script>

<!-- STITCH LAYOUT: 12-col Bento Grid -->
<div class="grid grid-cols-12 gap-4">
  <!-- Summary Card (4 cols) -->
  <div class="col-span-12 lg:col-span-4 glass rounded-xl p-5 flex flex-col justify-between overflow-hidden relative group bg-gradient-holographic animate-glow-pulse">
    
    {#if coin?.cooldown_remaining_minutes > 0}
      <div class="absolute inset-0 bg-background/50 backdrop-blur-[2px] z-20 flex flex-col items-center justify-center pointer-events-none">
        <div class="bg-secondary/10 border-[3px] border-secondary text-secondary px-6 py-3 rounded-xl transform -rotate-12 shadow-[0_0_20px_rgba(var(--color-secondary),0.3)] backdrop-blur-md flex flex-col items-center">
           <span class="font-black text-2xl tracking-widest uppercase">REHAT BELI</span>
           <span class="text-sm font-bold mt-1">Sisa: {coin.cooldown_remaining_minutes} Menit</span>
        </div>
      </div>
    {/if}

    <div class="relative z-10">
      <div class="flex justify-between items-start mb-4">
        <p class="text-label-mono text-on-surface-variant uppercase tracking-wider">Total Aset Portfolio</p>
        <div class="flex items-center gap-1.5">
          <button
            type="button"
            onclick={syncBalance}
            disabled={isSyncingBalance}
            title="Sinkronkan Saldo Indodax"
            class="w-7 h-7 rounded-lg bg-white/5 hover:bg-primary/20 border border-white/10 hover:border-primary/40 flex items-center justify-center text-on-surface-variant hover:text-primary transition-colors cursor-pointer disabled:opacity-50"
          >
            <span class="material-symbols-outlined text-[16px] {isSyncingBalance ? 'animate-spin' : ''}">sync</span>
          </button>
          <span class="material-symbols-outlined text-primary text-xl">account_balance_wallet</span>
        </div>
      </div>
      <h2 class="text-[32px] font-black text-on-surface font-sans text-gradient-primary">
        Rp {Math.round(totalAsset).toLocaleString('id-ID')}
      </h2>
      
      <div class="flex flex-col gap-3 mt-4">
        <div class="grid grid-cols-2 gap-2 text-[12px] bg-black/20 p-3 rounded-lg border border-white/5">
          <div>
            <span class="text-on-surface-variant block mb-1">Modal Awal</span>
            <span class="font-bold">Rp {initialBalance.toLocaleString('id-ID')}</span>
          </div>
          <div>
            <span class="text-on-surface-variant block mb-1">Sisa Saldo IDR</span>
            <span class="font-bold text-primary">Rp {Math.round(idrBalance).toLocaleString('id-ID')}</span>
            {#if idrUsed > 0}
              <span class="block text-[10px] text-amber-400 font-mono mt-0.5">Tertahan Order: Rp {Math.round(idrUsed).toLocaleString('id-ID')}</span>
            {/if}
          </div>
        </div>

        <div class="grid grid-cols-2 gap-2 text-[12px] bg-black/20 p-3 rounded-lg border border-white/5">
          <div>
            <span class="text-on-surface-variant block mb-1">Harga Beli (Entry)</span>
            <span class="font-bold text-tertiary">
              {hasActivePosition ? 'Rp ' + coin.entry_price.toLocaleString('id-ID') : '-'}
            </span>
          </div>
          <div>
            <span class="text-on-surface-variant block mb-1">Saldo Koin ({coin.symbol.split('/')[0]})</span>
            <span class="font-bold text-tertiary">{specificCoinBalance > 0 ? specificCoinBalance : '-'}</span>
          </div>
        </div>

        <div class="flex flex-col gap-4 mt-2">
          <!-- Global PnL -->
          <div class="flex items-center justify-between border-b border-white/5 pb-2">
            <span class="text-on-surface-variant text-[12px]">Global P&L</span>
            <div class="flex items-center gap-2">
              {#if globalPnlPct >= 0}
                <span class="text-[12px] font-bold text-primary">
                  +Rp {globalPnlIdr.toLocaleString('id-ID')}
                </span>
                <span class="flex items-center text-primary bg-primary/10 px-2 py-0.5 rounded text-[12px] font-bold">
                  <span class="material-symbols-outlined text-[14px]">public</span>
                  +{globalPnlPct.toFixed(2)}%
                </span>
              {:else}
                <span class="text-[12px] font-bold text-secondary">
                  Rp {globalPnlIdr.toLocaleString('id-ID')}
                </span>
                <span class="flex items-center text-secondary bg-secondary/10 px-2 py-0.5 rounded text-[12px] font-bold">
                  <span class="material-symbols-outlined text-[14px]">public</span>
                  {globalPnlPct.toFixed(2)}%
                </span>
              {/if}
            </div>
          </div>

          <!-- Specific Coin PnL -->
          <div class="flex items-center justify-between">
            <span class="text-on-surface-variant text-[12px]">{coin.symbol.split('/')[0]} P&L</span>
            <div class="flex items-center gap-2">
              {#if hasActivePosition}
                {#if pnlPct >= 0}
                  <span class="text-[12px] font-bold text-primary">
                    +Rp {coinPnlIdr.toLocaleString('id-ID')}
                  </span>
                  <span class="flex items-center text-primary bg-primary/10 px-2 py-0.5 rounded text-[12px] font-bold">
                    <span class="material-symbols-outlined text-[14px]">trending_up</span>
                    +{pnlPct.toFixed(2)}%
                  </span>
                {:else}
                  <span class="text-[12px] font-bold text-secondary">
                    Rp {coinPnlIdr.toLocaleString('id-ID')}
                  </span>
                  <span class="flex items-center text-secondary bg-secondary/10 px-2 py-0.5 rounded text-[12px] font-bold">
                    <span class="material-symbols-outlined text-[14px]">trending_down</span>
                    {pnlPct.toFixed(2)}%
                  </span>
                {/if}
              {:else}
                <span class="flex items-center text-on-surface-variant bg-on-surface-variant/10 px-2 py-0.5 rounded text-[12px] font-bold">
                  -
                </span>
              {/if}
            </div>
          </div>
        </div>
      </div>
    </div>
    {#if coin?.is_maintenance}
      <div class="mt-4 px-3 py-2 rounded-lg border border-amber-400/40 bg-amber-500/10 text-amber-300 text-xs font-bold flex items-center gap-2 relative z-10">
        <span class="material-symbols-outlined text-[16px]">engineering</span>
        <span>MAINTENANCE (INDODAX) — Eksekusi {coin.symbol} ditunda otomatis hingga normal.</span>
      </div>
    {/if}
    <div class="mt-6 flex justify-between items-center relative z-10">
      <div class="text-center px-4 py-2 bg-white/5 rounded-lg border {coin.signal === 'BUY' ? 'border-primary/50 shadow-[0_0_10px_rgba(78,222,163,0.3)]' : coin.signal === 'SELL' ? 'border-secondary/50 shadow-[0_0_10px_rgba(255,179,173,0.3)]' : 'border-white/5'} transition-all">
        <p class="text-[10px] text-on-surface-variant font-bold uppercase">Sinyal</p>
        <p class="text-data-numeric text-lg {coin.signal === 'BUY' ? 'text-primary drop-shadow-[0_0_5px_rgba(78,222,163,0.8)]' : coin.signal === 'SELL' ? 'text-secondary drop-shadow-[0_0_5px_rgba(255,179,173,0.8)]' : 'text-on-surface'}">{coin.signal || 'HOLD'}</p>
      </div>
      <div class="text-center px-4 py-2 bg-white/5 rounded-lg border border-white/5">
        <p class="text-[10px] text-on-surface-variant font-bold uppercase">Mode</p>
        <p class="text-data-numeric text-lg">{coin.mode || 'AUTO'}</p>
      </div>
      <div class="text-center px-4 py-2 bg-white/5 rounded-lg border border-white/5">
        <p class="text-[10px] text-on-surface-variant font-bold uppercase">Pair</p>
        <p class="text-data-numeric text-lg text-primary">{coin.symbol}</p>
      </div>
    </div>
  </div>

  <!-- Main Chart (8 cols) -->
  <div class="col-span-12 lg:col-span-8 glass rounded-xl p-5 flex flex-col">
    <div class="flex justify-between items-center mb-4">
      <div>
        <h3 class="text-headline-sm">Candlestick Chart</h3>
        <p class="text-xs text-on-surface-variant">Real-time {coin.symbol} price action (15M)</p>
      </div>
    </div>
    <div bind:this={chartContainer} class="w-full h-[300px]"></div>
  </div>
</div>

<!-- MIXA AI Insight Section -->
<div class="grid grid-cols-12 gap-4 mt-4">
  <div class="col-span-12 lg:col-span-9 space-y-4">
    <div class="flex justify-between items-center">
      <h3 class="text-headline-sm flex items-center gap-2">
        <span class="material-symbols-outlined text-primary">smart_toy</span>
        Analisis MIXA AI
      </h3>
    </div>
    <div class="glass rounded-xl p-5 border-t-2 {coin.mixa_insight && (coin.mixa_insight.toLowerCase().includes('gagal') || coin.mixa_insight.toLowerCase().includes('error')) ? 'border-error' : 'border-primary'} relative overflow-hidden">
      <!-- Decorate background with subtle matrix/terminal vibe -->
      <div class="absolute inset-0 bg-[url('data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSI0IiBoZWlnaHQ9IjQiPjxyZWN0IHdpZHRoPSI0IiBoZWlnaHQ9IjQiIGZpbGw9IiNmZmYiIGZpbGwtb3BhY2l0eT0iMC4wMiIvPjwvc3ZnPg==')] opacity-50"></div>
      <p class="text-body-md leading-relaxed font-mono relative z-10 {coin.mixa_insight && (coin.mixa_insight.toLowerCase().includes('gagal') || coin.mixa_insight.toLowerCase().includes('error')) ? 'text-error' : 'text-primary/90'}">
        {#key coin.mixa_insight}
          <span class="inline-block animate-typing border-r-2 {coin.mixa_insight && (coin.mixa_insight.toLowerCase().includes('gagal') || coin.mixa_insight.toLowerCase().includes('error')) ? 'border-error' : 'border-primary'} pr-1">{coin.mixa_insight || 'Menunggu inisialisasi MIXA AI...'}</span>
        {/key}
      </p>
    </div>
  </div>

  <div class="col-span-12 lg:col-span-3">
    <div class="glass rounded-xl p-5 h-full flex flex-col">
      <h3 class="text-headline-sm mb-4 flex items-center gap-2">
        <span class="material-symbols-outlined text-secondary">insights</span>
        Status
      </h3>
      <div class="space-y-4 flex-1">
        <div class="p-3 bg-surface-container rounded-lg border border-white/5">
          <div class="flex justify-between items-center">
            <div>
              <p class="font-bold leading-none text-sm">Pembaruan</p>
              <p class="text-[10px] text-on-surface-variant text-label-mono mt-1">
                {coin.last_update ? new Date(coin.last_update).toLocaleString('id-ID') : '-'}
              </p>
            </div>
            <span class="w-2 h-2 rounded-full bg-primary animate-pulse"></span>
          </div>
        </div>
        <div class="p-3 bg-surface-container rounded-lg border border-white/5">
          <p class="text-[10px] text-on-surface-variant uppercase mb-1">Harga Entry</p>
          <p class="text-data-numeric">
            {hasActivePosition ? 'Rp ' + coin.entry_price.toLocaleString('id-ID') : 'Standby'}
          </p>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- Live Open Orders Indodax Panel -->
<div class="mt-4 glass rounded-xl p-5 border border-white/10">
  <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
    <div class="flex items-center gap-2">
      <span class="material-symbols-outlined text-tertiary text-[20px]">receipt_long</span>
      <h3 class="text-headline-sm">Live Open Orders Indodax</h3>
      <span class="px-2 py-0.5 rounded-full text-[11px] font-mono font-bold {openOrders.length > 0 ? 'bg-amber-500/20 text-amber-300 border border-amber-400/30' : 'bg-white/5 text-on-surface-variant'}">
        {openOrders.length} Aktif
      </span>
    </div>
    <button
      type="button"
      onclick={() => fetchOpenOrders(true)}
      disabled={isLoadingOrders}
      class="px-3 py-1.5 rounded-lg bg-white/5 hover:bg-primary/20 border border-white/10 hover:border-primary/40 text-xs font-bold text-on-surface-variant hover:text-primary flex items-center gap-1.5 cursor-pointer disabled:opacity-50"
    >
      <span class="material-symbols-outlined text-[15px] {isLoadingOrders ? 'animate-spin' : ''}">refresh</span>
      Segarkan Orders
    </button>
  </div>

  {#if orderFeedback}
    <p class="mb-3 text-xs font-mono text-primary bg-primary/10 border border-primary/25 rounded-lg px-3 py-2">{orderFeedback}</p>
  {/if}

  {#if openOrders.length === 0}
    <p class="text-xs text-on-surface-variant font-mono">
      {isLoadingOrders ? 'Memeriksa daftar open orders di Indodax...' : 'Tidak ada Limit Order BUY/SELL yang sedang mengantre di Indodax.'}
    </p>
  {:else}
    <div class="overflow-x-auto">
      <table class="w-full text-left border-collapse text-xs">
        <thead>
          <tr class="border-b border-white/10 text-[10px] font-mono uppercase text-on-surface-variant">
            <th class="py-2 pr-3">Sisi</th>
            <th class="py-2 pr-3">Pair</th>
            <th class="py-2 pr-3">Harga Limit</th>
            <th class="py-2 pr-3">Sisa Nominal</th>
            <th class="py-2 pr-3">Umur / Auto-Cancel</th>
            <th class="py-2 text-right">Aksi</th>
          </tr>
        </thead>
        <tbody class="divide-y divide-white/5 font-mono">
          {#each openOrders as ord}
            <tr>
              <td class="py-2.5 pr-3">
                <span class="px-2 py-0.5 rounded font-bold text-[10px] {ord.side === 'BUY' ? 'bg-primary/20 text-primary' : 'bg-secondary/20 text-secondary'}">
                  {ord.side}
                </span>
              </td>
              <td class="py-2.5 pr-3 font-bold text-on-surface">{ord.symbol}</td>
              <td class="py-2.5 pr-3">Rp {Number(ord.price || 0).toLocaleString('id-ID')}</td>
              <td class="py-2.5 pr-3 text-tertiary">Rp {Math.round(ord.remaining_idr || ord.total_idr || 0).toLocaleString('id-ID')}</td>
              <td class="py-2.5 pr-3 text-on-surface-variant">
                {ord.age_minutes}m / {ord.auto_cancel_limit_min}m
              </td>
              <td class="py-2.5 text-right">
                <button
                  type="button"
                  onclick={() => cancelOpenOrder(ord)}
                  disabled={cancellingOrderId === ord.order_id}
                  class="px-2.5 py-1 rounded-lg bg-error/15 hover:bg-error/30 border border-error/30 text-error text-[11px] font-bold cursor-pointer disabled:opacity-50"
                >
                  {cancellingOrderId === ord.order_id ? 'Membatalkan...' : 'Batalkan'}
                </button>
              </td>
            </tr>
          {/each}
        </tbody>
      </table>
    </div>
  {/if}
</div>
