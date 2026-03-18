<script>
  import { ethers } from 'ethers';

  let accounts = [];        // todas las cuentas disponibles
  let selectedAccount = ''; // cuenta seleccionada
  let balance = '';
  let error = '';
  let loading = false;
  let loadingBalance = false;
  let networkName = '';
  let chainId = null;
  let symbol = 'ETH';
  let provider = null;

  // Conectar y obtener todas las cuentas
  async function conectarWallet() {
    error = '';
    loading = true;

    try {
      if (!window.ethereum) {
        error = 'Pali Wallet no detectada. Instálala primero.';
        loading = false;
        return;
      }

      // Primero pedimos permisos explícitos para que la wallet exponga todas las cuentas
      await window.ethereum.request({
        method: 'wallet_requestPermissions',
        params: [{ eth_accounts: {} }],
      });

      // Luego leemos todas las cuentas autorizadas
      accounts = await window.ethereum.request({ method: 'eth_accounts' });

      provider = new ethers.BrowserProvider(window.ethereum);

      // Leer info de la red
      const network = await provider.getNetwork();
      chainId = Number(network.chainId);
      networkName = network.name !== 'unknown' ? network.name : resolverNombreRed(chainId);
      symbol = resolverSimbolo(chainId);

      // Seleccionar la primera cuenta por defecto y cargar su saldo
      selectedAccount = accounts[0];
      await cargarSaldo(selectedAccount);

    } catch (err) {
      error = 'Error al conectar: ' + err.message;
    }

    loading = false;
  }

  // Cargar saldo de una cuenta específica
  async function cargarSaldo(addr) {
    loadingBalance = true;
    balance = '';
    try {
      const balanceWei = await provider.getBalance(addr);
      balance = ethers.formatEther(balanceWei);
    } catch (err) {
      error = 'Error al leer saldo: ' + err.message;
    }
    loadingBalance = false;
  }

  // Cuando el usuario cambia de cuenta en el selector
  async function cambiarCuenta(e) {
    selectedAccount = e.target.value;
    await cargarSaldo(selectedAccount);
  }

  function resolverNombreRed(id) {
    const redes = {
      1: 'Ethereum Mainnet', 5: 'Goerli Testnet',
      57: 'Syscoin NEVM', 5700: 'Syscoin Tanenbaum Testnet',
      570: 'Rollux Mainnet', 57000: 'Rollux Testnet', 1337: 'Red Local',
    };
    return redes[id] || `Chain ID: ${id}`;
  }

  function resolverSimbolo(id) {
    const s = { 1: 'ETH', 5: 'ETH', 57: 'SYS', 5700: 'TSYS', 570: 'SYS', 57000: 'TSYS', 1337: 'ETH' };
    return s[id] || 'TOKEN';
  }

  function shortAddress(addr) {
    return addr.slice(0, 6) + '...' + addr.slice(-4);
  }
</script>

<div class="page">
  <div class="card">

    <div class="icon">🔐</div>
    <h1>Pali Wallet</h1>
    <p class="subtitle">Conecta tu wallet y consulta tu saldo</p>

    <!-- Botón conectar -->
    {#if accounts.length === 0}
      <button class="btn" on:click={conectarWallet} disabled={loading}>
        {#if loading}
          <span class="spinner"></span> Conectando...
        {:else}
          Conectar Wallet
        {/if}
      </button>
    {/if}

    {#if error}
      <div class="error-box">⚠️ {error}</div>
    {/if}

    {#if accounts.length > 0}
      <div class="connected-badge">✅ Conectado · {networkName}</div>

      <!-- Selector de cuentas -->
      <div class="section-label">Selecciona una cuenta</div>
      <select class="account-select" on:change={cambiarCuenta} value={selectedAccount}>
        {#each accounts as acc}
          <option value={acc}>{shortAddress(acc)}</option>
        {/each}
      </select>

      <div class="divider"></div>

      <!-- Address completo -->
      <div class="data-row">
        <span class="label">Address</span>
        <span class="value mono" title={selectedAccount}>{shortAddress(selectedAccount)}</span>
      </div>

      <div class="divider"></div>

      <!-- Balance -->
      <div class="data-row">
        <span class="label">Balance</span>
        {#if loadingBalance}
          <span class="value muted">Cargando...</span>
        {:else}
          <span class="value balance">
            {parseFloat(balance).toFixed(6)} <span class="token">{symbol}</span>
          </span>
        {/if}
      </div>

      <div class="divider"></div>

      <!-- Red -->
      <div class="data-row">
        <span class="label">Red</span>
        <span class="value network-name">{networkName}</span>
      </div>

      <button class="btn outline" on:click={() => cargarSaldo(selectedAccount)}>
        🔄 Actualizar saldo
      </button>
    {/if}

  </div>
</div>

<style>
  :global(body) {
    margin: 0;
    background: #0f1117;
    font-family: 'Segoe UI', sans-serif;
  }

  .page {
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .card {
    background: #1a1d27;
    border: 1px solid #2a2d3e;
    border-radius: 20px;
    padding: 40px 36px;
    width: 100%;
    max-width: 400px;
    text-align: center;
    box-shadow: 0 8px 40px rgba(0,0,0,0.4);
  }

  .icon { font-size: 48px; margin-bottom: 12px; }

  h1 { color: #fff; font-size: 26px; margin: 0 0 6px; }

  .subtitle { color: #6b7280; font-size: 14px; margin: 0 0 28px; }

  .btn {
    width: 100%;
    padding: 14px;
    font-size: 15px;
    font-weight: 600;
    border: none;
    border-radius: 12px;
    cursor: pointer;
    background: linear-gradient(135deg, #ff6b35, #f7931a);
    color: white;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    margin-top: 8px;
  }

  .btn:disabled { opacity: 0.5; cursor: not-allowed; }

  .btn.outline {
    background: transparent;
    border: 1px solid #2a2d3e;
    color: #9ca3af;
    font-weight: 400;
    margin-top: 20px;
  }

  .btn.outline:hover { border-color: #ff6b35; color: #ff6b35; }

  .error-box {
    background: #2d1b1b;
    border: 1px solid #7f1d1d;
    color: #fca5a5;
    border-radius: 10px;
    padding: 12px;
    font-size: 13px;
    margin-top: 16px;
  }

  .connected-badge {
    display: inline-block;
    background: #14532d;
    color: #86efac;
    font-size: 12px;
    padding: 4px 14px;
    border-radius: 20px;
    margin-bottom: 20px;
  }

  .section-label {
    color: #6b7280;
    font-size: 12px;
    text-transform: uppercase;
    letter-spacing: 0.05em;
    margin-bottom: 8px;
    text-align: left;
  }

  /* Selector de cuentas */
  .account-select {
    width: 100%;
    background: #0f1117;
    border: 1px solid #2a2d3e;
    border-radius: 10px;
    color: #f3f4f6;
    font-size: 14px;
    font-family: monospace;
    padding: 10px 14px;
    cursor: pointer;
    appearance: none;
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 12 12'%3E%3Cpath fill='%236b7280' d='M6 8L1 3h10z'/%3E%3C/svg%3E");
    background-repeat: no-repeat;
    background-position: right 14px center;
    margin-bottom: 16px;
  }

  .account-select:focus { outline: none; border-color: #ff6b35; }

  .data-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 12px 0;
  }

  .label {
    color: #6b7280;
    font-size: 13px;
    text-transform: uppercase;
    letter-spacing: 0.05em;
  }

  .value { color: #f3f4f6; font-size: 15px; }

  .muted { color: #6b7280; font-size: 14px; }

  .mono {
    font-family: monospace;
    background: #0f1117;
    padding: 4px 10px;
    border-radius: 6px;
    font-size: 13px;
  }

  .balance { font-size: 20px; font-weight: 700; color: #fff; }

  .token { color: #f7931a; font-size: 14px; }

  .network-name { color: #a78bfa; font-size: 13px; }

  .divider { height: 1px; background: #2a2d3e; }

  .spinner {
    width: 14px;
    height: 14px;
    border: 2px solid rgba(255,255,255,0.3);
    border-top-color: white;
    border-radius: 50%;
    animation: spin 0.7s linear infinite;
    display: inline-block;
  }

  @keyframes spin { to { transform: rotate(360deg); } }
</style>
