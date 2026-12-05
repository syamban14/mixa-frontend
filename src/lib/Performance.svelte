<script>
  import { onMount } from 'svelte';

  let dailyStats = $state([]);
  let summary = $state({
    total_trades: 0,
    win_rate: 0,
    overall_pnl_pct: 0,
    avg_pnl_pct: 0,
    best_trade_pct: 0,
    worst_trade_pct: 0,
    profit_factor: 0,
    total_memories: 0,
    ai_auto_approved: 0,
    ai_auto_vetoed: 0,
    meetings_held: 0,
  });
  let coinBreakdown = $state([]);
  let strategyBreakdown = $state([]);
  let aiAudit = $state({
    total_decisions: 0,
    auto_approved: 0,
    auto_vetoed: 0,
    manual_approved: 0,
    manual_dismissed: 0,
    meetings_held: 0,
    buy_vetoes: 0,
    dca_vetoes: 0,
    recent_vetoes: [],
  });
  let outcomeCounts = $state({ WIN: 0, LOSS: 0, VETO: 0, APPROVED: 0, NEUTRAL: 0 });
  let learningMemories = $state([]);

  let activeTab = $state('overview');
  let memoryFilter = $state('ALL');
  let loading = $state(true);
  let error = $state('');

  let filteredMemories = $derived.by(() => {
    if (memoryFilter === 'ALL') return learningMemories;
    return learningMemories.filter(m => (m.outcome || 'NEUTRAL') === memoryFilter);
  });

  function fmtTime(isoStr) {
    if (!isoStr) return '-';
    try {
      return new Date(isoStr).toLocaleString('id-ID', {
        day: '2-digit',
        month: 'short',
        hour: '2-digit',
        minute: '2-digit',
      });
    } catch (e) {
      return isoStr;
    }
  }

  async function loadPerformance() {
    loading = true;
    error = '';
    try {
      const res = await fetch('/api/performance');
      if (res.ok) {
        const data = await res.json();
        dailyStats = data.daily_stats || [];
        summary = { ...summary, ...(data.summary || {}) };
        coinBreakdown = data.coin_breakdown || [];
        strategyBreakdown = data.strategy_breakdown || [];
        aiAudit = { ...aiAudit, ...(data.ai_audit || {}) };
        outcomeCounts = { ...outcomeCounts, ...(data.outcome_counts || {}) };
        learningMemories = data.learning_memories || [];
      } else {
        error = 'Gagal memuat data performa dan analitik AI.';
      }
    } catch (e) {
      error = 'Koneksi ke server terputus.';
    } finally {
      loading = false;
    }
  }

  onMount(() => {
    loadPerformance();
  });
</script>

<div class="glass rounded-xl p-5 sm:p-7 space-y-6">
  <!-- Header -->
  <div class="flex flex-wrap items-start justify-between gap-4">
    <div>
      <h2 class="text-headline-sm flex items-center gap-2 mb-1">
        <span class="material-symbols-outlined text-primary">analytics</span>
        AI Performance &amp; Learning Analytics Lab
      </h2>
      <p class="text-on-surface-variant text-sm">
        Evaluasi Net-of-Fee PnL per koin &amp; strategi, audit keputusan Veto Risk Officer/Fund Manager, serta histori pembelajaran <code class="text-primary">AgentMemory</code>.
      </p>
    </div>
    <button
      type="button"
      onclick={loadPerformance}
      disabled={loading}
      class="px-3.5 py-2 rounded-xl bg-white/5 hover:bg-primary/20 border border-white/10 hover:border-primary/40 text-xs font-bold text-on-surface-variant hover:text-primary flex items-center gap-1.5 cursor-pointer disabled:opacity-50"
    >
      <span class="material-symbols-outlined text-[16px] {loading ? 'animate-spin' : ''}">refresh</span>
      Segarkan Data
    </button>
  </div>

  {#if loading}
    <div class="h-[360px] flex items-center justify-center">
      <div class="w-12 h-12 border-4 border-primary/30 border-t-primary rounded-full animate-spin"></div>
    </div>
  {:else if error}
    <div class="bg-error/20 text-error p-4 rounded-xl flex items-center gap-2 text-sm">
      <span class="material-symbols-outlined">error</span> {error}
    </div>
  {:else}
    <!-- 4 Top KPI Cards -->
    <div class="grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-4 gap-4">
      <div class="bg-surface-container rounded-xl p-5 border-l-4 border-primary">
        <p class="text-[11px] text-on-surface-variant uppercase tracking-widest mb-1.5 font-bold">Total Net-of-Fee PnL</p>
        <h3 class="text-2xl font-mono font-black {summary.overall_pnl_pct >= 0 ? 'text-primary' : 'text-error'}">
          {summary.overall_pnl_pct >= 0 ? '+' : ''}{Number(summary.overall_pnl_pct || 0).toFixed(2)}%
        </h3>
        <p class="text-[11px] font-mono text-on-surface-variant mt-2">
          Avg: {summary.avg_pnl_pct >= 0 ? '+' : ''}{Number(summary.avg_pnl_pct || 0).toFixed(2)}% • PF: <strong class="text-white">{Number(summary.profit_factor || 0).toFixed(2)}x</strong>
        </p>
      </div>

      <div class="bg-surface-container rounded-xl p-5 border-l-4 border-secondary">
        <p class="text-[11px] text-on-surface-variant uppercase tracking-widest mb-1.5 font-bold">Win Rate &amp; Transaksi</p>
        <h3 class="text-2xl font-mono font-black text-secondary">
          {Number(summary.win_rate || 0).toFixed(1)}%
        </h3>
        <p class="text-[11px] font-mono text-on-surface-variant mt-2">
          {summary.total_trades} selesai • Best {summary.best_trade_pct >= 0 ? '+' : ''}{Number(summary.best_trade_pct || 0).toFixed(1)}% / {Number(summary.worst_trade_pct || 0).toFixed(1)}%
        </p>
      </div>

      <div class="bg-surface-container rounded-xl p-5 border-l-4 border-amber-400">
        <p class="text-[11px] text-on-surface-variant uppercase tracking-widest mb-1.5 font-bold">Audit Veto AI</p>
        <h3 class="text-2xl font-mono font-black text-amber-300">
          {summary.ai_auto_vetoed} Veto <span class="text-sm text-primary">/ {summary.ai_auto_approved} OK</span>
        </h3>
        <p class="text-[11px] font-mono text-on-surface-variant mt-2">
          {summary.meetings_held} Rapat Riset AI tercatat
        </p>
      </div>

      <div class="bg-surface-container rounded-xl p-5 border-l-4 border-tertiary">
        <p class="text-[11px] text-on-surface-variant uppercase tracking-widest mb-1.5 font-bold">Memori Belajar DB</p>
        <h3 class="text-2xl font-mono font-black text-tertiary">
          {summary.total_memories} Pelajaran
        </h3>
        <p class="text-[11px] font-mono text-on-surface-variant mt-2">
          WIN {outcomeCounts.WIN} • LOSS {outcomeCounts.LOSS} • VETO {outcomeCounts.VETO}
        </p>
      </div>
    </div>

    <!-- 3 Tab Switcher -->
    <div class="flex flex-wrap gap-2 border-b border-white/10 pb-3">
      <button
        type="button"
        onclick={() => (activeTab = 'overview')}
        class="px-4 py-2 rounded-xl text-xs font-bold flex items-center gap-1.5 cursor-pointer transition-colors {activeTab === 'overview' ? 'bg-primary text-on-primary' : 'bg-white/5 text-on-surface-variant hover:text-white'}"
      >
        <span class="material-symbols-outlined text-[16px]">leaderboard</span>
        Ringkasan &amp; Breakdown
      </button>
      <button
        type="button"
        onclick={() => (activeTab = 'audit')}
        class="px-4 py-2 rounded-xl text-xs font-bold flex items-center gap-1.5 cursor-pointer transition-colors {activeTab === 'audit' ? 'bg-amber-400 text-black' : 'bg-white/5 text-on-surface-variant hover:text-white'}"
      >
        <span class="material-symbols-outlined text-[16px]">gavel</span>
        Audit Veto AI ({aiAudit.auto_vetoed})
      </button>
      <button
        type="button"
        onclick={() => (activeTab = 'memory')}
        class="px-4 py-2 rounded-xl text-xs font-bold flex items-center gap-1.5 cursor-pointer transition-colors {activeTab === 'memory' ? 'bg-tertiary text-black' : 'bg-white/5 text-on-surface-variant hover:text-white'}"
      >
        <span class="material-symbols-outlined text-[16px]">psychology</span>
        Memori Belajar AI ({learningMemories.length})
      </button>
    </div>

    {#if activeTab === 'overview'}
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
        <!-- Performa Per Koin -->
        <div class="lg:col-span-7 bg-surface-container-low border border-white/10 rounded-xl p-5">
          <h3 class="text-sm font-black uppercase tracking-wider mb-4 flex items-center gap-2 text-primary">
            <span class="material-symbols-outlined text-[18px]">toll</span>
            Performa Per Koin ({coinBreakdown.length})
          </h3>
          {#if coinBreakdown.length === 0}
            <p class="text-xs text-on-surface-variant font-mono">Belum ada transaksi SELL dengan realisasi PnL per koin.</p>
          {:else}
            <div class="overflow-x-auto">
              <table class="w-full text-left border-collapse text-xs">
                <thead>
                  <tr class="border-b border-white/10 text-[10px] font-mono uppercase text-on-surface-variant">
                    <th class="py-2 pr-3">Koin</th>
                    <th class="py-2 pr-3">Strategi</th>
                    <th class="py-2 pr-3">Trade</th>
                    <th class="py-2 pr-3">Win Rate</th>
                    <th class="py-2 text-right">Net PnL</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-white/5 font-mono">
                  {#each coinBreakdown as row}
                    <tr>
                      <td class="py-2.5 pr-3">
                        <div class="flex items-center gap-1.5">
                          <span class="font-bold text-white">{row.symbol}</span>
                          <span class="px-1.5 py-0.5 rounded text-[9px] {row.is_active ? 'bg-primary/15 text-primary' : 'bg-white/10 text-on-surface-variant'}">
                            {row.is_active ? 'AKTIF' : 'OFF'}
                          </span>
                        </div>
                      </td>
                      <td class="py-2.5 pr-3 text-on-surface-variant">{row.current_strategy}</td>
                      <td class="py-2.5 pr-3">{row.trade_count}x ({row.win_count}W/{row.loss_count}L)</td>
                      <td class="py-2.5 pr-3">
                        <div class="flex items-center gap-2">
                          <div class="w-16 h-1.5 bg-white/10 rounded-full overflow-hidden">
                            <div class="h-full bg-primary rounded-full" style="width: {Math.min(100, Math.max(0, row.win_rate))}%"></div>
                          </div>
                          <span>{row.win_rate.toFixed(0)}%</span>
                        </div>
                      </td>
                      <td class="py-2.5 text-right font-bold {row.total_pnl_pct >= 0 ? 'text-primary' : 'text-error'}">
                        {row.total_pnl_pct >= 0 ? '+' : ''}{row.total_pnl_pct.toFixed(2)}%
                      </td>
                    </tr>
                  {/each}
                </tbody>
              </table>
            </div>
          {/if}
        </div>

        <!-- Performa Per Strategi -->
        <div class="lg:col-span-5 bg-surface-container-low border border-white/10 rounded-xl p-5">
          <h3 class="text-sm font-black uppercase tracking-wider mb-4 flex items-center gap-2 text-tertiary">
            <span class="material-symbols-outlined text-[18px]">model_training</span>
            Performa Per Strategi ({strategyBreakdown.length})
          </h3>
          {#if strategyBreakdown.length === 0}
            <p class="text-xs text-on-surface-variant font-mono">Belum ada riwayat strategi yang selesai.</p>
          {:else}
            <div class="space-y-3">
              {#each strategyBreakdown as st}
                <div class="p-3.5 rounded-xl bg-surface-container border border-white/10 space-y-2">
                  <div class="flex items-center justify-between gap-2">
                    <span class="font-bold text-sm text-white">{st.strategy}</span>
                    <span class="font-mono text-sm font-black {st.total_pnl_pct >= 0 ? 'text-primary' : 'text-error'}">
                      {st.total_pnl_pct >= 0 ? '+' : ''}{st.total_pnl_pct.toFixed(2)}%
                    </span>
                  </div>
                  <div class="flex items-center justify-between text-[11px] font-mono text-on-surface-variant">
                    <span>{st.trade_count} trades • WR {st.win_rate.toFixed(1)}%</span>
                    <span>Avg: {st.avg_pnl_pct >= 0 ? '+' : ''}{st.avg_pnl_pct.toFixed(2)}%</span>
                  </div>
                  <div class="w-full h-1.5 bg-white/10 rounded-full overflow-hidden">
                    <div class="h-full {st.total_pnl_pct >= 0 ? 'bg-primary' : 'bg-error'} rounded-full" style="width: {Math.min(100, Math.max(4, st.win_rate))}%"></div>
                  </div>
                </div>
              {/each}
            </div>
          {/if}
        </div>
      </div>

      <!-- Performa Harian -->
      <div class="bg-surface-container-low border border-white/5 rounded-xl p-5">
        <h3 class="text-sm font-black uppercase tracking-wider mb-4 flex items-center gap-2">
          <span class="material-symbols-outlined text-[18px]">calendar_month</span>
          Performa Harian
        </h3>
        {#if dailyStats.length === 0}
          <div class="text-center p-6 text-on-surface-variant">
            <span class="material-symbols-outlined text-4xl mb-2 opacity-50">auto_graph</span>
            <p class="text-sm">Belum ada riwayat penjualan (SELL) yang menghasilkan PnL.</p>
          </div>
        {:else}
          <div class="space-y-2.5">
            {#each dailyStats.slice().reverse() as day}
              <div class="flex items-center justify-between p-3.5 bg-surface-container rounded-lg border-l-4 {day.total_pnl_pct >= 0 ? 'border-l-primary' : 'border-l-error'}">
                <div>
                  <p class="font-bold text-sm">{day.date}</p>
                  <p class="text-xs text-on-surface-variant mt-0.5 font-mono">{day.trade_count} Trades ({day.win_count} Win)</p>
                </div>
                <p class="font-mono text-lg font-bold {day.total_pnl_pct >= 0 ? 'text-primary' : 'text-error'}">
                  {day.total_pnl_pct >= 0 ? '+' : ''}{Number(day.total_pnl_pct || 0).toFixed(2)}%
                </p>
              </div>
            {/each}
          </div>
        {/if}
      </div>

    {:else if activeTab === 'audit'}
      <div class="space-y-5">
        <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
          <div class="p-4 rounded-xl bg-surface-container border border-white/10">
            <p class="text-[10px] font-mono uppercase text-on-surface-variant">Veto BUY AI</p>
            <p class="text-xl font-mono font-black text-error mt-1">{aiAudit.buy_vetoes}</p>
          </div>
          <div class="p-4 rounded-xl bg-surface-container border border-white/10">
            <p class="text-[10px] font-mono uppercase text-on-surface-variant">Veto DCA AI</p>
            <p class="text-xl font-mono font-black text-amber-300 mt-1">{aiAudit.dca_vetoes}</p>
          </div>
          <div class="p-4 rounded-xl bg-surface-container border border-white/10">
            <p class="text-[10px] font-mono uppercase text-on-surface-variant">Auto-Approved</p>
            <p class="text-xl font-mono font-black text-primary mt-1">{aiAudit.auto_approved}</p>
          </div>
          <div class="p-4 rounded-xl bg-surface-container border border-white/10">
            <p class="text-[10px] font-mono uppercase text-on-surface-variant">Rapat Riset AI</p>
            <p class="text-xl font-mono font-black text-tertiary mt-1">{aiAudit.meetings_held}</p>
          </div>
        </div>

        <div class="bg-surface-container-low border border-white/10 rounded-xl p-5">
          <h3 class="text-sm font-black uppercase tracking-wider mb-4 text-amber-300 flex items-center gap-2">
            <span class="material-symbols-outlined text-[18px]">shield</span>
            Riwayat Keputusan Veto AI Terbaru
          </h3>
          {#if !aiAudit.recent_vetoes || aiAudit.recent_vetoes.length === 0}
            <p class="text-xs text-on-surface-variant font-mono">Belum ada transaksi yang di-VETO oleh AI Fund Manager atau Risk Officer AI.</p>
          {:else}
            <div class="space-y-3">
              {#each aiAudit.recent_vetoes as v}
                <div class="p-3.5 rounded-xl bg-surface-container border border-error/25 flex flex-col gap-1.5">
                  <div class="flex flex-wrap items-center justify-between gap-2 text-xs font-mono">
                    <div class="flex items-center gap-2">
                      <span class="px-2 py-0.5 rounded bg-error/20 text-error font-bold">{v.role}</span>
                      <span class="font-bold text-white">{v.symbol}</span>
                      <span class="text-on-surface-variant text-[10px]">{v.action_type}</span>
                    </div>
                    <span class="text-[11px] text-on-surface-variant">{fmtTime(v.timestamp)} WIB</span>
                  </div>
                  <p class="text-xs text-on-surface leading-relaxed">{v.summary}</p>
                </div>
              {/each}
            </div>
          {/if}
        </div>
      </div>

    {:else if activeTab === 'memory'}
      <div class="space-y-4">
        <div class="flex flex-wrap items-center gap-2">
          {#each ['ALL', 'WIN', 'LOSS', 'VETO', 'APPROVED'] as pill}
            {@const pillCount = pill === 'ALL' ? learningMemories.length : (outcomeCounts[pill] || 0)}
            <button
              type="button"
              onclick={() => (memoryFilter = pill)}
              class="px-3 py-1.5 rounded-lg text-[11px] font-mono font-bold cursor-pointer transition-colors border {memoryFilter === pill
                ? 'bg-primary text-on-primary border-primary'
                : 'bg-white/5 text-on-surface-variant border-white/10 hover:text-white'}"
            >
              {pill} ({pillCount})
            </button>
          {/each}
        </div>

        {#if filteredMemories.length === 0}
          <div class="bg-surface-container-low border border-white/10 rounded-xl p-6 text-center text-xs text-on-surface-variant font-mono">
            Belum ada catatan pembelajaran <code class="text-primary">AgentMemory</code> untuk filter {memoryFilter}.
          </div>
        {:else}
          <div class="space-y-3 max-h-[520px] overflow-y-auto pr-1">
            {#each filteredMemories as mem}
              <div class="p-4 rounded-xl bg-surface-container border border-white/10 space-y-2">
                <div class="flex flex-wrap items-center justify-between gap-2 text-xs font-mono">
                  <div class="flex flex-wrap items-center gap-2">
                    <span class="px-2 py-0.5 rounded font-bold text-[10px] {mem.outcome === 'WIN'
                      ? 'bg-primary/20 text-primary'
                      : mem.outcome === 'LOSS' || mem.outcome === 'VETO'
                        ? 'bg-error/20 text-error'
                        : 'bg-tertiary/20 text-tertiary'}">
                      {mem.outcome}
                    </span>
                    <span class="font-bold text-white">{mem.symbol}</span>
                    {#if mem.strategy}
                      <span class="px-2 py-0.5 rounded bg-white/10 text-on-surface-variant text-[10px]">{mem.strategy}</span>
                    {/if}
                    <span class="text-on-surface-variant text-[10px]">• {mem.agent_role}</span>
                    {#if typeof mem.pnl_pct === 'number'}
                      <span class="font-bold {mem.pnl_pct >= 0 ? 'text-primary' : 'text-error'}">
                        {mem.pnl_pct >= 0 ? '+' : ''}{mem.pnl_pct.toFixed(2)}%
                      </span>
                    {/if}
                  </div>
                  <span class="text-[11px] text-on-surface-variant">{fmtTime(mem.timestamp)} WIB</span>
                </div>
                <p class="text-xs text-on-surface leading-relaxed">{mem.lesson}</p>
              </div>
            {/each}
          </div>
        {/if}
      </div>
    {/if}
  {/if}
</div>
