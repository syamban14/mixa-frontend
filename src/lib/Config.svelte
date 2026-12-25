<script>
  import { onMount } from 'svelte';

  let geminiModel = $state('gemini-2.5-flash');
  let aiProvider = $state('google');
  let aiBaseUrl = $state('');
  let aiApiKey = $state('');
  let aiAutonomousEnabled = $state(true);
  let aiPortfolioManagerEnabled = $state(true);
  let dailyMaxLossPct = $state(3.0);
  let dailyProfitTargetPct = $state(1.5);
  let dailyProfitLockEnabled = $state(true);
  let aiMinConfidence = $state(60);
  let showAiApiKey = $state(false);
  let hasServerDefaultAiKey = $state(false);
  let isTestingAI = $state(false);
  let aiTestResult = $state(null);
  let isFetchingModels = $state(false);
  let fetchedModels = $state([]);
  let fetchModelsError = $state('');

  let initialBalance = $state(0);
  let telegramToken = $state('');
  let telegramChatId = $state('');
  let indodaxApiKey = $state('');
  let indodaxSecretKey = $state('');
  let isSaving = $state(false);
  let isTesting = $state(false);
  let showSuccess = $state(false);
  let saveError = $state('');
  let isAdmin = $state(false);

  const providerPresets = [
    {
      label: 'Google Gemini',
      provider: 'google',
      baseUrl: '',
      model: 'gemini-2.5-flash'
    },
    {
      label: 'OpenRouter',
      provider: 'openai_compatible',
      baseUrl: 'https://openrouter.ai/api/v1/chat/completions',
      model: 'openai/gpt-4o-mini'
    },
    {
      label: 'DeepSeek',
      provider: 'openai_compatible',
      baseUrl: 'https://api.deepseek.com/v1/chat/completions',
      model: 'deepseek-chat'
    },
    {
      label: 'Groq',
      provider: 'openai_compatible',
      baseUrl: 'https://api.groq.com/openai/v1/chat/completions',
      model: 'llama-3.3-70b-versatile'
    },
    {
      label: 'Ollama / Local',
      provider: 'openai_compatible',
      baseUrl: 'http://host.docker.internal:11434/v1/chat/completions',
      model: 'qwen2.5:14b'
    }
  ];

  const googleModels = [
    'gemini-2.5-pro',
    'gemini-2.5-flash',
    'gemini-2.5-flash-lite',
    'gemini-3.1-flash-lite'
  ];

  const openaiModels = [
    'openai/gpt-4o-mini',
    'anthropic/claude-3.5-sonnet',
    'deepseek-chat',
    'deepseek-reasoner',
    'llama-3.3-70b-versatile',
    'qwen2.5:14b'
  ];

  let popularModels = $derived(aiProvider === 'openai_compatible' ? openaiModels : googleModels);

  function applyPreset(preset) {
    aiProvider = preset.provider;
    aiBaseUrl = preset.baseUrl;
    geminiModel = preset.model;
    aiTestResult = null;
    fetchedModels = [];
    fetchModelsError = '';
  }

  function selectProvider(nextProvider) {
    if (aiProvider === nextProvider) return;
    aiProvider = nextProvider;
    aiTestResult = null;
    fetchedModels = [];
    fetchModelsError = '';
    if (nextProvider === 'google' && !geminiModel.includes('gemini')) {
      geminiModel = 'gemini-2.5-flash';
    } else if (nextProvider === 'openai_compatible' && !aiBaseUrl) {
      aiBaseUrl = 'https://openrouter.ai/api/v1/chat/completions';
      if (geminiModel.startsWith('gemini')) {
        geminiModel = 'openai/gpt-4o-mini';
      }
    }
  }

  onMount(async () => {
    try {
      const res = await fetch('/api/config');
      if (res.ok) {
        const data = await res.json();
        if (data.is_admin) isAdmin = true;
        if (data.gemini_model) geminiModel = data.gemini_model;
        if (data.ai_provider) aiProvider = data.ai_provider;
        if (data.ai_base_url !== undefined) aiBaseUrl = data.ai_base_url;
        if (data.ai_api_key !== undefined) aiApiKey = data.ai_api_key;
        if (data.ai_autonomous_enabled !== undefined) aiAutonomousEnabled = Boolean(data.ai_autonomous_enabled);
        if (data.ai_portfolio_manager_enabled !== undefined) aiPortfolioManagerEnabled = Boolean(data.ai_portfolio_manager_enabled);
        if (data.daily_max_loss_pct !== undefined) dailyMaxLossPct = Number(data.daily_max_loss_pct);
        if (data.daily_profit_target_pct !== undefined) dailyProfitTargetPct = Number(data.daily_profit_target_pct);
        if (data.daily_profit_lock_enabled !== undefined) dailyProfitLockEnabled = Boolean(data.daily_profit_lock_enabled);
        if (data.ai_min_confidence !== undefined) aiMinConfidence = Number(data.ai_min_confidence);
        if (data.has_server_default_ai_key !== undefined) {
          hasServerDefaultAiKey = Boolean(data.has_server_default_ai_key);
        }
        if (data.initial_balance !== undefined) initialBalance = data.initial_balance;
        if (data.telegram_token) telegramToken = data.telegram_token;
        if (data.telegram_chat_id) telegramChatId = data.telegram_chat_id;
        if (data.indodax_api_key) indodaxApiKey = data.indodax_api_key;
        if (data.indodax_secret_key) indodaxSecretKey = data.indodax_secret_key;
      }
    } catch (e) {
      console.error('Gagal mengambil konfigurasi:', e);
    }
  });

  async function saveConfig() {
    isSaving = true;
    showSuccess = false;
    saveError = '';
    try {
      const res = await fetch('/api/config', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          gemini_model: geminiModel,
          ai_provider: aiProvider,
          ai_base_url: aiBaseUrl,
          ai_api_key: aiApiKey,
          ai_autonomous_enabled: aiAutonomousEnabled,
          ai_portfolio_manager_enabled: aiPortfolioManagerEnabled,
          daily_max_loss_pct: dailyMaxLossPct,
          daily_profit_target_pct: dailyProfitTargetPct,
          daily_profit_lock_enabled: dailyProfitLockEnabled,
          ai_min_confidence: aiMinConfidence,
          initial_balance: initialBalance,
          telegram_token: telegramToken,
          telegram_chat_id: telegramChatId,
          indodax_api_key: indodaxApiKey,
          indodax_secret_key: indodaxSecretKey
        })
      });
      if (res.ok) {
        showSuccess = true;
        setTimeout(() => showSuccess = false, 3000);
      } else {
        const err = await res.json().catch(() => ({}));
        saveError = err.detail || 'Gagal menyimpan konfigurasi.';
      }
    } catch (e) {
      console.error('Gagal menyimpan konfigurasi:', e);
      saveError = 'Gagal terhubung ke backend saat menyimpan konfigurasi.';
    } finally {
      isSaving = false;
    }
  }

  async function testAIConnection() {
    isTestingAI = true;
    aiTestResult = null;
    try {
      const res = await fetch('/api/config/ai_test', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          ai_provider: aiProvider,
          ai_base_url: aiBaseUrl,
          ai_api_key: aiApiKey,
          gemini_model: geminiModel
        })
      });
      const data = await res.json().catch(() => ({}));
      if (res.ok && data.ok) {
        aiTestResult = {
          ok: true,
          message: `Terhubung (${data.latency_ms} ms) — Balasan: "${data.reply}"`,
          url: data.resolved_url
        };
      } else {
        aiTestResult = {
          ok: false,
          message: data.detail || data.error || 'Endpoint AI tidak merespons dengan valid.'
        };
      }
    } catch (e) {
      aiTestResult = {
        ok: false,
        message: 'Gagal menghubungi server backend untuk menguji koneksi AI.'
      };
    } finally {
      isTestingAI = false;
    }
  }

  async function fetchEndpointModels() {
    isFetchingModels = true;
    fetchModelsError = '';
    fetchedModels = [];
    try {
      const res = await fetch('/api/config/ai_models', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          ai_provider: aiProvider,
          ai_base_url: aiBaseUrl,
          ai_api_key: aiApiKey
        })
      });
      const data = await res.json().catch(() => ({}));
      if (res.ok && data.ok) {
        const models = Array.isArray(data.models) ? data.models : [];
        fetchedModels = models;
        if (models.length === 0) {
          fetchModelsError = 'Endpoint /models merespons sukses, namun tidak mengembalikan daftar model.';
        } else if (!geminiModel || !models.includes(geminiModel)) {
          geminiModel = models[0];
          aiTestResult = null;
        }
      } else {
        fetchModelsError = data.detail || data.error || 'Gagal mengambil daftar model dari endpoint.';
      }
    } catch (e) {
      fetchModelsError = 'Gagal menghubungi server backend untuk mengecek daftar model.';
    } finally {
      isFetchingModels = false;
    }
  }

  async function testTelegram() {
    isTesting = true;
    try {
      const res = await fetch('/api/config/telegram_test', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ telegram_chat_id: telegramChatId })
      });
      if (res.ok) {
        alert('Test Ping berhasil terkirim ke Telegram Anda!');
      } else {
        const error = await res.json();
        alert('Gagal: ' + (error.detail || 'Token atau Chat ID tidak valid'));
      }
    } catch (e) {
      alert('Error koneksi saat menguji Telegram.');
    } finally {
      isTesting = false;
    }
  }
</script>

<div class="glass rounded-xl p-6 lg:p-8">
  <div class="mb-6">
    <h2 class="text-headline-sm flex items-center gap-2 mb-2">
      <span class="material-symbols-outlined text-primary">smart_toy</span>
      Konfigurasi MIXA AI & Endpoint
    </h2>
    <p class="text-on-surface-variant text-body-md">
      Atur provider LLM, custom URL endpoint (OpenRouter, DeepSeek, Groq, Ollama, atau proxy), model aktif, serta kunci API trading.
    </p>
  </div>

  <div class="space-y-6 max-w-2xl">
    <div class="p-4 sm:p-5 bg-surface-container rounded-lg border border-white/5 relative">
      <div class="space-y-5">
        <div>
          <label for="initial-balance" class="block text-label-mono text-on-surface-variant uppercase tracking-wider mb-2">Modal Awal (Rp)</label>
          <input
            id="initial-balance"
            type="number"
            bind:value={initialBalance}
            class="w-full bg-background border border-white/10 rounded-lg px-4 py-3 text-on-surface focus:outline-none focus:border-primary focus:ring-1 focus:ring-primary transition-colors font-mono text-sm"
            placeholder="Misal: 1000000"
          />
        </div>

        <!-- Custom AI Endpoint & Provider Section -->
        <div class="pt-5 border-t border-white/10 space-y-4">
          <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2">
            <h3 class="text-title-md font-bold flex items-center gap-2">
              <span class="material-symbols-outlined text-primary">hub</span>
              Provider & Custom Endpoint AI
            </h3>
            <span class="text-xs font-mono text-on-surface-variant">
              {aiProvider === 'openai_compatible' ? 'OpenAI Chat Completions Format' : 'Google Gemini Native'}
            </span>
          </div>

          <!-- Provider Format Selector -->
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
            <button
              type="button"
              onclick={() => selectProvider('google')}
              class="px-4 py-2.5 rounded-lg border text-left transition-colors {aiProvider === 'google' ? 'bg-primary/15 border-primary text-primary' : 'bg-background/60 border-white/10 text-on-surface-variant hover:border-white/25'}"
            >
              <div class="text-sm font-bold">Google Gemini (Native)</div>
              <div class="text-xs opacity-75">Default Google API atau custom Gemini proxy</div>
            </button>
            <button
              type="button"
              onclick={() => selectProvider('openai_compatible')}
              class="px-4 py-2.5 rounded-lg border text-left transition-colors {aiProvider === 'openai_compatible' ? 'bg-primary/15 border-primary text-primary' : 'bg-background/60 border-white/10 text-on-surface-variant hover:border-white/25'}"
            >
              <div class="text-sm font-bold">OpenAI-Compatible (Custom URL)</div>
              <div class="text-xs opacity-75">OpenRouter, DeepSeek, Groq, Ollama, LiteLLM, vLLM</div>
            </button>
          </div>

          <!-- Quick Presets -->
          <div>
            <p class="text-xs text-on-surface-variant uppercase tracking-wider font-mono mb-2">Preset Cepat Provider</p>
            <div class="flex flex-wrap gap-2">
              {#each providerPresets as preset}
                <button
                  type="button"
                  onclick={() => applyPreset(preset)}
                  class="px-3 py-1.5 rounded-full border text-xs font-mono transition-colors {aiProvider === preset.provider && (aiBaseUrl || '') === preset.baseUrl ? 'bg-primary/20 border-primary text-primary' : 'bg-background/60 border-white/10 text-on-surface-variant hover:border-white/30 hover:text-on-surface'}"
                >
                  {preset.label}
                </button>
              {/each}
            </div>
          </div>

          <!-- Custom Endpoint URL -->
          <div>
            <label for="ai-base-url" class="block text-label-mono text-on-surface-variant uppercase tracking-wider mb-2">
              Custom Endpoint URL
              <span class="normal-case font-normal opacity-75">
                {aiProvider === 'google' ? '(opsional, kosongkan untuk endpoint resmi Google)' : '(wajib untuk OpenAI-Compatible)'}
              </span>
            </label>
            <input
              id="ai-base-url"
              type="url"
              bind:value={aiBaseUrl}
              class="w-full bg-background border border-white/10 rounded-lg px-4 py-3 text-on-surface focus:outline-none focus:border-primary focus:ring-1 focus:ring-primary transition-colors font-mono text-sm"
              placeholder={aiProvider === 'google'
                ? 'Kosong = https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent'
                : 'https://openrouter.ai/api/v1/chat/completions'}
            />
            <p class="text-xs text-on-surface-variant mt-1.5">
              {#if aiProvider === 'openai_compatible'}
                Bisa diisi base URL seperti <code>https://api.deepseek.com/v1</code> atau URL lengkap <code>.../chat/completions</code>.
              {:else}
                Bisa memakai base proxy custom atau placeholder <code>{'{model}'}</code>. Kosongkan untuk memakai endpoint resmi Google.
              {/if}
            </p>
          </div>

          <!-- Custom AI API Key -->
          <div>
            <label for="ai-api-key" class="block text-label-mono text-on-surface-variant uppercase tracking-wider mb-2">
              API Key AI
              {#if aiProvider === 'google' && hasServerDefaultAiKey}
                <span class="normal-case font-normal text-[#4edea3]">(opsional: server punya key bawaan .env)</span>
              {:else if aiProvider === 'openai_compatible'}
                <span class="normal-case font-normal opacity-75">(kosongkan jika endpoint lokal Ollama tanpa auth)</span>
              {/if}
            </label>
            <div class="flex gap-2">
              <input
                id="ai-api-key"
                type={showAiApiKey ? 'text' : 'password'}
                bind:value={aiApiKey}
                class="flex-1 bg-background border border-white/10 rounded-lg px-4 py-3 text-on-surface focus:outline-none focus:border-primary focus:ring-1 focus:ring-primary transition-colors font-mono text-sm"
                placeholder={aiProvider === 'google' ? 'AIza... (atau kosong untuk key server)' : 'sk-...'}
              />
              <button
                type="button"
                onclick={() => showAiApiKey = !showAiApiKey}
                class="px-3.5 rounded-lg border border-white/10 bg-background text-on-surface-variant hover:text-on-surface hover:border-white/30 transition-colors flex items-center justify-center"
                title={showAiApiKey ? 'Sembunyikan API Key' : 'Tampilkan API Key'}
              >
                <span class="material-symbols-outlined text-lg">{showAiApiKey ? 'visibility_off' : 'visibility'}</span>
              </button>
            </div>
          </div>

          <!-- Model Name + Test & Save Buttons -->
          <div>
            <label for="ai-model-name" class="block text-label-mono text-on-surface-variant uppercase tracking-wider mb-2">Model AI Aktif</label>
            <div class="flex flex-col sm:flex-row gap-3">
              <input
                id="ai-model-name"
                type="text"
                bind:value={geminiModel}
                class="flex-1 bg-background border border-white/10 rounded-lg px-4 py-3 text-on-surface focus:outline-none focus:border-primary focus:ring-1 focus:ring-primary transition-colors font-mono text-sm"
                placeholder={aiProvider === 'openai_compatible' ? 'Misal: openai/gpt-4o-mini' : 'Misal: gemini-2.5-flash'}
              />

              <button
                type="button"
                onclick={fetchEndpointModels}
                disabled={isFetchingModels}
                class="bg-white/5 text-on-surface border border-white/15 px-4 py-3 rounded-lg font-bold hover:bg-white/10 transition-colors flex items-center justify-center gap-2 disabled:opacity-50"
              >
                {#if isFetchingModels}
                  <span class="material-symbols-outlined animate-spin text-base">refresh</span>
                  Mengecek...
                {:else}
                  <span class="material-symbols-outlined text-base">manage_search</span>
                  Cek Model
                {/if}
              </button>

              <button
                type="button"
                onclick={testAIConnection}
                disabled={isTestingAI}
                class="bg-white/5 text-on-surface border border-white/15 px-4 py-3 rounded-lg font-bold hover:bg-white/10 transition-colors flex items-center justify-center gap-2 disabled:opacity-50"
              >
                {#if isTestingAI}
                  <span class="material-symbols-outlined animate-spin text-base">refresh</span>
                  Menguji...
                {:else}
                  <span class="material-symbols-outlined text-base">network_check</span>
                  Test Koneksi AI
                {/if}
              </button>

              <button
                type="button"
                onclick={saveConfig}
                disabled={isSaving}
                class="bg-primary text-background px-6 py-3 rounded-lg font-bold hover:bg-primary/90 transition-colors flex items-center justify-center gap-2 min-w-[130px] disabled:opacity-50"
              >
                {#if isSaving}
                  <span class="material-symbols-outlined animate-spin text-base">refresh</span>
                  Menyimpan...
                {:else}
                  <span class="material-symbols-outlined text-base">save</span>
                  Simpan
                {/if}
              </button>
            </div>
          </div>

          {#if fetchModelsError}
            <div class="rounded-lg p-3 border text-xs font-mono bg-[#ffb4ab]/10 border-[#ffb4ab]/30 text-[#ffb4ab]">
              {fetchModelsError}
            </div>
          {/if}

          {#if fetchedModels.length > 0}
            <div class="rounded-lg p-3 border border-primary/25 bg-primary/5 space-y-2">
              <div class="text-xs font-mono text-primary">
                Model Tersedia dari Endpoint ({fetchedModels.length}) — klik untuk memilih:
              </div>
              <div class="flex flex-wrap gap-1.5 max-h-36 overflow-y-auto">
                {#each fetchedModels as m}
                  <button
                    type="button"
                    onclick={() => { geminiModel = m; aiTestResult = null; }}
                    class="px-2.5 py-1 rounded-full border text-xs font-mono transition-colors {geminiModel === m ? 'bg-primary/20 border-primary text-primary' : 'bg-background/70 border-white/10 text-on-surface-variant hover:border-white/30 hover:text-on-surface'}"
                  >
                    {m}
                  </button>
                {/each}
              </div>
            </div>
          {/if}

          {#if aiTestResult}
            <div class="rounded-lg p-3 border text-xs font-mono {aiTestResult.ok ? 'bg-[#4edea3]/10 border-[#4edea3]/30 text-[#4edea3]' : 'bg-[#ffb4ab]/10 border-[#ffb4ab]/30 text-[#ffb4ab]'}">
              <div>{aiTestResult.message}</div>
              {#if aiTestResult.url}
                <div class="opacity-75 mt-1 truncate">URL: {aiTestResult.url}</div>
              {/if}
            </div>
          {/if}

          {#if saveError}
            <div class="rounded-lg p-3 border text-xs bg-[#ffb4ab]/10 border-[#ffb4ab]/30 text-[#ffb4ab]">
              {saveError}
            </div>
          {/if}
        </div>

        <!-- Otonomi AI Fund Manager & Pagar Pengaman (Hard Safety Rails) -->
        <div class="pt-6 border-t border-white/10 space-y-4">
          <div class="flex items-center justify-between gap-3">
            <div>
              <h3 class="text-title-md font-bold flex items-center gap-2">
                <span class="material-symbols-outlined text-[#4edea3]">security</span>
                Otonomi AI Fund Manager & Pagar Pengaman
              </h3>
              <p class="text-xs text-on-surface-variant mt-1">
                Izinkan tim agen AI mem-veto sinyal berisiko, mengatur porsi modal (0.5x–1.25x), dan belajar dari histori DB, dengan batas rugi harian keras.
              </p>
            </div>
            <button
              type="button"
              aria-label="Toggle Otonomi AI Fund Manager"
              onclick={() => aiAutonomousEnabled = !aiAutonomousEnabled}
              class="relative w-12 h-6 rounded-full transition-colors duration-300 shrink-0 {aiAutonomousEnabled ? 'bg-[#4edea3]' : 'bg-background border border-white/20'}"
            >
              <span class="absolute top-0.5 left-0.5 bg-white w-5 h-5 rounded-full transition-transform duration-300 {aiAutonomousEnabled ? 'translate-x-6' : 'translate-x-0'}"></span>
            </button>
          </div>

          <div class="flex items-center justify-between gap-3 pt-2 border-t border-white/5">
            <div>
              <h4 class="text-sm font-bold text-on-surface">Kurasi Portofolio & Bot Management Otomatis (Rapat AI)</h4>
              <p class="text-xs text-on-surface-variant mt-0.5">
                Izinkan tim agen meriset pasar dan otomatis menambah, mengatur strategi/TP/SL/harga beli, menonaktifkan sementara, atau menghapus koin (tetap melarang penyentuhan koin yang sedang hold posisi).
              </p>
            </div>
            <button
              type="button"
              aria-label="Toggle Kurasi Portofolio Otomatis"
              onclick={() => aiPortfolioManagerEnabled = !aiPortfolioManagerEnabled}
              class="relative w-12 h-6 rounded-full transition-colors duration-300 shrink-0 {aiPortfolioManagerEnabled ? 'bg-[#4edea3]' : 'bg-background border border-white/20'}"
            >
              <span class="absolute top-0.5 left-0.5 bg-white w-5 h-5 rounded-full transition-transform duration-300 {aiPortfolioManagerEnabled ? 'translate-x-6' : 'translate-x-0'}"></span>
            </button>
          </div>

          <div class="flex items-center justify-between gap-3 pt-2 border-t border-white/5">
            <div>
              <h4 class="text-sm font-bold text-on-surface">Daily Profit Lock (Kunci Profit Harian)</h4>
              <p class="text-xs text-on-surface-variant mt-0.5">
                Otomatis menahan entry BUY baru hingga 00:00 WIB dan memperketat Trailing Stop posisi terbuka begitu target profit harian tercapai.
              </p>
            </div>
            <button
              type="button"
              aria-label="Toggle Daily Profit Lock"
              onclick={() => dailyProfitLockEnabled = !dailyProfitLockEnabled}
              class="relative w-12 h-6 rounded-full transition-colors duration-300 shrink-0 {dailyProfitLockEnabled ? 'bg-[#4edea3]' : 'bg-background border border-white/20'}"
            >
              <span class="absolute top-0.5 left-0.5 bg-white w-5 h-5 rounded-full transition-transform duration-300 {dailyProfitLockEnabled ? 'translate-x-6' : 'translate-x-0'}"></span>
            </button>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
            <div>
              <label for="daily-profit-target" class="block text-label-mono text-on-surface-variant uppercase tracking-wider mb-2">
                Target Profit Harian (%)
              </label>
              <input
                id="daily-profit-target"
                type="number"
                step="0.5"
                min="0"
                max="25"
                bind:value={dailyProfitTargetPct}
                class="w-full bg-background border border-white/10 rounded-lg px-4 py-3 text-on-surface focus:outline-none focus:border-primary focus:ring-1 focus:ring-primary transition-colors font-mono text-sm"
              />
              <p class="text-[11px] text-on-surface-variant mt-1">Jika profit terealisasi hari ini mencapai +{dailyProfitTargetPct}% (0 = nonaktif), Daily Profit Lock aktif hingga 00:00 WIB.</p>
            </div>
            <div>
              <label for="daily-max-loss" class="block text-label-mono text-on-surface-variant uppercase tracking-wider mb-2">
                Circuit Breaker Rugi Harian (%)
              </label>
              <input
                id="daily-max-loss"
                type="number"
                step="0.5"
                min="0.5"
                max="25"
                bind:value={dailyMaxLossPct}
                class="w-full bg-background border border-white/10 rounded-lg px-4 py-3 text-on-surface focus:outline-none focus:border-primary focus:ring-1 focus:ring-primary transition-colors font-mono text-sm"
              />
              <p class="text-[11px] text-on-surface-variant mt-1">Entry BUY baru otomatis diblokir jika rugi harian mencapai -{dailyMaxLossPct}%.</p>
            </div>
            <div>
              <label for="ai-min-confidence" class="block text-label-mono text-on-surface-variant uppercase tracking-wider mb-2">
                Minimum Confidence AI (%)
              </label>
              <input
                id="ai-min-confidence"
                type="number"
                step="5"
                min="30"
                max="95"
                bind:value={aiMinConfidence}
                class="w-full bg-background border border-white/10 rounded-lg px-4 py-3 text-on-surface focus:outline-none focus:border-primary focus:ring-1 focus:ring-primary transition-colors font-mono text-sm"
              />
              <p class="text-[11px] text-on-surface-variant mt-1">Sinyal BUY di bawah {aiMinConfidence}% otomatis ditahan oleh AI Fund Manager.</p>
            </div>
          </div>

          <div class="flex justify-end">
            <button
              type="button"
              onclick={saveConfig}
              disabled={isSaving}
              class="bg-primary text-background px-5 py-2.5 rounded-lg font-bold text-sm hover:bg-primary/90 transition-colors flex items-center gap-2 disabled:opacity-50"
            >
              <span class="material-symbols-outlined text-base">save</span>
              {isSaving ? 'Menyimpan...' : 'Simpan Pengaturan AI & Safety'}
            </button>
          </div>
        </div>

        <!-- Telegram Config -->
        <div class="pt-6 border-t border-white/10">
          <h3 class="text-title-md font-bold mb-4 flex items-center gap-2">
            <span class="material-symbols-outlined text-[#0088cc]">send</span> Notifikasi Telegram
          </h3>

          {#if !isAdmin}
            <div class="bg-[#0088cc]/10 border border-[#0088cc]/30 rounded-lg p-4 mb-4">
              <p class="text-sm text-[#0088cc] mb-2 font-bold">Cara Mendapatkan Chat ID Anda:</p>
              <ol class="text-sm text-on-surface-variant list-decimal list-inside space-y-1">
                <li>Buka Telegram dan cari bot resmi kami: <strong>@MixaTradeBot</strong> (atau bot resmi Admin).</li>
                <li>Klik tombol <strong>Start</strong> atau ketik <code>/start</code>.</li>
                <li>Atau Anda bisa menggunakan bot <strong>@userinfobot</strong> untuk melihat Chat ID Anda.</li>
                <li>Masukkan ID berupa angka (contoh: 123456789) ke dalam kolom di bawah ini.</li>
              </ol>
            </div>
          {/if}

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 mb-4">
            {#if isAdmin}
              <div>
                <label for="telegram-token" class="block text-label-mono text-on-surface-variant uppercase tracking-wider mb-2">Bot Token (Admin)</label>
                <input
                  id="telegram-token"
                  type="password"
                  bind:value={telegramToken}
                  class="w-full bg-background border border-white/10 rounded-lg px-4 py-3 text-on-surface focus:outline-none focus:border-primary focus:ring-1 focus:ring-primary transition-colors font-mono text-sm"
                  placeholder="Misal: 123456789:ABCdefGHI..."
                />
              </div>
            {/if}
            <div class={!isAdmin ? "sm:col-span-2" : ""}>
              <label for="telegram-chat-id" class="block text-label-mono text-on-surface-variant uppercase tracking-wider mb-2">Chat ID Anda</label>
              <input
                id="telegram-chat-id"
                type="text"
                bind:value={telegramChatId}
                class="w-full bg-background border border-white/10 rounded-lg px-4 py-3 text-on-surface focus:outline-none focus:border-primary focus:ring-1 focus:ring-primary transition-colors font-mono text-sm"
                placeholder="Misal: 987654321"
              />
            </div>
          </div>
          <button
            type="button"
            onclick={testTelegram}
            disabled={isTesting || !telegramChatId}
            class="w-full sm:w-auto bg-[#0088cc]/20 text-[#0088cc] border border-[#0088cc]/30 px-6 py-3 rounded-lg font-bold hover:bg-[#0088cc]/30 transition-colors flex items-center justify-center gap-2 disabled:opacity-50"
          >
            {#if isTesting}
              <span class="material-symbols-outlined animate-spin">refresh</span>
              Mengirim Ping...
            {:else}
              <span class="material-symbols-outlined">campaign</span>
              Test Ping
            {/if}
          </button>
        </div>

        <!-- Indodax Config -->
        <div class="pt-6 border-t border-white/10">
          <h3 class="text-title-md font-bold mb-4 flex items-center gap-2">
            <span class="material-symbols-outlined text-tertiary">key</span> API Key Indodax
          </h3>
          <div class="flex items-center justify-between gap-3 pt-2 border-t border-white/5">
            <div>
              <h4 class="text-sm font-bold text-on-surface">Kurasi Portofolio & Bot Management Otomatis (Rapat AI)</h4>
              <p class="text-xs text-on-surface-variant mt-0.5">
                Izinkan tim agen meriset pasar dan otomatis menambah, mengatur strategi/TP/SL/harga beli, menonaktifkan sementara, atau menghapus koin (tetap melarang penyentuhan koin yang sedang hold posisi).
              </p>
            </div>
            <button
              type="button"
              aria-label="Toggle Kurasi Portofolio Otomatis"
              onclick={() => aiPortfolioManagerEnabled = !aiPortfolioManagerEnabled}
              class="relative w-12 h-6 rounded-full transition-colors duration-300 shrink-0 {aiPortfolioManagerEnabled ? 'bg-[#4edea3]' : 'bg-background border border-white/20'}"
            >
              <span class="absolute top-0.5 left-0.5 bg-white w-5 h-5 rounded-full transition-transform duration-300 {aiPortfolioManagerEnabled ? 'translate-x-6' : 'translate-x-0'}"></span>
            </button>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label for="indodax-api-key" class="block text-label-mono text-on-surface-variant uppercase tracking-wider mb-2">API Key</label>
              <input
                id="indodax-api-key"
                type="password"
                bind:value={indodaxApiKey}
                class="w-full bg-background border border-white/10 rounded-lg px-4 py-3 text-on-surface focus:outline-none focus:border-primary focus:ring-1 focus:ring-primary transition-colors font-mono text-sm"
                placeholder="Indodax API Key..."
              />
            </div>
            <div>
              <label for="indodax-secret-key" class="block text-label-mono text-on-surface-variant uppercase tracking-wider mb-2">Secret Key</label>
              <input
                id="indodax-secret-key"
                type="password"
                bind:value={indodaxSecretKey}
                class="w-full bg-background border border-white/10 rounded-lg px-4 py-3 text-on-surface focus:outline-none focus:border-primary focus:ring-1 focus:ring-primary transition-colors font-mono text-sm"
                placeholder="Indodax Secret Key..."
              />
            </div>
          </div>
          <p class="text-xs text-on-surface-variant mt-3">Disimpan secara aman di database lokal Anda. Hanya masukkan jika Anda ingin bot mengeksekusi perdagangan sungguhan.</p>
        </div>
      </div>

      {#if showSuccess}
        <div class="absolute -top-3 right-4 bg-[#4edea3]/20 text-[#4edea3] border border-[#4edea3]/30 px-3 py-1 rounded text-xs font-bold animate-pulse">
          Berhasil Disimpan!
        </div>
      {/if}
    </div>

    <div>
      <p class="text-label-mono text-on-surface-variant uppercase tracking-wider mb-3">
        Model Populer ({aiProvider === 'openai_compatible' ? 'OpenAI-Compatible' : 'Google Gemini'})
      </p>
      <div class="flex flex-wrap gap-2">
        {#each popularModels as m}
          <button
            type="button"
            onclick={() => geminiModel = m}
            class="px-4 py-2 rounded-full border text-sm font-mono transition-colors {geminiModel === m ? 'bg-primary/20 border-primary text-primary' : 'bg-surface-container border-white/10 text-on-surface-variant hover:border-white/30 hover:text-on-surface'}"
          >
            {m}
          </button>
        {/each}
      </div>
    </div>
  </div>
</div>
