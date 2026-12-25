<script>
  let { coin } = $props();

  let history = $state([]);
  let summary = $state(null);
  let loading = $state(true);
  let filterType = $state('All');

  function formatSignedRp(val) {
    const n = Number(val || 0);
    if (!Number.isFinite(n)) return 'Rp 0';
    const absStr = Math.round(Math.abs(n)).toLocaleString('id-ID');
    if (n > 0) return `+Rp ${absStr}`;
    if (n < 0) return `-Rp ${absStr}`;
    return 'Rp 0';
  }

  function formatPriceRp(val) {
    const n = Number(val);
    if (!Number.isFinite(n) || n <= 0) return '-';
    if (n < 1000) return `Rp ${n.toLocaleString('id-ID', { maximumFractionDigits: 2 })}`;
    return `Rp ${Math.round(n).toLocaleString('id-ID')}`;
  }

  let showManualForm = $state(false);
  let manualNominal = $state('');
  let manualPrice = $state('');
  let isSavingManual = $state(false);
  let manualFeedback = $state('');
  let manualFeedbackIsError = $state(false);

  let filteredHistory = $derived(
    filterType === 'All'
      ? history
      : history.filter(h => (h.action || '').toUpperCase().startsWith(filterType.toUpperCase()))
  );

  async function loadHistory(sym) {
    if (!sym) {
      history = [];
      summary = null;
      loading = false;
      return;
    }
    loading = true;
    try {
      const symbolPath = sym.replace('/', '%2F');
      const [histRes, sumRes] = await Promise.all([
        fetch(`/api/history/${symbolPath}`),
        fetch(`/api/history-summary?symbol=${encodeURIComponent(sym)}`),
      ]);
      if (histRes.ok) {
        history = await histRes.json();
      } else {
        history = [];
      }
      if (sumRes.ok) {
        summary = await sumRes.json();
      }
    } catch (e) {
      console.error('Gagal memuat riwayat:', e);
      history = [];
    } finally {
      loading = false;
    }
  }

  $effect(() => {
    const sym = coin?.symbol;
    manualFeedback = '';
    manualFeedbackIsError = false;
    loadHistory(sym);
  });

  async function submitManualSell(e) {
    e.preventDefault();
    const nom = Number(String(manualNominal).replace(/[^0-9.]/g, ''));
    const pr = manualPrice !== '' ? Number(String(manualPrice).replace(/[^0-9.]/g, '')) : null;
    if (!Number.isFinite(nom) || nom <= 0) {
      manualFeedbackIsError = true;
      manualFeedback = 'Masukkan nominal IDR yang valid (> 0).';
      return;
    }
    isSavingManual = true;
    manualFeedback = '';
    manualFeedbackIsError = false;
    try {
      const res = await fetch('/api/history/manual', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          symbol: coin.symbol,
          action: 'SELL',
          nominal_idr: nom,
          price: pr && Number.isFinite(pr) && pr > 0 ? pr : null,
        }),
      });
      const data = await res.json().catch(() => ({}));
      if (res.ok) {
        manualFeedbackIsError = false;
        manualFeedback = data.message || 'Penjualan manual berhasil disinkronkan.';
        manualNominal = '';
        manualPrice = '';
        showManualForm = false;
        await loadHistory(coin.symbol);
      } else {
        manualFeedbackIsError = true;
        manualFeedback = data.detail || `Gagal menyimpan transaksi manual (HTTP ${res.status}).`;
      }
    } catch (err) {
      manualFeedbackIsError = true;
      manualFeedback = 'Gagal menghubungi server backend.';
    } finally {
      isSavingManual = false;
    }
  }
</script>

<div class="space-y-4">
  <div class="flex flex-col md:flex-row justify-between items-start md:items-end gap-4">
    <div>
      <h2 class="text-headline-md text-on-surface">Transaction History</h2>
      <p class="text-on-surface-variant text-body-sm mt-1">Untung/rugi setiap penjualan dihitung dari Harga Beli Aktual vs Harga Jual (bukan saldo global).</p>
    </div>
    <button
      type="button"
      onclick={() => { showManualForm = !showManualForm; manualFeedback = ''; }}
      class="px-4 py-2 rounded-lg text-xs font-bold border border-primary/40 bg-primary/10 text-primary hover:bg-primary/20 transition-colors flex items-center gap-1.5"
    >
      <span class="material-symbols-outlined text-[16px]">edit_note</span>
      {showManualForm ? 'Tutup Form' : 'Catat / Sesuaikan Jual Manual'}
    </button>
  </div>

  {#if manualFeedback}
    <div class="p-3 rounded-xl border text-xs font-mono {manualFeedbackIsError ? 'bg-[#ffb4ab]/10 border-[#ffb4ab]/30 text-[#ffb4ab]' : 'bg-primary/10 border-primary/30 text-primary'}">
      {manualFeedback}
    </div>
  {/if}

  {#if showManualForm}
    <form onsubmit={submitManualSell} class="glass p-4 rounded-xl border border-primary/25 space-y-3">
      <div class="text-xs font-bold text-on-surface uppercase tracking-wider">
        Sesuaikan Penjualan Manual Indodax ({coin.symbol})
      </div>
      <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 items-end">
        <div>
          <label for="manual-nominal" class="block text-[10px] uppercase tracking-wider text-on-surface-variant font-bold mb-1">Nominal Diterima (IDR)</label>
          <input
            id="manual-nominal"
            type="number"
            min="1"
            step="any"
            required
            bind:value={manualNominal}
            placeholder="Misal: 40439"
            class="w-full bg-background border border-white/10 rounded-lg px-3 py-2 text-sm text-on-surface font-mono focus:outline-none focus:border-primary"
          />
        </div>
        <div>
          <label for="manual-price" class="block text-[10px] uppercase tracking-wider text-on-surface-variant font-bold mb-1">Harga Eksekusi (IDR, opsional)</label>
          <input
            id="manual-price"
            type="number"
            min="0"
            step="any"
            bind:value={manualPrice}
            placeholder="Kosong = harga pasar saat ini"
            class="w-full bg-background border border-white/10 rounded-lg px-3 py-2 text-sm text-on-surface font-mono focus:outline-none focus:border-primary"
          />
        </div>
        <button
          type="submit"
          disabled={isSavingManual}
          class="bg-primary text-on-primary px-4 py-2 rounded-lg text-xs font-bold hover:bg-primary/90 transition-colors disabled:opacity-50"
        >
          {isSavingManual ? 'Menyimpan...' : 'Simpan & Sinkronkan'}
        </button>
      </div>
      <p class="text-[11px] text-on-surface-variant">
        Jika riwayat jual manual sudah terdeteksi otomatis dalam 24 jam terakhir, data tersebut akan diperbarui (tidak duplikat) dan sinyal {coin.symbol} di-reset ke HOLD.
      </p>
    </form>
  {/if}

  <!-- Ringkasan Profit Rupiah Harian & Total -->
  {#if summary}
    <div class="grid grid-cols-1 md:grid-cols-3 gap-3">
      <div class="glass p-4 rounded-xl border border-white/10">
        <p class="text-[10px] uppercase tracking-wider text-on-surface-variant font-bold">Profit Terealisasi Hari Ini</p>
        <p class="text-xl font-mono font-black mt-1 {(summary.today_pnl_idr || 0) >= 0 ? 'text-primary' : 'text-secondary'}">
          {formatSignedRp(summary.today_pnl_idr)}
        </p>
        <p class="text-[11px] text-on-surface-variant mt-1">
          {summary.today_trades} jual ({summary.today_wins} win / {summary.today_losses} loss) • {coin.symbol}: {formatSignedRp(summary.coin_today_pnl_idr)}
        </p>
      </div>
      <div class="glass p-4 rounded-xl border border-white/10">
        <p class="text-[10px] uppercase tracking-wider text-on-surface-variant font-bold">Total Profit {coin.symbol}</p>
        <p class="text-xl font-mono font-black mt-1 {(summary.coin_total_pnl_idr || 0) >= 0 ? 'text-primary' : 'text-secondary'}">
          {formatSignedRp(summary.coin_total_pnl_idr)}
        </p>
        <p class="text-[11px] text-on-surface-variant mt-1">
          {summary.coin_total_trades} transaksi jual selesai
        </p>
      </div>
      <div class="glass p-4 rounded-xl border border-white/10">
        <p class="text-[10px] uppercase tracking-wider text-on-surface-variant font-bold">Total Profit Portofolio</p>
        <p class="text-xl font-mono font-black mt-1 {(summary.total_pnl_idr || 0) >= 0 ? 'text-primary' : 'text-secondary'}">
          {formatSignedRp(summary.total_pnl_idr)}
        </p>
        <p class="text-[11px] text-on-surface-variant mt-1">
          Win Rate {summary.win_rate_pct}% ({summary.total_wins}/{summary.total_trades} jual)
        </p>
      </div>
    </div>

    {#if summary.daily_breakdown && summary.daily_breakdown.length > 0}
      <div class="glass p-3 rounded-xl border border-white/10">
        <div class="text-[10px] uppercase tracking-wider text-on-surface-variant font-bold mb-2">
          Ringkasan Harian (7 Hari Aktif Terakhir)
        </div>
        <div class="flex flex-wrap gap-2">
          {#each summary.daily_breakdown as d (d.date)}
            <div class="px-3 py-1.5 rounded-lg border text-xs font-mono {d.pnl_idr >= 0 ? 'bg-primary/10 border-primary/25 text-primary' : 'bg-secondary/10 border-secondary/25 text-secondary'}">
              <span class="opacity-80">{d.date}:</span>
              <span class="font-bold ml-1">{formatSignedRp(d.pnl_idr)}</span>
              <span class="opacity-70 ml-1">({d.trades}x)</span>
            </div>
          {/each}
        </div>
      </div>
    {/if}
  {/if}

  <!-- Filter Bar -->
  <div class="glass p-4 rounded-xl flex flex-wrap gap-4 items-center">
    <div class="flex flex-col gap-1">
      <span class="text-[10px] uppercase tracking-wider text-on-surface-variant font-bold ml-1">Type</span>
      <div class="flex bg-surface-container-lowest p-1 rounded-lg border border-white/5">
        {#each ['All', 'Buy', 'Sell'] as type}
          <button
            class="px-4 py-1.5 rounded-md text-xs font-bold transition-colors
              {filterType === type
                ? 'bg-primary text-on-primary'
                : 'text-on-surface-variant hover:text-on-surface'}"
            onclick={() => filterType = type}
          >{type}</button>
        {/each}
      </div>
    </div>
  </div>

  <!-- Table -->
  <div class="glass rounded-xl overflow-hidden border border-white/10">
    <div class="overflow-x-auto">
      <table class="w-full text-left border-collapse min-w-[700px]">
        <thead>
          <tr class="bg-surface-container-high border-b border-white/10">
            <th class="px-4 py-4 text-label-mono text-on-surface-variant uppercase tracking-wider">Date / Time</th>
            <th class="px-4 py-4 text-label-mono text-on-surface-variant uppercase tracking-wider">Type</th>
            <th class="px-4 py-4 text-label-mono text-on-surface-variant uppercase tracking-wider">Pair</th>
            <th class="px-4 py-4 text-label-mono text-on-surface-variant uppercase tracking-wider text-right">Harga Eksekusi / Beli</th>
            <th class="px-4 py-4 text-label-mono text-on-surface-variant uppercase tracking-wider text-right">Nilai Transaksi</th>
            <th class="px-4 py-4 text-label-mono text-on-surface-variant uppercase tracking-wider text-center">Untung / Rugi</th>
            <th class="px-4 py-4 text-label-mono text-on-surface-variant uppercase tracking-wider text-center">Status</th>
          </tr>
        </thead>
        <tbody class="divide-y divide-white/5">
          {#if loading}
            {#each Array(5) as _}
              <tr class="zebra-stripe">
                <td class="px-4 py-4"><div class="h-4 w-24 bg-white/5 rounded animate-pulse"></div></td>
                <td class="px-4 py-4"><div class="h-6 w-12 bg-white/5 rounded animate-pulse"></div></td>
                <td class="px-4 py-4"><div class="h-4 w-20 bg-white/5 rounded animate-pulse"></div></td>
                <td class="px-4 py-4"><div class="h-4 w-20 bg-white/5 rounded animate-pulse ml-auto"></div></td>
                <td class="px-4 py-4"><div class="h-4 w-16 bg-white/5 rounded animate-pulse ml-auto"></div></td>
                <td class="px-4 py-4"><div class="h-4 w-16 bg-white/5 rounded animate-pulse mx-auto"></div></td>
                <td class="px-4 py-4"><div class="h-6 w-20 bg-white/5 rounded-full animate-pulse mx-auto"></div></td>
              </tr>
            {/each}
          {:else if filteredHistory.length === 0}
            <tr>
              <td colspan="7" class="px-4 py-12 text-center text-on-surface-variant">
                Belum ada transaksi untuk {coin.symbol}.
              </td>
            </tr>
          {:else}
            {#each filteredHistory as h (h.id)}
              <tr class="zebra-stripe transition-colors group">
                <td class="px-4 py-4">
                  <div class="text-data-numeric text-on-surface">
                    {h.timestamp ? new Date(h.timestamp).toLocaleDateString('id-ID') : '-'}
                  </div>
                  <div class="text-label-mono text-[10px] text-on-surface-variant">
                    {h.timestamp ? new Date(h.timestamp).toLocaleTimeString('id-ID') : ''} WIB
                  </div>
                </td>
                <td class="px-4 py-4">
                  {#if (h.action || '').toUpperCase().startsWith('BUY')}
                    <span class="text-xs font-bold py-1 px-2.5 rounded bg-primary/10 text-primary border border-primary/20">{h.action}</span>
                  {:else}
                    <span class="text-xs font-bold py-1 px-2.5 rounded bg-secondary-container/10 text-secondary border border-secondary/20">{h.action}</span>
                  {/if}
                </td>
                <td class="px-4 py-4">
                  <span class="text-data-numeric text-on-surface">{h.symbol}</span>
                </td>
                <td class="px-4 py-4 text-right">
                  {#if (h.action || '').toUpperCase().startsWith('SELL')}
                    <div class="text-data-numeric text-on-surface">Jual: Rp {h.price?.toLocaleString('id-ID')}</div>
                    {#if h.buy_price != null}
                      <div class="text-[10px] font-mono text-on-surface-variant">Beli: {formatPriceRp(h.buy_price)}</div>
                    {/if}
                  {:else}
                    <span class="text-data-numeric text-on-surface">Rp {h.price?.toLocaleString('id-ID')}</span>
                  {/if}
                </td>
                <td class="px-4 py-4 text-right">
                  <div class="text-data-numeric">{h.nominal}</div>
                  {#if h.value_idr != null && !String(h.nominal || '').toLowerCase().includes('rp')}
                    <div class="text-[10px] font-mono text-on-surface-variant">≈ Rp {Math.round(h.value_idr).toLocaleString('id-ID')}</div>
                  {/if}
                  {#if (h.action || '').toUpperCase().startsWith('SELL') && h.cost_basis_idr != null}
                    <div class="text-[10px] font-mono text-on-surface-variant">Modal Beli: Rp {Math.round(h.cost_basis_idr).toLocaleString('id-ID')}</div>
                  {/if}
                </td>
                <td class="px-4 py-4 text-center">
                  {#if (h.action || '').toUpperCase().startsWith('SELL') && (h.pnl_pct != null || h.pnl_idr != null)}
                    <div class="flex flex-col items-center gap-1">
                      {#if h.pnl_idr != null}
                        <span class="text-xs font-mono font-bold {h.pnl_idr >= 0 ? 'text-primary' : 'text-secondary'}">
                          {formatSignedRp(h.pnl_idr)}
                        </span>
                      {/if}
                      {#if h.pnl_pct != null}
                        {#if h.pnl_pct >= 0}
                          <span class="inline-flex items-center gap-1 py-0.5 px-2 rounded-full bg-primary/10 text-primary text-[10px] font-bold">
                            <span class="material-symbols-outlined text-[12px]">trending_up</span>
                            +{h.pnl_pct.toFixed(2)}%
                          </span>
                        {:else}
                          <span class="inline-flex items-center gap-1 py-0.5 px-2 rounded-full bg-secondary/10 text-secondary text-[10px] font-bold">
                            <span class="material-symbols-outlined text-[12px]">trending_down</span>
                            {h.pnl_pct.toFixed(2)}%
                          </span>
                        {/if}
                      {/if}
                      {#if h.pnl_source === 'matched_buy'}
                        <span class="text-[9px] text-on-surface-variant uppercase tracking-wider">vs Beli Aktual</span>
                      {/if}
                    </div>
                  {:else}
                    <span class="text-on-surface-variant text-xs">-</span>
                  {/if}
                </td>
                <td class="px-4 py-4">
                  <div class="flex justify-center">
                    <span class="inline-flex items-center gap-1.5 py-1 px-3 rounded-full bg-primary/10 text-primary text-[11px] font-bold">
                      <span class="material-symbols-outlined text-[14px]">check_circle</span>
                      Filled
                    </span>
                  </div>
                </td>
              </tr>
            {/each}
          {/if}
        </tbody>
      </table>
    </div>
    <div class="px-4 py-3 bg-surface-container-low border-t border-white/10 flex items-center justify-between">
      <div class="text-body-sm text-on-surface-variant">
        Menampilkan <span class="font-bold text-on-surface">{filteredHistory.length}</span> transaksi
      </div>
      <div class="flex items-center gap-4 text-[10px] uppercase tracking-widest font-bold text-on-surface-variant">
        <span class="flex items-center gap-1"><span class="w-1.5 h-1.5 rounded-full bg-primary"></span> System Online</span>
      </div>
    </div>
  </div>
</div>
