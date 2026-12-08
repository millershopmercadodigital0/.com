<!doctype html>
<html lang="pt" dir="ltr">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
  <title>China Center</title>
  <meta name="apple-mobile-web-app-title" content="China Center">
  <meta name="application-name" content="China Center">
  <meta name="mobile-web-app-capable" content="yes">
  <meta name="apple-mobile-web-app-capable" content="yes">
  <meta name="apple-mobile-web-app-status-bar-style" content="default">

  <style>
    :root {
      --cor-principal: #ee4d2d;
      --cor-secundaria: #ff7337;
      --cor-laranja-escuro: #d73211;
      --cor-fundo: #f5f5f5;
      --cor-card: #ffffff;
      --cor-texto: #222222;
      --cor-suave: #666666;
      --cor-borda: #dcdcdc;
      --cor-erro: #c62828;
      --cor-sucesso: #1b5e20;
      --cor-aviso-bg: #fff5f2;
    }
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif; }
    body { background-color: var(--cor-fundo); color: var(--cor-texto); overflow-x: hidden; min-height: 100dvh; }
    @keyframes fadeSlideUp { from { opacity: 0; transform: translateY(18px) scale(0.98); } to { opacity: 1; transform: translateY(0) scale(1); } }
    @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }
    #auth-gate { min-height: 100dvh; display: flex; align-items: center; justify-content: center; padding: 20px; background: linear-gradient(160deg, rgba(238, 77, 45, 0.12), rgba(255, 115, 55, 0.06)), var(--cor-fundo); }
    #auth-gate.hidden { display: none; }
    .auth-card { background: var(--cor-card); width: 100%; max-width: 500px; border-radius: 16px; box-shadow: 0 12px 32px rgba(0, 0, 0, 0.1); overflow: hidden; animation: fadeSlideUp 0.35s ease both; }
    .auth-header { background: linear-gradient(135deg, var(--cor-principal), var(--cor-secundaria)); color: #ffffff; padding: 22px 20px; text-align: center; }
    .auth-header h1 { font-size: 1.45rem; font-weight: 800; }
    .auth-header p { font-size: 0.88rem; opacity: 0.95; margin-top: 4px; }
    .auth-body { padding: 22px; }
    .form-group { margin-bottom: 15px; }
    .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
    @media (max-width: 520px) { .form-row { grid-template-columns: 1fr; } }
    label { display: block; font-size: 0.88rem; font-weight: 700; margin-bottom: 6px; color: var(--cor-texto); }
    .obrigatorio { color: var(--cor-principal); }
    .input-senha-wrapper { position: relative; display: flex; align-items: center; }
    .input-senha-wrapper input { padding-right: 72px; }
    .btn-toggle-senha { position: absolute; right: 10px; background: transparent; border: none; color: var(--cor-principal); font-size: 0.8rem; font-weight: 700; cursor: pointer; padding: 4px 6px; }
    input, select, textarea { width: 100%; padding: 11px 12px; border: 1.5px solid var(--cor-borda); border-radius: 10px; font-size: 0.96rem; color: var(--cor-texto); background: #ffffff; transition: border-color 0.2s ease, box-shadow 0.2s ease; }
    input:focus, select:focus, textarea:focus { outline: none; border-color: var(--cor-principal); box-shadow: 0 0 0 3px rgba(238, 77, 45, 0.14); }
    input.campo-invalido, select.campo-invalido { border-color: var(--cor-erro); background-color: #fffafa; }
    .dica-campo { font-size: 0.78rem; color: var(--cor-suave); margin-top: 4px; }
    .mensagem-feedback { padding: 11px 13px; border-radius: 9px; font-size: 0.88rem; font-weight: 600; margin-bottom: 14px; display: none; line-height: 1.35; }
    .mensagem-feedback.erro { display: block; background: #ffebee; color: var(--cor-erro); border: 1px solid #ffcdd2; }
    .mensagem-feedback.sucesso { display: block; background: #e8f5e9; color: var(--cor-sucesso); border: 1px solid #c8e6c9; }
    .btn-primario { width: 100%; background: linear-gradient(135deg, var(--cor-principal), var(--cor-secundaria)); color: #ffffff; border: none; padding: 13px; border-radius: 10px; font-size: 1rem; font-weight: 700; cursor: pointer; box-shadow: 0 4px 12px rgba(238, 77, 45, 0.28); transition: transform 0.2s ease, background 0.2s ease; display: inline-flex; align-items: center; justify-content: center; gap: 8px; }
    .btn-primario:hover { background: linear-gradient(135deg, var(--cor-laranja-escuro), var(--cor-principal)); transform: translateY(-1px); }
    .btn-primario:active { transform: scale(0.98); }
    .conteudo-oculto { display: none !important; }
    .conteudo-visivel { display: block; }
    #action-loader { position: fixed; inset: 0; width: 100vw; min-height: 100dvh; background: rgba(18, 18, 18, 0.72); backdrop-filter: blur(4px); display: flex; align-items: center; justify-content: center; z-index: 9999; opacity: 0; visibility: hidden; pointer-events: none; transition: opacity 0.22s ease, visibility 0.22s ease; padding: 20px; }
    #action-loader.active { opacity: 1; visibility: visible; pointer-events: auto; }
    .action-loader-box { background: #ffffff; color: var(--cor-texto); border-radius: 16px; padding: 24px 28px; max-width: 360px; width: 100%; text-align: center; box-shadow: 0 16px 36px rgba(0, 0, 0, 0.25); }
    .spinner-orange { width: 44px; height: 44px; border: 4px solid rgba(238, 77, 45, 0.2); border-top-color: var(--cor-principal); border-radius: 50%; animation: spin 0.8s linear infinite; margin: 0 auto 14px; }
    .action-loader-title { font-size: 1rem; font-weight: 700; color: var(--cor-principal); margin-bottom: 6px; }
    .action-loader-product { font-size: 0.9rem; color: #555555; line-height: 1.35; }
    header { background: linear-gradient(135deg, var(--cor-principal), var(--cor-secundaria)); color: white; padding: 16px 20px; position: sticky; top: 0; z-index: 100; box-shadow: 0 4px 16px rgba(238, 77, 45, 0.25); display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 12px; }
    .header-titulo h1 { font-size: 1.4rem; font-weight: 800; }
    .header-titulo p { font-size: 0.86rem; opacity: 0.95; margin-top: 2px; }
    .header-acoes { display: flex; flex-wrap: wrap; align-items: center; gap: 10px; font-size: 0.88rem; font-weight: 600; }
    .btn-header { background: rgba(255, 255, 255, 0.2); color: #ffffff; border: 1px solid rgba(255, 255, 255, 0.65); padding: 8px 13px; border-radius: 9px; font-size: 0.86rem; font-weight: 700; cursor: pointer; display: inline-flex; align-items: center; gap: 6px; transition: background 0.2s ease, transform 0.15s ease; }
    .btn-header:hover { background: rgba(255, 255, 255, 0.32); }
    .btn-header:active { transform: scale(0.98); }
    .badge-contador { background: #ffffff; color: var(--cor-principal); font-weight: 800; font-size: 0.78rem; padding: 2px 7px; border-radius: 999px; }
    .container { max-width: 1400px; margin: 22px auto; padding: 0 16px 48px; }
    .barra-filtros { background: var(--cor-card); border-radius: 14px; padding: 16px; box-shadow: 0 3px 12px rgba(0, 0, 0, 0.06); margin-bottom: 22px; display: flex; flex-direction: column; gap: 12px; }
    .pesquisa-wrapper { display: flex; gap: 10px; flex-wrap: wrap; }
    .pesquisa-wrapper input { flex: 1; min-width: 220px; }
    .categorias-lista { display: flex; flex-wrap: wrap; gap: 8px; }
    .chip-categoria { padding: 7px 14px; border-radius: 999px; border: 1.5px solid var(--cor-borda); background: #ffffff; color: var(--cor-texto); font-size: 0.85rem; font-weight: 700; cursor: pointer; transition: all 0.2s ease; }
    .chip-categoria:hover { border-color: var(--cor-principal); color: var(--cor-principal); }
    .chip-categoria.ativo { background: var(--cor-principal); border-color: var(--cor-principal); color: #ffffff; }
    .banners-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(270px, 1fr)); gap: 20px; }
    .banner-card { background: var(--cor-card); border-radius: 14px; overflow: hidden; box-shadow: 0 4px 14px rgba(0, 0, 0, 0.08); transition: transform 0.28s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.28s ease; display: flex; flex-direction: column; animation: fadeSlideUp 0.45s ease both; animation-delay: calc(min(var(--i, 0), 20) * 25ms); }
    .banner-card:hover { transform: translateY(-6px) scale(1.01); box-shadow: 0 14px 26px rgba(0, 0, 0, 0.14); }
    .banner-img-wrapper { width: 100%; height: 220px; overflow: hidden; background-color: #eaeaea; cursor: pointer; }
    .banner-img { width: 100%; height: 100%; object-fit: cover; display: block; transition: transform 0.45s cubic-bezier(0.22, 1, 0.36, 1); }
    .banner-card:hover .banner-img { transform: scale(1.07); }
    .banner-info { padding: 14px 16px 18px; display: flex; flex-direction: column; gap: 10px; flex: 1; justify-content: space-between; }
    .banner-categoria { font-size: 0.76rem; font-weight: 700; text-transform: uppercase; letter-spacing: 0.04em; color: var(--cor-suave); }
    .banner-titulo { font-size: 1rem; font-weight: 700; color: var(--cor-texto); line-height: 1.35; margin-top: 2px; }
    .banner-preco { font-size: 1.12rem; font-weight: 800; color: var(--cor-principal); margin-top: 4px; }
    .card-botoes { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
    .banner-acao { width: 100%; background: linear-gradient(135deg, var(--cor-principal), var(--cor-secundaria)); color: #ffffff; border: none; padding: 10px 10px; border-radius: 9px; font-size: 0.88rem; font-weight: 700; cursor: pointer; transition: transform 0.15s ease, background 0.2s ease; }
    .banner-acao:hover { background: linear-gradient(135deg, var(--cor-laranja-escuro), var(--cor-principal)); }
    .banner-acao:active { transform: scale(0.98); }
    .btn-secundario { width: 100%; background: #ffffff; color: var(--cor-principal); border: 1.5px solid var(--cor-principal); padding: 9px 10px; border-radius: 9px; font-size: 0.88rem; font-weight: 700; cursor: pointer; transition: background 0.2s ease, color 0.2s ease; }
    .btn-secundario:hover { background: var(--cor-aviso-bg); }
    .estado-vazio { grid-column: 1 / -1; background: var(--cor-card); border-radius: 14px; padding: 36px 20px; text-align: center; color: var(--cor-suave); box-shadow: 0 3px 12px rgba(0, 0, 0, 0.05); }
    #cart-backdrop { position: fixed; inset: 0; background: rgba(0, 0, 0, 0.5); z-index: 400; opacity: 0; visibility: hidden; transition: opacity 0.22s ease, visibility 0.22s ease; }
    #cart-backdrop.open { opacity: 1; visibility: visible; }
    #cart-drawer { position: fixed; top: 0; right: 0; width: min(420px, 100vw); height: 100dvh; background: var(--cor-card); z-index: 500; box-shadow: -8px 0 28px rgba(0, 0, 0, 0.18); display: flex; flex-direction: column; transform: translateX(100%); transition: transform 0.28s cubic-bezier(0.22, 1, 0.36, 1); }
    #cart-drawer.open { transform: translateX(0); }
    .drawer-header { padding: 18px 20px; border-bottom: 1px solid var(--cor-borda); display: flex; align-items: center; justify-content: space-between; }
    .drawer-header h2 { font-size: 1.15rem; font-weight: 800; }
    .btn-fechar { background: #f2f2f2; border: none; width: 34px; height: 34px; border-radius: 50%; font-size: 1.1rem; font-weight: 700; cursor: pointer; color: var(--cor-texto); }
    .drawer-body { flex: 1; overflow-y: auto; padding: 16px 20px; display: flex; flex-direction: column; gap: 12px; }
    .cart-item { display: flex; gap: 12px; align-items: center; background: #fafafa; border: 1px solid var(--cor-borda); border-radius: 12px; padding: 10px; }
    .cart-item img { width: 64px; height: 64px; object-fit: cover; border-radius: 8px; flex-shrink: 0; }
    .cart-item-info { flex: 1; min-width: 0; }
    .cart-item-titulo { font-size: 0.9rem; font-weight: 700; line-height: 1.25; }
    .cart-item-preco { font-size: 0.88rem; font-weight: 800; color: var(--cor-principal); margin-top: 3px; }
    .qty-controles { display: flex; align-items: center; gap: 6px; margin-top: 8px; }
    .btn-qty { width: 26px; height: 26px; border-radius: 6px; border: 1px solid var(--cor-borda); background: #ffffff; font-weight: 800; cursor: pointer; }
    .btn-remover { background: transparent; border: none; color: var(--cor-erro); font-size: 0.8rem; font-weight: 700; cursor: pointer; margin-left: auto; }
    .drawer-footer { padding: 16px 20px; border-top: 1px solid var(--cor-borda); background: #fafafa; }
    .total-linha { display: flex; justify-content: space-between; align-items: center; font-size: 1.05rem; font-weight: 800; margin-bottom: 12px; }
    .total-valor { color: var(--cor-principal); font-size: 1.2rem; }
    #modal-backdrop { position: fixed; inset: 0; background: rgba(0, 0, 0, 0.58); z-index: 600; display: none; align-items: center; justify-content: center; padding: 18px; }
    #modal-backdrop.open { display: flex; }
    .modal-card { background: var(--cor-card); width: 100%; max-width: 520px; border-radius: 16px; overflow: hidden; box-shadow: 0 18px 40px rgba(0, 0, 0, 0.25); animation: fadeSlideUp 0.25s ease both; }
    .modal-img { width: 100%; height: 250px; object-fit: cover; display: block; }
    .modal-body { padding: 18px 20px 22px; }
    .modal-topo { display: flex; justify-content: space-between; align-items: flex-start; gap: 12px; }
    .modal-titulo { font-size: 1.2rem; font-weight: 800; }
    .modal-preco { font-size: 1.2rem; font-weight: 800; color: var(--cor-principal); margin: 8px 0 10px; }
    .modal-descricao { font-size: 0.92rem; color: #444444; line-height: 1.45; margin-bottom: 16px; }
    #toast { position: fixed; bottom: 20px; left: 50%; transform: translateX(-50%) translateY(24px); background: #222222; color: #ffffff; padding: 11px 18px; border-radius: 999px; font-size: 0.88rem; font-weight: 600; z-index: 9000; opacity: 0; pointer-events: none; transition: opacity 0.22s ease, transform 0.22s ease; box-shadow: 0 8px 20px rgba(0, 0, 0, 0.22); max-width: calc(100vw - 32px); text-align: center; }
    #toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }
  </style>
</head>
<body>
  <section id="auth-gate" aria-label="Registo">
    <div class="auth-card">
      <div class="auth-header">
        <h1>China Center</h1>
        <p>Crie a sua conta para entrar na loja</p>
      </div>
      <div class="auth-body">
        <div id="auth-feedback" class="mensagem-feedback" role="alert"></div>

        <form id="register-form" novalidate>
          <div class="form-group">
            <label for="reg-name">Nome Completo <span class="obrigatorio">*</span></label>
            <input type="text" id="reg-name" name="reg_name" autocomplete="name" placeholder="Ex.: João Silva">
          </div>
          <div class="form-row">
            <div class="form-group">
              <label for="reg-phone">Número de Telefone <span class="obrigatorio">*</span></label>
              <input type="tel" id="reg-phone" name="reg_phone" autocomplete="tel" inputmode="tel" placeholder="Ex.: 841234567">
              <div class="dica-campo">9 dígitos</div>
            </div>
            <div class="form-group">
              <label for="reg-province">Província <span class="obrigatorio">*</span></label>
              <select id="reg-province" name="reg_province">
                <option value="">Selecione...</option>
                <option value="Maputo Cidade">Maputo Cidade</option>
                <option value="Maputo Província">Maputo Província</option>
                <option value="Gaza">Gaza</option>
                <option value="Inhambane">Inhambane</option>
                <option value="Sofala">Sofala</option>
                <option value="Manica">Manica</option>
                <option value="Tete">Tete</option>
                <option value="Zambézia">Zambézia</option>
                <option value="Nampula">Nampula</option>
                <option value="Cabo Delgado">Cabo Delgado</option>
                <option value="Niassa">Niassa</option>
              </select>
            </div>
          </div>
          <div class="form-group">
            <label for="reg-city">Cidade / Bairro de Entrega <span class="obrigatorio">*</span></label>
            <input type="text" id="reg-city" name="reg_city" autocomplete="address-level2" placeholder="Ex.: Bairro Central">
          </div>
          <div class="form-row">
            <div class="form-group">
              <label for="reg-password">Palavra-passe <span class="obrigatorio">*</span></label>
              <div class="input-senha-wrapper">
                <input type="password" id="reg-password" name="reg_password" autocomplete="new-password" placeholder="Mínimo 6 caracteres">
                <button type="button" class="btn-toggle-senha" data-target="reg-password">Mostrar</button>
              </div>
            </div>
            <div class="form-group">
              <label for="reg-password-confirm">Confirmar <span class="obrigatorio">*</span></label>
              <div class="input-senha-wrapper">
                <input type="password" id="reg-password-confirm" name="reg_password_confirm" autocomplete="new-password" placeholder="Repita a palavra-passe">
                <button type="button" class="btn-toggle-senha" data-target="reg-password-confirm">Mostrar</button>
              </div>
            </div>
          </div>
          <button type="submit" class="btn-primario">Criar Conta e Entrar</button>
        </form>
      </div>
    </div>
  </section>

  <div id="storefront" class="conteudo-oculto">
    <header>
      <div class="header-titulo">
        <h1>China Center</h1>
        <p id="header-subtitulo">100 banners e ofertas do dia</p>
      </div>
      <div class="header-acoes">
        <span id="user-greeting">Olá!</span>
        <button type="button" id="open-cart-btn" class="btn-header">Carrinho <span id="cart-count" class="badge-contador">0</span></button>
      </div>
    </header>
    <main class="container">
      <section class="barra-filtros" aria-label="Pesquisa e categorias">
        <div class="pesquisa-wrapper">
          <input type="search" id="search-input" placeholder="Pesquisar entre 100 produtos..." aria-label="Pesquisar produtos">
          <button type="button" id="clear-filters-btn" class="btn-secundario" style="width: auto; padding: 0 16px;">Limpar</button>
        </div>
        <div id="categories-bar" class="categorias-lista" role="tablist" aria-label="Categorias"></div>
      </section>
      <div id="products-grid" class="banners-grid"></div>
    </main>
  </div>

  <div id="cart-backdrop"></div>
  <aside id="cart-drawer" aria-label="Carrinho de compras" aria-hidden="true">
    <div class="drawer-header">
      <h2>O Seu Carrinho</h2>
      <button type="button" id="close-cart-btn" class="btn-fechar" aria-label="Fechar carrinho">✕</button>
    </div>
    <div id="cart-items" class="drawer-body"></div>
    <div class="drawer-footer">
      <div class="total-linha"><span>Total</span><span id="cart-total" class="total-valor">0 MT</span></div>
      <button type="button" id="checkout-btn" class="btn-primario">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
        Enviar Encomenda via WhatsApp
      </button>
    </div>
  </aside>

  <div id="modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="modal-titulo">
    <div class="modal-card">
      <img id="modal-img" class="modal-img" src="" alt="">
      <div class="modal-body">
        <div class="modal-topo">
          <div>
            <div id="modal-categoria" class="banner-categoria"></div>
            <h2 id="modal-titulo" class="modal-titulo"></h2>
          </div>
          <button type="button" id="close-modal-btn" class="btn-fechar" aria-label="Fechar detalhes">✕</button>
        </div>
        <div id="modal-preco" class="modal-preco"></div>
        <p id="modal-descricao" class="modal-descricao"></p>
        <button type="button" id="modal-add-btn" class="btn-primario">Adicionar ao Carrinho</button>
      </div>
    </div>
  </div>

  <div id="action-loader" aria-live="polite" aria-busy="false">
    <div class="action-loader-box">
      <div class="spinner-orange"></div>
      <div id="loader-title" class="action-loader-title">A processar...</div>
      <div id="loader-product" class="action-loader-product">Aguarde um instante.</div>
    </div>
  </div>

  <div id="toast" role="status" aria-live="polite"></div>

  <script>
    const SESSION_KEY = 'miller_shop_session_v1';
    const USERS_KEY = 'miller_shop_users_v1';
    const CART_PREFIX = 'miller_shop_cart_v1_';
    const SESSION_DURATION_MS = 365 * 24 * 60 * 60 * 1000; // 1 ano

    /* >>> Número de WhatsApp que recebe as encomendas (formato internacional, sem + nem espaços) */
    const WHATSAPP_ENCOMENDAS = '258835985354';

    let telefoneAtual = null;

    /* ---------- Armazenamento com fallback ---------- */
    const MemStore = Object.create(null);
    let storageTipo = 'memoria';
    (function detectarStorage() {
      try { const t = '__t__'; localStorage.setItem(t, '1'); localStorage.removeItem(t); storageTipo = 'local'; return; } catch (_) {}
      try { const t = '__t__'; sessionStorage.setItem(t, '1'); sessionStorage.removeItem(t); storageTipo = 'session'; return; } catch (_) {}
      storageTipo = 'memoria';
    })();
    function storageGet(c) {
      if (storageTipo === 'local') { try { return localStorage.getItem(c); } catch (_) {} }
      if (storageTipo === 'session') { try { return sessionStorage.getItem(c); } catch (_) {} }
      return Object.prototype.hasOwnProperty.call(MemStore, c) ? MemStore[c] : null;
    }
    function storageSet(c, v) {
      if (storageTipo === 'local') { try { localStorage.setItem(c, v); return; } catch (_) {} }
      if (storageTipo === 'session') { try { sessionStorage.setItem(c, v); return; } catch (_) {} }
      MemStore[c] = v;
    }
    function storageRemove(c) {
      if (storageTipo === 'local') { try { localStorage.removeItem(c); return; } catch (_) {} }
      if (storageTipo === 'session') { try { sessionStorage.removeItem(c); return; } catch (_) {} }
      delete MemStore[c];
    }
    function lerJSON(c, p) { try { const r = storageGet(c); return r ? JSON.parse(r) : p; } catch (_) { return p; } }
    function gravarJSON(c, v) { try { storageSet(c, JSON.stringify(v)); } catch (_) {} }

    /* ---------- Imagens ---------- */
    const IMAGENS_POR_NUMERO = {
      1:'https://i.supaimg.com/ce1ff3e9-dd3d-4496-a640-d7217a89201d.jpg',3:'https://picsum.photos/id/1018/600/450',4:'https://picsum.photos/id/1019/600/450',5:'https://picsum.photos/id/1020/600/450',
      6:'https://picsum.photos/id/1021/600/450',7:'https://picsum.photos/id/1022/600/450',8:'https://picsum.photos/id/1023/600/450',9:'https://picsum.photos/id/1024/600/450',10:'https://picsum.photos/id/1025/600/450',
      11:'https://picsum.photos/id/1026/600/450',12:'https://picsum.photos/id/1027/600/450',13:'https://picsum.photos/id/1028/600/450',14:'https://picsum.photos/id/1029/600/450',15:'https://picsum.photos/id/1031/600/450',
      16:'https://picsum.photos/id/1032/600/450',17:'https://picsum.photos/id/1033/600/450',18:'https://picsum.photos/id/1035/600/450',19:'https://picsum.photos/id/1036/600/450',20:'https://picsum.photos/id/1037/600/450',
      21:'https://picsum.photos/id/1038/600/450',22:'https://picsum.photos/id/1039/600/450',23:'https://picsum.photos/id/1040/600/450',24:'https://picsum.photos/id/1041/600/450',25:'https://picsum.photos/id/1042/600/450',
      26:'https://picsum.photos/id/1043/600/450',27:'https://picsum.photos/id/1044/600/450',28:'https://picsum.photos/id/1045/600/450',29:'https://picsum.photos/id/1047/600/450',30:'https://picsum.photos/id/1048/600/450',
      31:'https://picsum.photos/id/1049/600/450',32:'https://picsum.photos/id/1050/600/450',33:'https://picsum.photos/id/1051/600/450',34:'https://picsum.photos/id/1052/600/450',35:'https://picsum.photos/id/1053/600/450',
      36:'https://picsum.photos/id/1054/600/450',37:'https://picsum.photos/id/1055/600/450',38:'https://picsum.photos/id/1056/600/450',39:'https://picsum.photos/id/1057/600/450',40:'https://picsum.photos/id/1058/600/450',
      41:'https://picsum.photos/id/1059/600/450',42:'https://picsum.photos/id/1060/600/450',43:'https://picsum.photos/id/1061/600/450',44:'https://picsum.photos/id/1062/600/450',45:'https://picsum.photos/id/1063/600/450',
      46:'https://picsum.photos/id/1064/600/450',47:'https://picsum.photos/id/1065/600/450',48:'https://picsum.photos/id/1066/600/450',49:'https://picsum.photos/id/1067/600/450',50:'https://picsum.photos/id/1068/600/450',
      51:'https://picsum.photos/id/1069/600/450',52:'https://picsum.photos/id/1070/600/450',53:'https://picsum.photos/id/1071/600/450',54:'https://picsum.photos/id/1072/600/450',55:'https://picsum.photos/id/1073/600/450',
      56:'https://picsum.photos/id/1074/600/450',57:'https://picsum.photos/id/1075/600/450',58:'https://picsum.photos/id/1076/600/450',59:'https://picsum.photos/id/1077/600/450',60:'https://picsum.photos/id/1078/600/450',
      61:'https://picsum.photos/id/1079/600/450',62:'https://picsum.photos/id/1080/600/450',63:'https://picsum.photos/id/1081/600/450',64:'https://picsum.photos/id/1082/600/450',65:'https://picsum.photos/id/1083/600/450',
      66:'https://picsum.photos/id/1084/600/450',67:'https://picsum.photos/id/1085/600/450',68:'https://picsum.photos/id/1086/600/450',69:'https://picsum.photos/id/1087/600/450',70:'https://picsum.photos/id/1088/600/450',
      71:'https://picsum.photos/id/1089/600/450',72:'https://picsum.photos/id/1090/600/450',73:'https://picsum.photos/id/1091/600/450',74:'https://picsum.photos/id/1092/600/450',75:'https://picsum.photos/id/1093/600/450',
      76:'https://picsum.photos/id/1094/600/450',77:'https://picsum.photos/id/1095/600/450',78:'https://picsum.photos/id/1096/600/450',79:'https://picsum.photos/id/1097/600/450',80:'https://picsum.photos/id/1098/600/450',
      81:'https://picsum.photos/id/1099/600/450',82:'https://picsum.photos/id/1100/600/450',83:'https://picsum.photos/id/1101/600/450',84:'https://picsum.photos/id/1102/600/450',85:'https://picsum.photos/id/1103/600/450',
      86:'https://picsum.photos/id/1104/600/450',87:'https://picsum.photos/id/1105/600/450',88:'https://picsum.photos/id/1106/600/450',89:'https://picsum.photos/id/1107/600/450',90:'https://picsum.photos/id/1108/600/450',
      91:'https://picsum.photos/id/1109/600/450',92:'https://picsum.photos/id/1110/600/450',93:'https://picsum.photos/id/1111/600/450',94:'https://picsum.photos/id/1112/600/450',95:'https://picsum.photos/id/1113/600/450',
      96:'https://picsum.photos/id/1114/600/450',97:'https://picsum.photos/id/1115/600/450',98:'https://picsum.photos/id/1116/600/450',99:'https://picsum.photos/id/1117/600/450',100:'https://picsum.photos/id/1118/600/450'
    };

    function criarSvgFallback(label, bg1, bg2) {
      const textoLimpo = String(label || 'OFERTA').slice(0, 14).replace(/[<>&"]/g, '');
      const svg = `<svg xmlns="http://www.w3.org/2000/svg" width="600" height="450" viewBox="0 0 600 450"><defs><linearGradient id="g" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="${bg1}"/><stop offset="100%" stop-color="${bg2}"/></linearGradient></defs><rect width="600" height="450" fill="url(#g)"/><circle cx="300" cy="190" r="86" fill="rgba(255,255,255,0.2)"/><text x="300" y="202" text-anchor="middle" fill="#ffffff" font-family="sans-serif" font-size="30" font-weight="800">${textoLimpo}</text><text x="300" y="340" text-anchor="middle" fill="rgba(255,255,255,0.92)" font-family="sans-serif" font-size="18" font-weight="600">China Center</text></svg>`;
      return 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(svg);
    }

    const PALETAS = [['#ee4d2d','#ff7337'],['#d73211','#ff9966'],['#2c3e50','#4ca1af'],['#8e2de2','#4a00e0'],['#11998e','#38ef7d'],['#f7971e','#ffd200'],['#e65c00','#f9d423'],['#1f4037','#99f2c8']];

    const CATALOGO_BASE = [
      { nome:'Auscultadores Sem Fios Bluetooth', categoria:'Eletrónica', preco:1850, tag:'AUDIO BT', desc:'Som nítido, bateria de longa duração e encaixe confortável.' },
      { nome:'Relógio Inteligente Fitness', categoria:'Eletrónica', preco:2400, tag:'SMARTWATCH', desc:'Monitorização de passos, ritmo cardíaco, sono e notificações.' },
      { nome:'Mochila Urbana Resistente à Água', categoria:'Acessórios', preco:1590, tag:'MOCHILA', desc:'Compartimento acolchoado e tecido resistente à chuva ligeira.' },
      { nome:'Ténis Casual para o Dia a Dia', categoria:'Calçado', preco:2950, tag:'TÉNIS', desc:'Sola leve e amortecimento confortável para o dia a dia.' },
      { nome:'Garrafa Térmica em Aço Inox 1L', categoria:'Casa & Estilo', preco:1150, tag:'THERMOS 1L', desc:'Mantém bebidas frias ou quentes por horas com tampa antifugas.' },
      { nome:'Candeeiro de Mesa LED Recarregável', categoria:'Casa & Estilo', preco:1450, tag:'LED LAMP', desc:'Iluminação ajustável sem fios para secretária ou leitura.' },
      { nome:'Power Bank Rápido 20.000 mAh', categoria:'Eletrónica', preco:2150, tag:'POWER 20K', desc:'Carregamento rápido com visor digital de bateria.' },
      { nome:'Coluna Portátil à Prova de Água', categoria:'Eletrónica', preco:2690, tag:'SPEAKER', desc:'Áudio potente com graves reforçados e boa autonomia.' },
      { nome:'Carteira Executiva em Couro Sintético', categoria:'Acessórios', preco:890, tag:'CARTEIRA', desc:'Design fino com compartimentos para cartões e notas.' },
      { nome:'Sandálias Confortáveis de Verão', categoria:'Calçado', preco:980, tag:'SANDÁLIAS', desc:'Palmilha macia e sola antiderrapante para uso diário.' },
      { nome:'Conjunto de Panelas Antiaderentes', categoria:'Casa & Estilo', preco:3850, tag:'COZINHA', desc:'Distribuição uniforme de calor e limpeza fácil.' },
      { nome:'Câmara de Segurança Wi-Fi Interior', categoria:'Eletrónica', preco:2290, tag:'CAM WIFI', desc:'Visão noturna, áudio bidirecional e controlo remoto.' },
      { nome:'Óculos de Sol UV400 Clássicos', categoria:'Acessórios', preco:1120, tag:'OCULOS UV', desc:'Lentes com proteção solar completa e armação leve.' },
      { nome:'Botas de Caminhada Resistentes', categoria:'Calçado', preco:3490, tag:'BOTAS', desc:'Aderência reforçada e suporte no tornozelo.' },
      { nome:'Ferro a Vapor Compacto para Roupa', categoria:'Casa & Estilo', preco:1680, tag:'FERRO VAPOR', desc:'Aquecimento rápido e base antiaderente.' }
    ];

    function gerar100Banners() {
      const lista = [];
      for (let i = 1; i <= 100; i++) {
        const base = CATALOGO_BASE[(i - 1) % CATALOGO_BASE.length];
        const ciclo = Math.floor((i - 1) / CATALOGO_BASE.length);
        const paleta = PALETAS[(i - 1) % PALETAS.length];
        const sufixo = ciclo > 0 ? ` — Edição #${i}` : ` #${i}`;
        const precoAjustado = base.preco + ((i * 75) % 900);
        const fallbackUrl = criarSvgFallback(`${base.tag} ${i}`, paleta[0], paleta[1]);
        const urlExterna = IMAGENS_POR_NUMERO[i];
        const imagemFinal = (typeof urlExterna === 'string' && urlExterna.trim() !== '') ? urlExterna : fallbackUrl;
        lista.push({ id:`p${i}`, numero:i, titulo:`${base.nome}${sufixo}`, categoria:base.categoria, precoNum:precoAjustado, imagem:imagemFinal, fallbackImagem:fallbackUrl, descricao:`${base.desc} Item #${i} em destaque com entrega rápida.` });
      }
      return lista;
    }

    const PRODUTOS = gerar100Banners();
    const CATEGORIAS = ['Todas','Eletrónica','Acessórios','Calçado','Casa & Estilo'];

    const authGate = document.getElementById('auth-gate');
    const storefront = document.getElementById('storefront');
    const registerForm = document.getElementById('register-form');
    const feedbackEl = document.getElementById('auth-feedback');
    const productsGrid = document.getElementById('products-grid');
    const categoriesBar = document.getElementById('categories-bar');
    const searchInput = document.getElementById('search-input');
    const clearFiltersBtn = document.getElementById('clear-filters-btn');
    const userGreeting = document.getElementById('user-greeting');
    const headerSubtitulo = document.getElementById('header-subtitulo');
    const cartBackdrop = document.getElementById('cart-backdrop');
    const cartDrawer = document.getElementById('cart-drawer');
    const openCartBtn = document.getElementById('open-cart-btn');
    const closeCartBtn = document.getElementById('close-cart-btn');
    const cartItemsEl = document.getElementById('cart-items');
    const cartTotalEl = document.getElementById('cart-total');
    const cartCountEl = document.getElementById('cart-count');
    const checkoutBtn = document.getElementById('checkout-btn');
    const modalBackdrop = document.getElementById('modal-backdrop');
    const closeModalBtn = document.getElementById('close-modal-btn');
    const modalImg = document.getElementById('modal-img');
    const modalCategoria = document.getElementById('modal-categoria');
    const modalTitulo = document.getElementById('modal-titulo');
    const modalPreco = document.getElementById('modal-preco');
    const modalDescricao = document.getElementById('modal-descricao');
    const modalAddBtn = document.getElementById('modal-add-btn');
    const actionLoader = document.getElementById('action-loader');
    const loaderTitle = document.getElementById('loader-title');
    const loaderProduct = document.getElementById('loader-product');
    const toastEl = document.getElementById('toast');

    let categoriaAtiva = 'Todas';
    let termoPesquisa = '';
    let produtoModalAtual = null;
    let toastTimer = null;

    function formatarMT(v) { return `${Number(v || 0).toLocaleString('pt-PT')} MT`; }
    function mostrarToast(msg) { toastEl.textContent = msg; toastEl.classList.add('show'); clearTimeout(toastTimer); toastTimer = setTimeout(() => toastEl.classList.remove('show'), 2600); }
    function mostrarLoader(t, d) { loaderTitle.textContent = t || 'A processar...'; loaderProduct.textContent = d || 'Aguarde um instante.'; actionLoader.setAttribute('aria-busy','true'); actionLoader.classList.add('active'); }
    function esconderLoader() { actionLoader.setAttribute('aria-busy','false'); actionLoader.classList.remove('active'); }
    function obterCartKey() { return CART_PREFIX + (telefoneAtual || 'anon'); }
    function mostrarFeedback(tipo, texto) { feedbackEl.className = 'mensagem-feedback'; if (!texto) { feedbackEl.textContent = ''; return; } feedbackEl.classList.add(tipo); feedbackEl.textContent = texto; }
    function limparErrosCampos() { document.querySelectorAll('.campo-invalido').forEach(el => el.classList.remove('campo-invalido')); }

    document.querySelectorAll('.btn-toggle-senha').forEach(btn => {
      btn.addEventListener('click', () => {
        const input = document.getElementById(btn.dataset.target);
        if (!input) return;
        const mostrar = input.type === 'password';
        input.type = mostrar ? 'text' : 'password';
        btn.textContent = mostrar ? 'Ocultar' : 'Mostrar';
      });
    });

    /* ---------- Contas ---------- */
    function obterContas() {
      let contas = lerJSON(USERS_KEY, []);
      if (!Array.isArray(contas)) contas = Object.values(contas || {});
      const mapa = new Map();
      contas.forEach(c => { if (c && c.telefone) mapa.set(c.telefone, c); });
      return Array.from(mapa.values());
    }
    function guardarContas(contas) { gravarJSON(USERS_KEY, contas); }

    /* ---------- Sessão ---------- */
    function obterSessaoAtual() {
      const s = lerJSON(SESSION_KEY, null);
      return (s && s.telefone) ? s : null;
    }

    /* ---------- Entrar na loja ---------- */
    function entrarNaLoja(sessao) {
      telefoneAtual = sessao.telefone;
      gravarJSON(SESSION_KEY, { ...sessao, expiraEm: Date.now() + SESSION_DURATION_MS });
      authGate.classList.add('hidden');
      storefront.classList.remove('conteudo-oculto');
      storefront.classList.add('conteudo-visivel');
      userGreeting.textContent = `Olá, ${sessao.nome.split(' ')[0]}!`;
      headerSubtitulo.textContent = sessao.provincia ? `100 ofertas • ${sessao.provincia}${sessao.cidade ? ` (${sessao.cidade})` : ''}` : '100 banners e ofertas do dia';
      renderizarCategorias();
      renderizarProdutos();
      atualizarCarrinhoUI();
    }

    /* ---------- REGISTO ---------- */
    registerForm.addEventListener('submit', (e) => {
      e.preventDefault();
      limparErrosCampos();
      mostrarFeedback('', '');

      const nome = document.getElementById('reg-name').value.trim();
      const telefone = document.getElementById('reg-phone').value.trim();
      const provincia = document.getElementById('reg-province').value;
      const cidade = document.getElementById('reg-city').value.trim();
      const senha = document.getElementById('reg-password').value;
      const confirmar = document.getElementById('reg-password-confirm').value;

      if (nome.length < 2) { document.getElementById('reg-name').classList.add('campo-invalido'); mostrarFeedback('erro','Indique o seu nome completo.'); return; }
      if (!telefone) { document.getElementById('reg-phone').classList.add('campo-invalido'); mostrarFeedback('erro','Indique o número de telefone.'); return; }
      if (!/^[0-9]{9}$/.test(telefone)) { document.getElementById('reg-phone').classList.add('campo-invalido'); mostrarFeedback('erro','O telefone deve ter 9 dígitos (ex.: 841234567).'); return; }
      if (!provincia) { document.getElementById('reg-province').classList.add('campo-invalido'); mostrarFeedback('erro','Selecione a província.'); return; }
      if (cidade.length < 2) { document.getElementById('reg-city').classList.add('campo-invalido'); mostrarFeedback('erro','Indique a cidade/bairro.'); return; }
      if (senha.length < 6) { document.getElementById('reg-password').classList.add('campo-invalido'); mostrarFeedback('erro','A palavra-passe deve ter pelo menos 6 caracteres.'); return; }
      if (senha !== confirmar) { document.getElementById('reg-password-confirm').classList.add('campo-invalido'); mostrarFeedback('erro','As palavras-passe não coincidem.'); return; }

      const contas = obterContas();
      if (contas.some(c => c.telefone === telefone)) {
        document.getElementById('reg-phone').classList.add('campo-invalido');
        mostrarFeedback('erro','Este número já está registado. Recarregue a página para entrar.');
        return;
      }

      const conta = { nome, telefone, provincia, cidade, senha };
      contas.push(conta);
      guardarContas(contas);

      mostrarLoader('A criar a sua conta...', `A preparar a loja para ${nome}`);
      setTimeout(() => {
        esconderLoader();
        entrarNaLoja({ telefone, nome, provincia, cidade });
        mostrarToast('Conta criada com sucesso!');
      }, 350);
    });

    /* ---------- Loja ---------- */
    function renderizarCategorias() {
      categoriesBar.innerHTML = '';
      CATEGORIAS.forEach(cat => {
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.className = `chip-categoria${categoriaAtiva === cat ? ' ativo' : ''}`;
        btn.textContent = cat;
        btn.addEventListener('click', () => { categoriaAtiva = cat; renderizarCategorias(); renderizarProdutos(); });
        categoriesBar.appendChild(btn);
      });
    }

    function renderizarProdutos() {
      const termo = termoPesquisa.trim().toLowerCase();
      const filtrados = PRODUTOS.filter(p => {
        const bateCat = categoriaAtiva === 'Todas' || p.categoria === categoriaAtiva;
        const bateBusca = !termo || p.titulo.toLowerCase().includes(termo) || p.categoria.toLowerCase().includes(termo) || p.descricao.toLowerCase().includes(termo);
        return bateCat && bateBusca;
      });
      productsGrid.innerHTML = '';
      if (!filtrados.length) {
        productsGrid.innerHTML = `<div class="estado-vazio"><h3>Nenhum banner encontrado</h3><p>Tente outro termo ou limpe os filtros.</p></div>`;
        return;
      }
      filtrados.forEach((prod, idx) => {
        const card = document.createElement('article');
        card.className = 'banner-card';
        card.style.setProperty('--i', idx);
        const imgWrapper = document.createElement('div');
        imgWrapper.className = 'banner-img-wrapper';
        const img = document.createElement('img');
        img.className = 'banner-img'; img.src = prod.imagem; img.alt = prod.titulo;
        img.loading = idx < 12 ? 'eager' : 'lazy';
        img.addEventListener('error', () => { if (img.src !== prod.fallbackImagem) img.src = prod.fallbackImagem; }, { once: true });
        imgWrapper.appendChild(img);
        imgWrapper.addEventListener('click', () => abrirModalProduto(prod));
        const info = document.createElement('div');
        info.className = 'banner-info';
        const topo = document.createElement('div');
        topo.innerHTML = `<div class="banner-categoria">${prod.categoria}</div><h2 class="banner-titulo">${prod.titulo}</h2><div class="banner-preco">${formatarMT(prod.precoNum)}</div>`;
        const botoes = document.createElement('div');
        botoes.className = 'card-botoes';
        const btnDetalhes = document.createElement('button');
        btnDetalhes.type = 'button'; btnDetalhes.className = 'btn-secundario'; btnDetalhes.textContent = 'Detalhes';
        btnDetalhes.addEventListener('click', () => abrirModalProduto(prod));
        const btnAdd = document.createElement('button');
        btnAdd.type = 'button'; btnAdd.className = 'banner-acao'; btnAdd.textContent = 'Adicionar';
        btnAdd.addEventListener('click', () => adicionarAoCarrinho(prod));
        botoes.append(btnDetalhes, btnAdd);
        info.append(topo, botoes);
        card.append(imgWrapper, info);
        productsGrid.appendChild(card);
      });
    }

    searchInput.addEventListener('input', e => { termoPesquisa = e.target.value; renderizarProdutos(); });
    clearFiltersBtn.addEventListener('click', () => { termoPesquisa = ''; categoriaAtiva = 'Todas'; searchInput.value = ''; renderizarCategorias(); renderizarProdutos(); });

    function abrirModalProduto(prod) {
      produtoModalAtual = prod;
      modalImg.onerror = () => { if (modalImg.src !== prod.fallbackImagem) modalImg.src = prod.fallbackImagem; };
      modalImg.src = prod.imagem; modalImg.alt = prod.titulo;
      modalCategoria.textContent = prod.categoria;
      modalTitulo.textContent = prod.titulo;
      modalPreco.textContent = formatarMT(prod.precoNum);
      modalDescricao.textContent = prod.descricao;
      modalBackdrop.classList.add('open');
    }
    function fecharModal() { modalBackdrop.classList.remove('open'); produtoModalAtual = null; }
    closeModalBtn.addEventListener('click', fecharModal);
    modalBackdrop.addEventListener('click', e => { if (e.target === modalBackdrop) fecharModal(); });
    modalAddBtn.addEventListener('click', () => { if (produtoModalAtual) { adicionarAoCarrinho(produtoModalAtual); fecharModal(); } });

    /* ---------- Carrinho ---------- */
    function obterCarrinho() { const d = lerJSON(obterCartKey(), []); return Array.isArray(d) ? d : []; }
    function gravarCarrinho(itens) { gravarJSON(obterCartKey(), itens); atualizarCarrinhoUI(); }
    function adicionarAoCarrinho(prod) {
      const carrinho = obterCarrinho();
      const existente = carrinho.find(i => i.id === prod.id);
      if (existente) existente.qtd += 1;
      else carrinho.push({ id: prod.id, titulo: prod.titulo, precoNum: prod.precoNum, imagem: prod.imagem, fallbackImagem: prod.fallbackImagem, qtd: 1 });
      gravarCarrinho(carrinho);
      mostrarToast(`"${prod.titulo}" adicionado ao carrinho`);
    }
    function alterarQtd(id, delta) {
      const carrinho = obterCarrinho().map(i => i.id === id ? { ...i, qtd: i.qtd + delta } : i).filter(i => i.qtd > 0);
      gravarCarrinho(carrinho);
    }
    function removerItem(id) { gravarCarrinho(obterCarrinho().filter(i => i.id !== id)); }

    function atualizarCarrinhoUI() {
      const carrinho = obterCarrinho();
      const totalQtd = carrinho.reduce((a, i) => a + i.qtd, 0);
      const totalValor = carrinho.reduce((a, i) => a + i.precoNum * i.qtd, 0);
      cartCountEl.textContent = String(totalQtd);
      cartTotalEl.textContent = formatarMT(totalValor);
      if (!carrinho.length) {
        cartItemsEl.innerHTML = `<div class="estado-vazio" style="box-shadow:none;padding:24px 10px;"><p>O seu carrinho está vazio.</p></div>`;
        return;
      }
      cartItemsEl.innerHTML = '';
      carrinho.forEach(item => {
        const div = document.createElement('div');
        div.className = 'cart-item';
        const img = document.createElement('img');
        img.src = item.imagem; img.alt = item.titulo;
        img.addEventListener('error', () => { if (item.fallbackImagem && img.src !== item.fallbackImagem) img.src = item.fallbackImagem; }, { once: true });
        const info = document.createElement('div');
        info.className = 'cart-item-info';
        info.innerHTML = `<div class="cart-item-titulo">${item.titulo}</div><div class="cart-item-preco">${formatarMT(item.precoNum * item.qtd)}</div>`;
        const controles = document.createElement('div');
        controles.className = 'qty-controles';
        const btnMenos = document.createElement('button'); btnMenos.type = 'button'; btnMenos.className = 'btn-qty'; btnMenos.textContent = '−';
        btnMenos.addEventListener('click', () => alterarQtd(item.id, -1));
        const spanQtd = document.createElement('span'); spanQtd.textContent = String(item.qtd); spanQtd.style.fontWeight = '700'; spanQtd.style.minWidth = '18px'; spanQtd.style.textAlign = 'center';
        const btnMais = document.createElement('button'); btnMais.type = 'button'; btnMais.className = 'btn-qty'; btnMais.textContent = '+';
        btnMais.addEventListener('click', () => alterarQtd(item.id, 1));
        const btnRem = document.createElement('button'); btnRem.type = 'button'; btnRem.className = 'btn-remover'; btnRem.textContent = 'Remover';
        btnRem.addEventListener('click', () => removerItem(item.id));
        controles.append(btnMenos, spanQtd, btnMais, btnRem);
        info.appendChild(controles);
        div.append(img, info);
        cartItemsEl.appendChild(div);
      });
    }

    function abrirCarrinho() { atualizarCarrinhoUI(); cartBackdrop.classList.add('open'); cartDrawer.classList.add('open'); cartDrawer.setAttribute('aria-hidden','false'); }
    function fecharCarrinho() { cartBackdrop.classList.remove('open'); cartDrawer.classList.remove('open'); cartDrawer.setAttribute('aria-hidden','true'); }
    openCartBtn.addEventListener('click', abrirCarrinho);
    closeCartBtn.addEventListener('click', fecharCarrinho);
    cartBackdrop.addEventListener('click', fecharCarrinho);

    /* ---------- Encomenda via WhatsApp ---------- */
    function construirMensagemEncomenda(carrinho, sessao, total) {
      const linhas = [];
      linhas.push('*NOVA ENCOMENDA — China Center*');
      linhas.push('');
      if (sessao) {
        linhas.push(`*Cliente:* ${sessao.nome}`);
        linhas.push(`*Telefone:* ${sessao.telefone}`);
        if (sessao.provincia) linhas.push(`*Província:* ${sessao.provincia}`);
        if (sessao.cidade) linhas.push(`*Cidade/Bairro:* ${sessao.cidade}`);
        linhas.push('');
      }
      linhas.push('*Produtos:*');
      carrinho.forEach((item, i) => {
        linhas.push(`${i + 1}. ${item.titulo}`);
        linhas.push(`   ${item.qtd} x ${formatarMT(item.precoNum)} = ${formatarMT(item.precoNum * item.qtd)}`);
      });
      linhas.push('');
      linhas.push(`*TOTAL:* ${formatarMT(total)}`);
      linhas.push('');
      linhas.push('Enviado pelo site China Center.');
      return linhas.join('\n');
    }

    function abrirWhatsAppComEncomenda() {
      const carrinho = obterCarrinho();
      if (!carrinho.length) {
        mostrarToast('Adicione pelo menos um produto antes de finalizar.');
        return;
      }
      const total = carrinho.reduce((a, i) => a + i.precoNum * i.qtd, 0);
      const sessao = obterSessaoAtual();
      const mensagem = construirMensagemEncomenda(carrinho, sessao, total);
      const url = `https://wa.me/${WHATSAPP_ENCOMENDAS}?text=${encodeURIComponent(mensagem)}`;

      let janela = null;
      try { janela = window.open(url, '_blank', 'noopener,noreferrer'); } catch (_) { janela = null; }
      if (!janela) { window.location.href = url; }

      setTimeout(() => {
        const confirmar = window.confirm(
          'A janela do WhatsApp foi aberta com o resumo da sua encomenda.\n\n' +
          'Clique em ENVIAR no WhatsApp para concluir.\n\n' +
          'Deseja limpar o carrinho agora que a encomenda foi enviada?'
        );
        if (confirmar) {
          gravarCarrinho([]);
          fecharCarrinho();
          mostrarToast('Encomenda enviada para o WhatsApp. Obrigado!');
        } else {
          mostrarToast('Carrinho mantido. Envie a mensagem no WhatsApp para concluir.');
        }
      }, 250);
    }

    checkoutBtn.addEventListener('click', abrirWhatsAppComEncomenda);

    document.addEventListener('keydown', e => { if (e.key === 'Escape') { fecharModal(); fecharCarrinho(); } });

    /* ---------- Arranque ---------- */
    (function iniciarApp() {
      const sessao = lerJSON(SESSION_KEY, null);
      if (sessao && sessao.nome && sessao.telefone) {
        entrarNaLoja(sessao);
        return;
      }
      const contas = obterContas();
      if (contas.length) {
        const ultima = contas[contas.length - 1];
        entrarNaLoja({ telefone: ultima.telefone, nome: ultima.nome, provincia: ultima.provincia, cidade: ultima.cidade });
        return;
      }
      authGate.classList.remove('hidden');
      storefront.classList.add('conteudo-oculto');
    })();
  </script>
</body>
</html>
