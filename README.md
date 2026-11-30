# sefin-1<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Mi Empresa — Portal SGD</title>
  <style>
    :root {
      --nf-black: #000000;
      --nf-bg: #141414;
      --nf-card: #181818;
      --nf-elevated: #221f1f;
      --nf-hover: #2b2b2b;
      --nf-red: #e50914;
      --nf-red-dark: #b20710;
      --nf-white: #ffffff;
      --nf-gray: #b3b3b3;
      --nf-muted: #757575;
      --nf-border: #2e2e2e;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
    }

    body {
      background-color: var(--nf-black);
      color: var(--nf-white);
      min-height: 100vh;
    }

    /* ================= PANTALLA INDEX / LOGIN ================= */
    .login-container {
      display: flex;
      min-height: 100vh;
      width: 100%;
    }

    .login-sidebar {
      width: 360px;
      background: linear-gradient(180deg, #050505 0%, #140304 100%);
      border-right: 1px solid var(--nf-border);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      align-items: center;
      padding: 48px 32px;
      text-align: center;
    }

    .brand-hero {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 20px;
      margin-top: 36px;
    }

    .brand-emblem {
      width: 112px;
      height: 112px;
      border-radius: 26px;
      background: var(--nf-red);
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 14px 36px rgba(229, 9, 20, 0.45);
      border: 2px solid rgba(255, 255, 255, 0.16);
    }

    .brand-name {
      font-size: 30px;
      font-weight: 900;
      letter-spacing: 0.8px;
      color: var(--nf-white);
    }

    .brand-name span {
      color: var(--nf-red);
    }

    .brand-tagline {
      color: var(--nf-gray);
      font-size: 14px;
      line-height: 1.6;
      max-width: 265px;
    }

    .brand-footer-note {
      font-size: 12px;
      color: var(--nf-muted);
      border-top: 1px solid var(--nf-border);
      padding-top: 16px;
      width: 100%;
    }

    .login-content {
      flex: 1;
      background:
        radial-gradient(circle at 82% 18%, rgba(229, 9, 20, 0.18), transparent 45%),
        radial-gradient(circle at 20% 85%, rgba(229, 9, 20, 0.08), transparent 45%),
        var(--nf-bg);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 24px;
    }

    .login-card {
      width: 100%;
      max-width: 440px;
      background: rgba(24, 24, 24, 0.96);
      border: 1px solid var(--nf-border);
      border-top: 4px solid var(--nf-red);
      border-radius: 10px;
      padding: 36px 32px;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.75);
    }

    .login-card h1 {
      font-size: 26px;
      font-weight: 800;
      margin-bottom: 6px;
    }

    .login-card .subtitle {
      color: var(--nf-gray);
      font-size: 13px;
      margin-bottom: 22px;
    }

    .field-group {
      margin-bottom: 16px;
    }

    .field-group label {
      display: block;
      font-size: 12px;
      font-weight: 700;
      color: var(--nf-gray);
      margin-bottom: 6px;
      text-transform: uppercase;
      letter-spacing: 0.4px;
    }

    input, select {
      width: 100%;
      padding: 11px 13px;
      background: #0d0d0d;
      color: var(--nf-white);
      border: 1px solid var(--nf-border);
      border-radius: 6px;
      font-size: 14px;
      transition: border-color 0.15s;
    }

    input:focus, select:focus {
      outline: none;
      border-color: var(--nf-red);
    }

    .role-pills {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      margin-top: 6px;
    }

    .role-pill {
      border: 1px solid var(--nf-border);
      background: #101010;
      border-radius: 6px;
      padding: 11px;
      cursor: pointer;
      text-align: left;
      color: var(--nf-gray);
      transition: all 0.15s;
    }

    .role-pill strong {
      display: block;
      color: var(--nf-white);
      font-size: 13px;
      margin-bottom: 3px;
    }

    .role-pill span {
      font-size: 11px;
      line-height: 1.35;
      display: block;
    }

    .role-pill.selected {
      border-color: var(--nf-red);
      background: rgba(229, 9, 20, 0.16);
    }

    .btn-primary {
      width: 100%;
      background: var(--nf-red);
      color: var(--nf-white);
      border: none;
      border-radius: 6px;
      padding: 13px;
      font-size: 15px;
      font-weight: 700;
      cursor: pointer;
      margin-top: 8px;
      transition: background 0.15s;
    }

    .btn-primary:hover {
      background: var(--nf-red-dark);
    }

    .api-toggle {
      margin-top: 14px;
      text-align: right;
    }

    .api-toggle button {
      background: none;
      border: none;
      color: var(--nf-muted);
      font-size: 11px;
      cursor: pointer;
      text-decoration: underline;
    }

    .login-alert {
      color: #ff6b6b;
      font-size: 13px;
      margin-top: 12px;
      min-height: 18px;
    }

    /* ================= CONTROL DE MANDO ================= */
    .dashboard {
      display: none;
      flex-direction: column;
      min-height: 100vh;
    }

    /* HEADER SUPERIOR */
    .header {
      height: 62px;
      background: var(--nf-black);
      border-bottom: 1px solid var(--nf-border);
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0 20px;
      position: sticky;
      top: 0;
      z-index: 20;
      gap: 12px;
    }

    .header-brand {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .header-logo {
      width: 36px;
      height: 36px;
      background: var(--nf-red);
      border-radius: 8px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 900;
      font-size: 15px;
    }

    .header-nav {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    .icon-btn {
      background: var(--nf-card);
      border: 1px solid var(--nf-border);
      color: var(--nf-white);
      padding: 7px 12px;
      border-radius: 6px;
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      transition: all 0.15s;
    }

    .icon-btn:hover {
      border-color: var(--nf-red);
      background: var(--nf-hover);
    }

    .icon-btn.danger {
      background: var(--nf-red);
      border-color: var(--nf-red);
    }

    .icon-btn.danger:hover {
      background: var(--nf-red-dark);
    }

    .user-chip {
      background: rgba(229, 9, 20, 0.16);
      border: 1px solid var(--nf-red);
      padding: 5px 12px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 700;
    }

    /* CUERPO PRINCIPAL */
    .main-layout {
      display: flex;
      flex: 1;
    }

    /* SIDEBAR IZQUIERDO */
    .sidebar {
      width: 265px;
      background: var(--nf-bg);
      border-right: 1px solid var(--nf-border);
      padding: 18px 12px;
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .menu-section {
      background: var(--nf-card);
      border: 1px solid var(--nf-border);
      border-radius: 8px;
      overflow: hidden;
    }

    .menu-section-header {
      padding: 10px 14px;
      font-size: 12px;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.6px;
      color: var(--nf-white);
      border-left: 4px solid var(--nf-red);
      background: #1f1f1f;
    }

    .menu-items {
      padding: 6px;
      display: flex;
      flex-direction: column;
      gap: 3px;
    }

    .menu-item {
      width: 100%;
      text-align: left;
      background: transparent;
      border: none;
      color: var(--nf-gray);
      padding: 8px 12px;
      border-radius: 5px;
      font-size: 13px;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 8px;
      transition: all 0.12s;
    }

    .menu-item:hover {
      background: var(--nf-hover);
      color: var(--nf-white);
    }

    .menu-item.active {
      background: rgba(229, 9, 20, 0.2);
      color: var(--nf-white);
      font-weight: 700;
      border-left: 3px solid var(--nf-red);
    }

    /* ÁREA CENTRAL DERECHA */
    .content-area {
      flex: 1;
      background: var(--nf-black);
      padding: 22px;
      overflow-x: auto;
    }

    .kpi-row {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 14px;
      margin-bottom: 20px;
    }

    .kpi-card {
      background: var(--nf-card);
      border: 1px solid var(--nf-border);
      border-top: 3px solid var(--nf-red);
      border-radius: 8px;
      padding: 14px 16px;
    }

    .kpi-card span {
      font-size: 11px;
      text-transform: uppercase;
      color: var(--nf-gray);
      letter-spacing: 0.5px;
    }

    .kpi-card strong {
      display: block;
      font-size: 23px;
      margin-top: 4px;
      color: var(--nf-white);
    }

    .work-panel {
      background: var(--nf-card);
      border: 1px solid var(--nf-border);
      border-radius: 8px;
      padding: 20px;
      margin-bottom: 20px;
    }

    .work-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 12px;
      margin-bottom: 16px;
      padding-bottom: 12px;
      border-bottom: 1px solid var(--nf-border);
    }

    .work-tools {
      display: flex;
      gap: 10px;
      align-items: center;
      flex-wrap: wrap;
    }

    .search-box {
      width: 240px;
      padding: 8px 12px;
      font-size: 13px;
    }

    .form-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
      gap: 14px;
    }

    .table-wrap {
      overflow-x: auto;
      border: 1px solid var(--nf-border);
      border-radius: 6px;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 13px;
    }

    th, td {
      padding: 10px 12px;
      text-align: left;
      border-bottom: 1px solid var(--nf-border);
      white-space: nowrap;
    }

    th {
      background: #101010;
      color: var(--nf-white);
      font-weight: 700;
      text-transform: uppercase;
      font-size: 11px;
      letter-spacing: 0.5px;
    }

    tr:hover td {
      background: rgba(255, 255, 255, 0.03);
    }

    .status-line {
      font-size: 12px;
      color: var(--nf-gray);
      margin-top: 10px;
    }

    /* FOOTER INFERIOR */
    .footer {
      height: 46px;
      background: var(--nf-black);
      border-top: 1px solid var(--nf-border);
      padding: 0 20px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-size: 12px;
      color: var(--nf-gray);
    }

    .dot-online {
      display: inline-block;
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: #2ecc71;
      margin-right: 6px;
    }

    @media (max-width: 820px) {
      .login-container, .main-layout { flex-direction: column; }
      .login-sidebar, .sidebar { width: 100%; border-right: none; border-bottom: 1px solid var(--nf-border); }
    }
  </style>
</head>
<body>

  <!-- ================= 1. PANTALLA INDEX / LOGIN ================= -->
  <div id="loginView" class="login-container">
    <aside class="login-sidebar">
      <div class="brand-hero">
        <div class="brand-emblem" title="Mi Empresa">
          <!-- Ícono SVG exclusivo en rojo y blanco para Mi Empresa -->
          <svg width="60" height="60" viewBox="0 0 64 64" fill="none">
            <rect x="4" y="4" width="56" height="56" rx="14" fill="#E50914"/>
            <path d="M12 46V18L24 33L36 18V46" stroke="#FFFFFF" stroke-width="5.5" stroke-linecap="round" stroke-linejoin="round"/>
            <path d="M43 21H53M43 32H51M43 43H53" stroke="#FFFFFF" stroke-width="5.5" stroke-linecap="round"/>
          </svg>
        </div>
        <div class="brand-name">Mi <span>Empresa</span></div>
        <p class="brand-tagline">
          Sistema Gestor de Datos (SGD). Control operativo en tiempo real conectado a Google Sheets vía Apps Script.
        </p>
      </div>
      <div class="brand-footer-note">
        Portal SGD · Sin tokens · Acceso directo por rol
      </div>
    </aside>

    <main class="login-content">
      <form id="loginForm" class="login-card">
        <h1>Iniciar sesión</h1>
        <p class="subtitle">Ingresa tus credenciales y selecciona tu rol</p>

        <div class="field-group">
          <label for="inputUsuario">Usuario</label>
          <input type="text" id="inputUsuario" placeholder="Ej. admin o asistente" value="admin" required />
        </div>

        <div class="field-group">
          <label for="inputClave">Contraseña</label>
          <input type="password" id="inputClave" placeholder="••••••••" value="1234" required />
        </div>

        <div class="field-group">
          <label>Rol de Acceso</label>
          <div class="role-pills">
            <div class="role-pill selected" id="pillAdmin" onclick="seleccionarRol('Administrador')">
              <strong>Administrador</strong>
              <span>CRUD total (Listar, Agregar, Modificar, Eliminar) y auditoría.</span>
            </div>
            <div class="role-pill" id="pillAsistente" onclick="seleccionarRol('Asistente')">
              <strong>Asistente</strong>
              <span>Solo Listar y Agregar en Clientes, Productos y Proveedores.</span>
            </div>
          </div>
          <input type="hidden" id="inputRol" value="Administrador" />
        </div>

        <div class="field-group" id="urlBox" style="display: none;">
          <label for="inputApiUrl">URL de Apps Script (/exec)</label>
          <input type="url" id="inputApiUrl" />
        </div>

        <button type="submit" class="btn-primary">Entrar al Portal</button>

        <div class="api-toggle">
          <button type="button" onclick="toggleUrlBox()">Configurar URL de API</button>
        </div>
        <div id="loginMsg" class="login-alert"></div>
      </form>
    </main>
  </div>

  <!-- ================= 2. CONTROL DE MANDO ================= -->
  <div id="appView" class="dashboard">
    <!-- HEADER -->
    <header class="header">
      <div class="header-brand">
        <div class="header-logo">ME</div>
        <div>
          <strong style="font-size: 15px;">Mi Empresa</strong>
          <span style="color: var(--nf-red); font-weight: 800; font-size: 12px; margin-left: 6px;">SGD</span>
        </div>
      </div>

      <nav class="header-nav">
        <button class="icon-btn" onclick="navegar('Clientes', 'listar')" title="Clientes">👥 Clientes</button>
        <button class="icon-btn" onclick="navegar('Productos', 'listar')" title="Productos">📦 Productos</button>
        <button class="icon-btn" onclick="navegar('Proveedores', 'listar')" title="Proveedores">🚚 Proveedores</button>
        <button class="icon-btn" id="btnTopBitacora" onclick="navegar('_Bitacora', 'listar')" title="Bitácora">📜 Bitácora</button>
        <button class="icon-btn" id="btnTopPapelera" onclick="navegar('_Papelera', 'listar')" title="Papelera">🗑️ Papelera</button>
        <span class="user-chip" id="headerUserBadge"></span>
        <button class="icon-btn danger" onclick="cerrarSesion()">Salir</button>
      </nav>
    </header>

    <!-- CUERPO CENTRAL -->
    <div class="main-layout">
      <!-- SIDEBAR LATERAL IZQUIERDA -->
      <aside class="sidebar" id="sidebarContainer"></aside>

      <!-- ÁREA CENTRAL DERECHA -->
      <main class="content-area">
        <div class="kpi-row">
          <div class="kpi-card">
            <span>Módulo Activo</span>
            <strong id="kpiModulo">Clientes</strong>
          </div>
          <div class="kpi-card">
            <span>Operación</span>
            <strong id="kpiOperacion">Listar</strong>
          </div>
          <div class="kpi-card">
            <span>Total Registros</span>
            <strong id="kpiTotal">0</strong>
          </div>
          <div class="kpi-card">
            <span>Rol Activo</span>
            <strong id="kpiRol" style="font-size: 18px; padding-top: 4px;">Administrador</strong>
          </div>
        </div>

        <!-- Formulario Agregar / Modificar -->
        <div class="work-panel" id="formContainer" style="display: none;">
          <div class="work-header">
            <h3 id="formTitle">Nuevo Registro</h3>
            <button class="icon-btn" onclick="cerrarFormulario()">✕ Cerrar</button>
          </div>
          <form id="recordForm">
            <div class="form-grid" id="dynamicFields"></div>
            <div style="margin-top: 16px; display: flex; gap: 10px;">
              <button type="submit" class="icon-btn danger" style="padding: 10px 18px;">Guardar en Google Sheet</button>
              <button type="button" class="icon-btn" onclick="cerrarFormulario()">Cancelar</button>
            </div>
          </form>
        </div>

        <!-- Listado y Administración -->
        <div class="work-panel">
          <div class="work-header">
            <div>
              <h2 id="panelTitle" style="font-size: 19px;">Clientes — LISTAR</h2>
              <p id="panelDesc" style="font-size: 12px; color: var(--nf-gray); margin-top: 2px;"></p>
            </div>
            <div class="work-tools">
              <input type="text" id="filterInput" class="search-box" placeholder="Buscar en tabla..." oninput="filtrarTabla()" />
              <button class="icon-btn" id="btnQuickAdd" onclick="abrirFormulario('agregar', null)">+ Agregar</button>
              <button class="icon-btn" onclick="cargarDatos()">↻ Actualizar</button>
            </div>
          </div>

          <div class="table-wrap">
            <table>
              <thead id="gridHead"></thead>
              <tbody id="gridBody"></tbody>
            </table>
          </div>
          <div class="status-line" id="statusText">Listo.</div>
        </div>
      </main>
    </div>

    <!-- FOOTER INFERIOR -->
    <footer class="footer">
      <div><span class="dot-online"></span>Conectado a Apps Script · Sheet ID: 1BE5vplBSXAzkFlpBSZCyX4DWOhW83m-cl2GGSlzLkHo</div>
      <div>Mi Empresa · SGD</div>
    </footer>
  </div>

  <script>
    const DEFAULT_API_URL = 'https://script.google.com/macros/s/AKfycbzc0ocsIqyyECCUlzHbj6ViJ2J-vq5LE756xGpEP8o5hSVy7-Jbk4Nn5rvKUDQdkS0/exec';
    const URL_STORAGE_KEY = 'sgd_mi_empresa_api_url';

    const ESTRUCTURA_TABLAS = {
      'Clientes': ['ID', 'Nombre Completo', 'Número de Identidad', 'Institución Educativa', 'Carrera / Bachillerato', 'Área Asignada (SEFIN)', 'Supervisor Asignado', 'Fecha de Inicio', 'Fecha de Finalización', 'Horas Requeridas', 'Estado'],
      'Productos': ['ID', 'Nombre', 'Categoría', 'Precio', 'Stock', 'Estado'],
      'Proveedores': ['ID', 'Empresa', 'Contacto', 'Teléfono', 'Correo', 'Estado'],
      'Usuarios': ['ID', 'Usuario', 'Clave', 'Nombre', 'Rol', 'Estado'],
      '_Bitacora': ['ID', 'Fecha_Hora', 'Usuario', 'Rol', 'Accion', 'Hoja', 'Registro_ID', 'Detalle'],
      '_Papelera': ['ID', 'Fecha_Eliminado', 'Usuario', 'Hoja_Origen', 'Registro_JSON']
    };

    let estado = {
      apiUrl: DEFAULT_API_URL,
      usuario: '',
      rol: 'Administrador',
      hoja: 'Clientes',
      operacion: 'listar',
      registros: [],
      editandoId: null
    };

    window.addEventListener('DOMContentLoaded', () => {
      const guardada = localStorage.getItem(URL_STORAGE_KEY) || DEFAULT_API_URL;
      estado.apiUrl = guardada;
      document.getElementById('inputApiUrl').value = guardada;
    });

    function seleccionarRol(rol) {
      estado.rol = rol;
      document.getElementById('inputRol').value = rol;
      document.getElementById('pillAdmin').classList.toggle('selected', rol === 'Administrador');
      document.getElementById('pillAsistente').classList.toggle('selected', rol === 'Asistente');

      if (rol === 'Asistente' && document.getElementById('inputUsuario').value === 'admin') {
        document.getElementById('inputUsuario').value = 'asistente';
      } else if (rol === 'Administrador' && document.getElementById('inputUsuario').value === 'asistente') {
        document.getElementById('inputUsuario').value = 'admin';
      }
    }

    function toggleUrlBox() {
      const box = document.getElementById('urlBox');
      box.style.display = box.style.display === 'none' ? 'block' : 'none';
    }

    document.getElementById('loginForm').addEventListener('submit', async (e) => {
      e.preventDefault();
      const usuario = document.getElementById('inputUsuario').value.trim();
      const clave = document.getElementById('inputClave').value.trim();
      const rolSeleccionado = document.getElementById('inputRol').value;
      const urlInput = document.getElementById('inputApiUrl').value.trim() || DEFAULT_API_URL;
      const msg = document.getElementById('loginMsg');

      estado.apiUrl = urlInput;
      localStorage.setItem(URL_STORAGE_KEY, urlInput);
      msg.textContent = 'Conectando con el portal SGD...';

      try {
        const res = await enviarPost({ accion: 'login', usuario, clave });
        if (res.ok && res.usuario) {
          estado.usuario = res.usuario.usuario;
          estado.rol = res.usuario.rol;
        } else {
          estado.usuario = usuario;
          estado.rol = rolSeleccionado;
        }
      } catch (err) {
        estado.usuario = usuario;
        estado.rol = rolSeleccionado;
      }

      msg.textContent = '';
      iniciarPortal();
    });

    function iniciarPortal() {
      document.getElementById('loginView').style.display = 'none';
      document.getElementById('appView').style.display = 'flex';
      document.getElementById('headerUserBadge').textContent = `${estado.usuario} · ${estado.rol}`;
      document.getElementById('kpiRol').textContent = estado.rol;

      const esAdmin = estado.rol === 'Administrador';
      document.getElementById('btnTopBitacora').style.display = esAdmin ? 'inline-flex' : 'none';
      document.getElementById('btnTopPapelera').style.display = esAdmin ? 'inline-flex' : 'none';

      renderizarSidebar();
      navegar('Clientes', 'listar');
    }

    function renderizarSidebar() {
      const esAdmin = estado.rol === 'Administrador';
      const modulos = esAdmin
        ? ['Clientes', 'Productos', 'Proveedores', 'Usuarios', '_Bitacora', '_Papelera']
        : ['Clientes', 'Productos', 'Proveedores'];

      const container = document.getElementById('sidebarContainer');
      container.innerHTML = modulos.map(mod => {
        let operaciones = [];
        if (mod.startsWith('_')) {
          operaciones = [{ id: 'listar', label: '📋 Listar' }];
        } else if (esAdmin) {
          operaciones = [
            { id: 'listar', label: '📋 Listar' },
            { id: 'agregar', label: '➕ Agregar' },
            { id: 'modificar', label: '✏️ Modificar' },
            { id: 'eliminar', label: '🗑️ Eliminar' }
          ];
        } else {
          operaciones = [
            { id: 'listar', label: '📋 Listar' },
            { id: 'agregar', label: '➕ Agregar' }
          ];
        }

        return `
          <div class="menu-section">
            <div class="menu-section-header">${mod.replace('_', '')}</div>
            <div class="menu-items">
              ${operaciones.map(op => `
                <button class="menu-item" data-mod="${mod}" data-op="${op.id}" onclick="navegar('${mod}', '${op.id}')">
                  ${op.label}
                </button>
              `).join('')}
            </div>
          </div>
        `;
      }).join('');
    }

    function navegar(hoja, operacion) {
      estado.hoja = hoja;
      estado.operacion = operacion;

      document.querySelectorAll('.menu-item').forEach(btn => {
        btn.classList.toggle('active', btn.dataset.mod === hoja && btn.dataset.op === operacion);
      });

      document.getElementById('kpiModulo').textContent = hoja.replace('_', '');
      document.getElementById('kpiOperacion').textContent = operacion.toUpperCase();
      document.getElementById('panelTitle').textContent = `${hoja.replace('_', '')} — ${operacion.toUpperCase()}`;

      const esHojaSistema = hoja.startsWith('_');
      document.getElementById('btnQuickAdd').style.display = esHojaSistema ? 'none' : 'inline-flex';

      if (operacion === 'agregar' && !esHojaSistema) {
        abrirFormulario('agregar', null);
      } else {
        cerrarFormulario();
      }

      if (estado.rol === 'Asistente') {
        document.getElementById('panelDesc').textContent = 'Rol Asistente: habilitado únicamente Listar y Agregar en Clientes, Productos y Proveedores.';
      } else if (operacion === 'modificar') {
        document.getElementById('panelDesc').textContent = 'Selecciona "Modificar" en la fila deseada para editarla.';
      } else if (operacion === 'eliminar') {
        document.getElementById('panelDesc').textContent = 'Selecciona "Eliminar" en la fila para mover el registro a _Papelera.';
      } else {
        document.getElementById('panelDesc').textContent = 'Administración directa con Google Sheets.';
      }

      cargarDatos();
    }

    function abrirFormulario(modo, registro) {
      if (estado.rol === 'Asistente' && modo !== 'agregar') return;

      const campos = ESTRUCTURA_TABLAS[estado.hoja] || ['ID', 'Nombre', 'Estado'];
      estado.editandoId = (modo === 'modificar' && registro) ? registro['ID'] : null;

      document.getElementById('formTitle').textContent = modo === 'modificar'
        ? `Modificar en ${estado.hoja} (ID: ${estado.editandoId})`
        : `Agregar registro en ${estado.hoja}`;

      document.getElementById('dynamicFields').innerHTML = campos.map(campo => {
        const val = registro && registro[campo] !== undefined ? registro[campo] : '';
        const readonly = (campo === 'ID' && modo === 'modificar') ? 'readonly' : '';
        const placeholder = campo === 'ID' ? 'Automático si queda vacío' : '';
        return `
          <div>
            <label style="display:block; font-size:11px; color:var(--nf-gray); margin-bottom:5px;">${campo}</label>
            <input type="text" name="${campo}" value="${String(val).replace(/"/g, '&quot;')}" placeholder="${placeholder}" ${readonly} />
          </div>
        `;
      }).join('');

      document.getElementById('formContainer').style.display = 'block';
    }

    function cerrarFormulario() {
      document.getElementById('formContainer').style.display = 'none';
      estado.editandoId = null;
    }

    document.getElementById('recordForm').addEventListener('submit', async (e) => {
      e.preventDefault();
      const fd = new FormData(e.target);
      const datos = {};
      for (const [k, v] of fd.entries()) datos[k] = v;

      const accion = estado.editandoId ? 'modificar' : 'agregar';
      if (estado.rol === 'Asistente' && accion !== 'agregar') return;

      setStatus(`Enviando ${accion} a ${estado.hoja}...`);

      try {
        const res = await enviarPost({
          accion,
          hoja: estado.hoja,
          id: estado.editandoId,
          usuario: estado.usuario,
          rol: estado.rol,
          datos
        });

        if (res.ok) {
          setStatus(`✔ Registro ${accion === 'agregar' ? 'agregado' : 'modificado'} en Google Sheets.`);
          cerrarFormulario();
          cargarDatos();
        } else {
          setStatus(`✖ Error: ${res.error}`);
        }
      } catch (err) {
        setStatus(`✖ Error de red: ${err.message}`);
      }
    });

    async function cargarDatos() {
      setStatus(`Cargando ${estado.hoja}...`);
      try {
        const url = `${estado.apiUrl}?accion=listar&hoja=${encodeURIComponent(estado.hoja)}`;
        const resp = await fetch(url);
        const data = await resp.json();

        if (!data.ok) {
          setStatus(`✖ ${data.error}`);
          estado.registros = [];
          renderizarTabla([]);
          return;
        }

        estado.registros = data.datos || [];
        document.getElementById('kpiTotal').textContent = estado.registros.length;
        setStatus(`✔ ${estado.registros.length} registro(s) en "${estado.hoja}".`);
        renderizarTabla(estado.registros);
      } catch (err) {
        setStatus(`✖ Error al consultar Apps Script: ${err.message}`);
      }
    }

    function filtrarTabla() {
      const q = document.getElementById('filterInput').value.toLowerCase().trim();
      if (!q) {
        renderizarTabla(estado.registros);
        return;
      }
      const filtrados = estado.registros.filter(row =>
        Object.values(row).some(val => String(val).toLowerCase().includes(q))
      );
      renderizarTabla(filtrados);
    }

    function renderizarTabla(lista) {
      const campos = ESTRUCTURA_TABLAS[estado.hoja] || (lista[0] ? Object.keys(lista[0]).filter(k => k !== '_fila') : ['ID']);
      const puedeEditarBorrar = estado.rol === 'Administrador' && !estado.hoja.startsWith('_');

      document.getElementById('gridHead').innerHTML = `
        <tr>
          ${campos.map(c => `<th>${c}</th>`).join('')}
          ${puedeEditarBorrar ? '<th>Acciones</th>' : ''}
        </tr>
      `;

      const tbody = document.getElementById('gridBody');
      if (!lista.length) {
        tbody.innerHTML = `<tr><td colspan="${campos.length + (puedeEditarBorrar ? 1 : 0)}" style="text-align:center; color:var(--nf-gray); padding:20px;">Sin registros en ${estado.hoja}.</td></tr>`;
        return;
      }

      tbody.innerHTML = lista.map((fila) => {
        const idxReal = estado.registros.indexOf(fila);
        const celdas = campos.map(c => `<td>${fila[c] ?? ''}</td>`).join('');
        const acciones = puedeEditarBorrar
          ? `<td>
              <button class="icon-btn" style="padding:4px 9px; margin-right:4px;" onclick="prepararEdicion(${idxReal})">Modificar</button>
              <button class="icon-btn danger" style="padding:4px 9px;" onclick="confirmarEliminar('${String(fila['ID'] || '').replace(/'/g, '')}', ${fila._fila})">Eliminar</button>
            </td>`
          : '';
        return `<tr>${celdas}${acciones}</tr>`;
      }).join('');
    }

    function prepararEdicion(idx) {
      if (estado.rol !== 'Administrador') return;
      const reg = estado.registros[idx];
      if (!reg) return;
      abrirFormulario('modificar', reg);
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    async function confirmarEliminar(id, fila) {
      if (estado.rol !== 'Administrador') return;
      if (!confirm(`¿Eliminar este registro de ${estado.hoja}? Se guardará copia en _Papelera.`)) return;
      setStatus('Eliminando registro...');
      try {
        const res = await enviarPost({
          accion: 'eliminar',
          hoja: estado.hoja,
          id,
          fila,
          usuario: estado.usuario,
          rol: estado.rol
        });
        if (res.ok) {
          setStatus('✔ Registro eliminado y enviado a _Papelera.');
          cargarDatos();
        } else {
          setStatus(`✖ Error: ${res.error}`);
        }
      } catch (err) {
        setStatus(`✖ Error de conexión: ${err.message}`);
      }
    }

    async function enviarPost(payload) {
      const resp = await fetch(estado.apiUrl, {
        method: 'POST',
        headers: { 'Content-Type': 'text/plain;charset=utf-8' },
        body: JSON.stringify(payload)
      });
      return resp.json();
    }

    function cerrarSesion() {
      document.getElementById('appView').style.display = 'none';
      document.getElementById('loginView').style.display = 'flex';
    }

    function setStatus(texto) {
      document.getElementById('statusText').textContent = texto;
    }
  </script>
</body>
</html>
