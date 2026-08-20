<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ENGEX - ERP de Controle de Patrimônio, Kits, Contratos & Financeiro</title>

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Firebase SDKs (Compatiblity Mode para execução direta no navegador) -->
  <script src="https://www.gstatic.com/firebasejs/10.8.0/firebase-app-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/10.8.0/firebase-firestore-compat.js"></script>

  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            engex: {
              50: '#f0f9fa',
              100: '#dcf0f4',
              200: '#bce1e8',
              500: '#337c8d',
              600: '#2b7a8d',
              700: '#236373',
              800: '#1d505d',
              900: '#13353e',
            }
          }
        }
      }
    }
  </script>
</head>
<body class="bg-slate-900/5 min-h-screen font-sans text-slate-800 pb-12 antialiased selection:bg-engex-500 selection:text-white">

  <!-- Header ENGEX -->
  <header class="bg-gradient-to-r from-engex-900 via-engex-800 to-slate-900 text-white shadow-2xl sticky top-0 z-40 border-b border-engex-700/50 backdrop-blur-md">
    <div class="max-w-7xl mx-auto px-4 py-3 flex flex-col lg:flex-row justify-between items-center gap-4">
      <div class="flex items-center gap-3.5">
        <div class="bg-white p-2 rounded-xl shadow-md border border-white/20 flex items-center justify-center">
          <svg class="w-7 h-7 text-engex-600" viewBox="0 0 100 100" fill="currentColor">
            <rect x="5" y="5" width="90" height="90" fill="none" stroke="currentColor" stroke-width="10"/>
            <polygon points="50,22 35,37 43,37 43,43 37,43 37,35 22,50 37,65 37,57 43,57 43,63 35,63 50,78 65,63 57,63 57,57 63,57 63,65 78,50 63,35 63,43 57,43 57,37 65,37"/>
          </svg>
        </div>
        <div>
          <div class="flex items-center gap-2">
            <h1 class="text-2xl font-black tracking-wider text-white drop-shadow">ENGEX</h1>
            <span class="bg-engex-500/30 text-engex-100 text-[10px] uppercase tracking-widest font-bold px-2.5 py-0.5 rounded-full border border-engex-400/30">Enterprise Cloud</span>
          </div>
          <p class="text-xs text-engex-200/90 font-medium">Gestão Integrada • Firebase Nuvem Conectado</p>
        </div>
      </div>
      
      <!-- Navegação principal -->
      <nav class="flex bg-slate-900/70 p-1.5 rounded-2xl text-xs sm:text-sm font-semibold gap-1 border border-white/10 shadow-inner overflow-x-auto max-w-full">
        <button onclick="switchTab('dashboard')" id="btn-tab-dashboard" class="px-3.5 py-2 rounded-xl transition flex items-center gap-1.5">📊 Dashboard</button>
        <button onclick="switchTab('financeiro')" id="btn-tab-financeiro" class="px-3.5 py-2 rounded-xl transition flex items-center gap-1.5">💰 Financeiro</button>
        <button onclick="switchTab('ativos')" id="btn-tab-ativos" class="px-3.5 py-2 rounded-xl transition flex items-center gap-1.5">📦 Patrimônios</button>
        <button onclick="switchTab('colaboradores')" id="btn-tab-colaboradores" class="px-3.5 py-2 rounded-xl transition flex items-center gap-1.5">👥 Equipe</button>
        <button onclick="switchTab('contratos')" id="btn-tab-contratos" class="px-3.5 py-2 rounded-xl transition flex items-center gap-1.5">📑 Contratos / UN</button>
        <button onclick="switchTab('entregas')" id="btn-tab-entregas" class="px-3.5 py-2 rounded-xl transition flex items-center gap-1.5">🧰 Entrega de Kit</button>
        <button onclick="switchTab('historico')" id="btn-tab-historico" class="px-3.5 py-2 rounded-xl transition flex items-center gap-1.5">📜 Auditoria</button>
        <button onclick="switchTab('importacao')" id="btn-tab-importacao" class="px-3.5 py-2 rounded-xl transition flex items-center gap-1.5">📥 CSV & Nuvem</button>
      </nav>
    </div>
  </header>

  <main class="max-w-7xl mx-auto px-4 mt-6">

    <!-- Indicador de Status DB -->
    <div id="db-status" class="mb-5 bg-white border border-slate-200/80 p-3.5 rounded-2xl shadow-sm flex items-center justify-between text-xs">
      <div class="flex items-center gap-3">
        <span id="db-status-dot" class="w-3 h-3 rounded-full bg-amber-500 animate-pulse"></span>
        <div>
          <span id="db-status-text" class="font-bold text-slate-800">Conectando ao Firebase Nuvem...</span>
          <span class="text-slate-400 block text-[11px]" id="db-status-sub">Projeto: engex-patrimonio</span>
        </div>
      </div>
      <div class="flex items-center gap-2">
        <span class="bg-engex-50 text-engex-700 px-2.5 py-1 rounded-lg border border-engex-100 font-bold" id="ram-usage">RAM: Sincronizado</span>
      </div>
    </div>

    <!-- ================= TAB 0: DASHBOARD ================= -->
    <section id="tab-dashboard" class="tab-content space-y-6">
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-4 md:gap-6">
        <div class="bg-white p-5 rounded-2xl shadow-sm border border-slate-200/80 hover:shadow-md transition">
          <p class="text-xs font-bold uppercase tracking-wider text-slate-400">Total Patrimônios</p>
          <h3 class="text-3xl font-black text-slate-800 mt-1" id="kpi-total-ativos">0</h3>
          <p class="text-[11px] text-slate-500 mt-1 font-medium">Equipamentos no inventário</p>
        </div>
        <div class="bg-white p-5 rounded-2xl shadow-sm border border-slate-200/80 hover:shadow-md transition">
          <p class="text-xs font-bold uppercase tracking-wider text-amber-500">Em Custódia</p>
          <h3 class="text-3xl font-black text-amber-600 mt-1" id="kpi-ativos-uso">0</h3>
          <p class="text-[11px] text-slate-500 mt-1 font-medium">Alocados com funcionários</p>
        </div>
        <div class="bg-white p-5 rounded-2xl shadow-sm border border-slate-200/80 hover:shadow-md transition">
          <p class="text-xs font-bold uppercase tracking-wider text-emerald-500">Disponíveis</p>
          <h3 class="text-3xl font-black text-emerald-600 mt-1" id="kpi-ativos-estoque">0</h3>
          <p class="text-[11px] text-slate-500 mt-1 font-medium">Prontos em Estoque</p>
        </div>
        <div class="bg-white p-5 rounded-2xl shadow-sm border border-slate-200/80 hover:shadow-md transition">
          <p class="text-xs font-bold uppercase tracking-wider text-engex-600">Contratos Ativos</p>
          <h3 class="text-3xl font-black text-engex-700 mt-1" id="kpi-total-contratos">0</h3>
          <p class="text-[11px] text-slate-500 mt-1 font-medium">Projetos em Execução</p>
        </div>
      </div>

      <div class="grid lg:grid-cols-3 gap-6">
        <div class="lg:col-span-2 bg-white p-6 rounded-2xl shadow-sm border border-slate-200/80">
          <h3 class="font-bold text-slate-800 mb-4 flex items-center justify-between">
            <span class="flex items-center gap-2">🔄 Últimas Movimentações Realizadas</span>
            <button onclick="switchTab('historico')" class="text-xs text-engex-600 hover:underline">Ver Histórico →</button>
          </h3>
          <div id="dash-ultimas-entregas" class="space-y-3 text-sm text-slate-600"></div>
        </div>

        <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200/80 space-y-4">
          <h3 class="font-bold text-slate-800">📊 Distribuição por Unidade de Negócio (UN)</h3>
          <div id="dash-unidades" class="space-y-3"></div>
        </div>
      </div>
    </section>

    <!-- ================= TAB FINANCEIRO ================= -->
    <section id="tab-financeiro" class="tab-content space-y-6 hidden">
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-4 md:gap-6">
        <div class="bg-white p-5 rounded-2xl shadow-sm border border-slate-200/80">
          <p class="text-xs font-bold uppercase tracking-wider text-slate-400">Valor Total de Ativos</p>
          <h3 class="text-2xl lg:text-3xl font-black text-slate-800 mt-1" id="fin-val-total">R$ 0,00</h3>
          <p class="text-[11px] text-slate-500 mt-1">Soma do valor estimado</p>
        </div>
        <div class="bg-white p-5 rounded-2xl shadow-sm border border-slate-200/80">
          <p class="text-xs font-bold uppercase tracking-wider text-amber-500">Valor em Custódia</p>
          <h3 class="text-2xl lg:text-3xl font-black text-amber-600 mt-1" id="fin-val-custodia">R$ 0,00</h3>
          <p class="text-[11px] text-slate-500 mt-1">Alocado em campo/equipe</p>
        </div>
        <div class="bg-white p-5 rounded-2xl shadow-sm border border-slate-200/80">
          <p class="text-xs font-bold uppercase tracking-wider text-emerald-500">Valor em Estoque</p>
          <h3 class="text-2xl lg:text-3xl font-black text-emerald-600 mt-1" id="fin-val-estoque">R$ 0,00</h3>
          <p class="text-[11px] text-slate-500 mt-1">Disponível para atribuição</p>
        </div>
        <div class="bg-white p-5 rounded-2xl shadow-sm border border-slate-200/80">
          <p class="text-xs font-bold uppercase tracking-wider text-engex-600">Ticket Médio / Ativo</p>
          <h3 class="text-2xl lg:text-3xl font-black text-engex-700 mt-1" id="fin-val-medio">R$ 0,00</h3>
          <p class="text-[11px] text-slate-500 mt-1">Custo médio por equipamento</p>
        </div>
      </div>

      <div class="grid lg:grid-cols-3 gap-6">
        <div class="bg-white rounded-2xl shadow-sm border border-slate-200/80 overflow-hidden">
          <div class="p-5 border-b border-slate-100">
            <h3 class="font-bold text-slate-800 text-base">🏢 Investimento por UN</h3>
            <p class="text-xs text-slate-400">Total alocado por Unidade de Negócio</p>
          </div>
          <div class="overflow-x-auto">
            <table class="w-full text-left text-sm">
              <thead class="bg-slate-50 text-slate-500 text-xs uppercase font-semibold">
                <tr>
                  <th class="p-3">Unidade (UN)</th>
                  <th class="p-3">Qtd</th>
                  <th class="p-3 text-right">Valor R$</th>
                </tr>
              </thead>
              <tbody id="fin-tabela-un" class="divide-y divide-slate-100 text-xs"></tbody>
            </table>
          </div>
        </div>

        <div class="bg-white rounded-2xl shadow-sm border border-slate-200/80 overflow-hidden">
          <div class="p-5 border-b border-slate-100">
            <h3 class="font-bold text-slate-800 text-base">📑 Investimento por Contrato</h3>
            <p class="text-xs text-slate-400">Total alocado em cada projeto</p>
          </div>
          <div class="overflow-x-auto">
            <table class="w-full text-left text-sm">
              <thead class="bg-slate-50 text-slate-500 text-xs uppercase font-semibold">
                <tr>
                  <th class="p-3">Contrato</th>
                  <th class="p-3">Qtd</th>
                  <th class="p-3 text-right">Valor R$</th>
                </tr>
              </thead>
              <tbody id="fin-tabela-contrato" class="divide-y divide-slate-100 text-xs"></tbody>
            </table>
          </div>
        </div>

        <div class="bg-white rounded-2xl shadow-sm border border-slate-200/80 overflow-hidden">
          <div class="p-5 border-b border-slate-100">
            <h3 class="font-bold text-slate-800 text-base">📦 Valor por Categoria</h3>
            <p class="text-xs text-slate-400">Notebooks, Celulares, Ferramentas, etc.</p>
          </div>
          <div class="overflow-x-auto">
            <table class="w-full text-left text-sm">
              <thead class="bg-slate-50 text-slate-500 text-xs uppercase font-semibold">
                <tr>
                  <th class="p-3">Categoria</th>
                  <th class="p-3">Qtd</th>
                  <th class="p-3 text-right">Valor R$</th>
                </tr>
              </thead>
              <tbody id="fin-tabela-categoria" class="divide-y divide-slate-100 text-xs"></tbody>
            </table>
          </div>
        </div>
      </div>
    </section>

    <!-- ================= TAB 1: PATRIMÔNIOS ================= -->
    <section id="tab-ativos" class="tab-content space-y-6 hidden">
      <div class="grid lg:grid-cols-3 gap-6">
        <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200/80">
          <h2 class="font-bold text-lg text-slate-800 mb-4 flex items-center gap-2">
            <span class="text-engex-600">➕</span> Cadastrar Novo Patrimônio
          </h2>
          <form id="form-ativo" class="space-y-3">
            <div>
              <label class="text-xs font-semibold text-slate-600">Código da Tag (ENGEX)</label>
              <input type="text" id="ativo-tag" placeholder="ex: ENG-NB-001" required class="w-full p-2.5 border rounded-xl text-sm focus:ring-2 focus:ring-engex-500 outline-none">
            </div>
            <div>
              <label class="text-xs font-semibold text-slate-600">Descrição do Equipamento</label>
              <input type="text" id="ativo-nome" placeholder="ex: Notebook Dell i7 16GB" required class="w-full p-2.5 border rounded-xl text-sm focus:ring-2 focus:ring-engex-500 outline-none">
            </div>
            <div class="grid grid-cols-2 gap-3">
              <div>
                <label class="text-xs font-semibold text-slate-600">Categoria</label>
                <select id="ativo-categoria" class="w-full p-2.5 border rounded-xl text-sm focus:ring-2 focus:ring-engex-500 outline-none">
                  <option value="Notebook">Notebook</option>
                  <option value="Smartphone / Celular">Smartphone / Celular</option>
                  <option value="Monitor / TV">Monitor / TV</option>
                  <option value="Tablet">Tablet</option>
                  <option value="Periféricos">Periféricos</option>
                  <option value="Equipamento de Campo">Equipamento de Campo</option>
                  <option value="Outros">Outros</option>
                </select>
              </div>
              <div>
                <label class="text-xs font-semibold text-slate-600">Nº Série <span class="text-slate-400 font-normal">(Opcional)</span></label>
                <input type="text" id="ativo-sn" placeholder="ex: SN1234567" class="w-full p-2.5 border rounded-xl text-sm focus:ring-2 focus:ring-engex-500 outline-none">
              </div>
            </div>
            <div class="grid grid-cols-2 gap-3">
              <div>
                <label class="text-xs font-semibold text-slate-600">Unidade de Negócio (UN)</label>
                <select id="ativo-un" class="w-full p-2.5 border rounded-xl text-sm focus:ring-2 focus:ring-engex-500 outline-none">
                  <option value="">Selecione uma UN</option>
                </select>
              </div>
              <div>
                <label class="text-xs font-semibold text-slate-600">Contrato Vinculado</label>
                <select id="ativo-contrato" class="w-full p-2.5 border rounded-xl text-sm focus:ring-2 focus:ring-engex-500 outline-none">
                  <option value="">Selecione um Contrato</option>
                </select>
              </div>
            </div>
            <div class="grid grid-cols-2 gap-3">
              <div>
                <label class="text-xs font-semibold text-slate-600">Estado de Conservação</label>
                <select id="ativo-estado" class="w-full p-2.5 border rounded-xl text-sm focus:ring-2 focus:ring-engex-500 outline-none">
                  <option value="Novo">Novo</option>
                  <option value="Ótimo">Ótimo Estado</option>
                  <option value="Usado">Usado</option>
                  <option value="Avariado">Avariado</option>
                  <option value="Manutenção">Em Manutenção</option>
                </select>
              </div>
              <div>
                <label class="text-xs font-semibold text-slate-600">Valor Estimado (R$)</label>
                <input type="number" step="0.01" id="ativo-valor" placeholder="0.00" class="w-full p-2.5 border rounded-xl text-sm focus:ring-2 focus:ring-engex-500 outline-none">
              </div>
            </div>
            <button type="submit" class="w-full bg-engex-600 hover:bg-engex-700 text-white font-semibold py-2.5 rounded-xl text-sm transition shadow-sm">Salvar Patrimônio</button>
          </form>
        </div>

        <div class="lg:col-span-2 bg-white rounded-2xl shadow-sm border border-slate-200/80 overflow-hidden flex flex-col">
          <div class="p-5 border-b border-slate-100 flex flex-col sm:flex-row justify-between items-start sm:items-center gap-3">
            <div>
              <h2 class="font-bold text-lg text-slate-800">Inventário Geral ENGEX</h2>
              <p class="text-xs text-slate-500" id="info-qtd-ativos">Carregando...</p>
            </div>
            <div class="flex items-center gap-2 w-full sm:w-auto">
              <input type="text" id="busca-ativo" oninput="debounceSearchAtivos()" placeholder="🔍 Buscar por tag, modelo, contrato..." class="p-2 border rounded-xl text-sm w-full sm:w-60 outline-none focus:ring-2 focus:ring-engex-500">
              <select id="pag-tamanho-ativo" onchange="alterarTamanhoPaginaAtivos(this.value)" class="p-2 border rounded-xl text-sm outline-none">
                <option value="10">10 / pág</option>
                <option value="25" selected>25 / pág</option>
                <option value="50">50 / pág</option>
              </select>
            </div>
          </div>
          <div class="overflow-x-auto flex-1">
            <table class="w-full text-left text-sm">
              <thead class="bg-slate-50/80 text-slate-500 uppercase text-xs font-semibold">
                <tr>
                  <th class="p-4">Tag / QR</th>
                  <th class="p-4">Equipamento</th>
                  <th class="p-4">Contrato / UN</th>
                  <th class="p-4">Status / Custódia</th>
                  <th class="p-4 text-center">Ações</th>
                </tr>
              </thead>
              <tbody id="tabela-ativos" class="divide-y divide-slate-100"></tbody>
            </table>
          </div>
          <div class="p-4 bg-slate-50 border-t border-slate-100 flex justify-between items-center text-xs text-slate-500">
            <span id="pag-info-ativos">Página 1 de 1</span>
            <div class="flex gap-2">
              <button onclick="mudarPaginaAtivos(-1)" id="btn-prev-ativo" class="px-3 py-1 bg-white border rounded-lg hover:bg-slate-100 disabled:opacity-50">Anterior</button>
              <button onclick="mudarPaginaAtivos(1)" id="btn-next-ativo" class="px-3 py-1 bg-white border rounded-lg hover:bg-slate-100 disabled:opacity-50">Próxima</button>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ================= TAB 2: COLABORADORES ================= -->
    <section id="tab-colaboradores" class="tab-content space-y-6 hidden">
      <div class="grid lg:grid-cols-3 gap-6">
        <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200/80">
          <h2 class="font-bold text-lg text-slate-800 mb-4 flex items-center gap-2">
            <span class="text-engex-600">👤</span> Cadastrar Colaborador
          </h2>
          <form id="form-colaborador" class="space-y-3">
            <div>
              <label class="text-xs font-semibold text-slate-600">Nome Completo</label>
              <input type="text" id="colab-nome" placeholder="ex: Roberto Santos" required class="w-full p-2.5 border rounded-xl text-sm focus:ring-2 focus:ring-engex-500 outline-none">
            </div>
            <div class="grid grid-cols-2 gap-3">
              <div>
                <label class="text-xs font-semibold text-slate-600">Cargo</label>
                <input type="text" id="colab-cargo" placeholder="ex: Engenheiro" required class="w-full p-2.5 border rounded-xl text-sm focus:ring-2 focus:ring-engex-500 outline-none">
              </div>
              <div>
                <label class="text-xs font-semibold text-slate-600">Unidade de Negócio</label>
                <select id="colab-un" class="w-full p-2.5 border rounded-xl text-sm focus:ring-2 focus:ring-engex-500 outline-none">
                  <option value="">Selecione uma UN</option>
                </select>
              </div>
            </div>
            <div class="grid grid-cols-2 gap-3">
              <div>
                <label class="text-xs font-semibold text-slate-600">CPF / Matrícula</label>
                <input type="text" id="colab-doc" placeholder="ex: 123.456.789-00" required class="w-full p-2.5 border rounded-xl text-sm focus:ring-2 focus:ring-engex-500 outline-none">
              </div>
              <div>
                <label class="text-xs font-semibold text-slate-600">E-mail Corporativo</label>
                <input type="email" id="colab-email" placeholder="roberto@engex.com.br" class="w-full p-2.5 border rounded-xl text-sm focus:ring-2 focus:ring-engex-500 outline-none">
              </div>
            </div>
            <button type="submit" class="w-full bg-emerald-600 hover:bg-emerald-700 text-white font-semibold py-2.5 rounded-xl text-sm transition shadow-sm">Salvar Colaborador</button>
          </form>
        </div>

        <div class="lg:col-span-2 bg-white rounded-2xl shadow-sm border border-slate-200/80 overflow-hidden flex flex-col">
          <div class="p-5 border-b border-slate-100 flex justify-between items-center">
            <h2 class="font-bold text-lg text-slate-800">Equipe ENGEX</h2>
            <input type="text" id="busca-colab" oninput="renderColaboradoresData()" placeholder="🔍 Buscar funcionário..." class="p-2 border rounded-xl text-sm w-64 outline-none focus:ring-2 focus:ring-engex-500">
          </div>
          <div class="overflow-x-auto flex-1">
            <table class="w-full text-left text-sm">
              <thead class="bg-slate-50 text-slate-500 uppercase text-xs font-semibold">
                <tr>
                  <th class="p-4">Colaborador</th>
                  <th class="p-4">Cargo / UN</th>
                  <th class="p-4">CPF / Doc</th>
                  <th class="p-4">Itens sob Posse</th>
                  <th class="p-4 text-center">Ações</th>
                </tr>
              </thead>
              <tbody id="tabela-colaboradores" class="divide-y divide-slate-100"></tbody>
            </table>
          </div>
        </div>
      </div>
    </section>

    <!-- ================= TAB 3: CONTRATOS & UN ================= -->
    <section id="tab-contratos" class="tab-content space-y-6 hidden">
      <div class="grid lg:grid-cols-2 gap-6">
        <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200/80 space-y-4">
          <h2 class="font-bold text-lg text-slate-800 flex items-center gap-2">
            <span class="text-engex-600">🏢</span> Unidades de Negócio (UN)
          </h2>
          <form id="form-un" class="flex gap-2">
            <input type="text" id="un-nome" placeholder="ex: UN - Infraestrutura" required class="flex-1 p-2.5 border rounded-xl text-sm outline-none focus:ring-2 focus:ring-engex-500">
            <button type="submit" class="bg-engex-600 text-white font-bold px-4 py-2.5 rounded-xl text-sm hover:bg-engex-700 transition">Adicionar UN</button>
          </form>

          <div class="border rounded-xl overflow-hidden mt-4">
            <table class="w-full text-left text-sm">
              <thead class="bg-slate-50 text-slate-500 text-xs font-semibold uppercase">
                <tr>
                  <th class="p-3">Nome da UN</th>
                  <th class="p-3 text-center">Ações</th>
                </tr>
              </thead>
              <tbody id="tabela-un" class="divide-y divide-slate-100"></tbody>
            </table>
          </div>
        </div>

        <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200/80 space-y-4">
          <h2 class="font-bold text-lg text-slate-800 flex items-center gap-2">
            <span class="text-engex-600">📑</span> Cadastro de Contratos
          </h2>
          <form id="form-contrato" class="space-y-3">
            <div>
              <label class="text-xs font-semibold text-slate-600">Número do Contrato</label>
              <input type="text" id="contrato-num" placeholder="ex: CT-2026/089" required class="w-full p-2.5 border rounded-xl text-sm outline-none focus:ring-2 focus:ring-engex-500">
            </div>
            <div>
              <label class="text-xs font-semibold text-slate-600">Nome do Projeto</label>
              <input type="text" id="contrato-nome" placeholder="ex: Ampliação Estação de Tratamento" required class="w-full p-2.5 border rounded-xl text-sm outline-none focus:ring-2 focus:ring-engex-500">
            </div>
            <div>
              <label class="text-xs font-semibold text-slate-600">Unidade de Negócio</label>
              <select id="contrato-un" required class="w-full p-2.5 border rounded-xl text-sm outline-none focus:ring-2 focus:ring-engex-500">
                <option value="">Selecione uma UN</option>
              </select>
            </div>
            <button type="submit" class="w-full bg-slate-800 hover:bg-slate-900 text-white font-bold py-2.5 rounded-xl text-sm transition">Salvar Contrato</button>
          </form>

          <div class="border rounded-xl overflow-hidden mt-4">
            <table class="w-full text-left text-sm">
              <thead class="bg-slate-50 text-slate-500 text-xs font-semibold uppercase">
                <tr>
                  <th class="p-3">Contrato</th>
                  <th class="p-3">Projeto</th>
                  <th class="p-3">UN</th>
                  <th class="p-3 text-center">Ações</th>
                </tr>
              </thead>
              <tbody id="tabela-contratos" class="divide-y divide-slate-100"></tbody>
            </table>
          </div>
        </div>
      </div>
    </section>

    <!-- ================= TAB 4: ENTREGA DE KIT ================= -->
    <section id="tab-entregas" class="tab-content space-y-6 hidden">
      <div class="grid lg:grid-cols-3 gap-6">
        <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200/80 space-y-4">
          <div class="flex items-center gap-2 border-b pb-3">
            <span class="text-2xl">🧰</span>
            <div>
              <h2 class="font-bold text-lg text-slate-800">Montar Kit de Saída</h2>
              <p class="text-xs text-slate-500">Adicione patrimônios ao Kit do colaborador</p>
            </div>
          </div>

          <div>
            <label class="text-xs font-semibold text-slate-600">1. Selecionar Patrimônio Disponível</label>
            <div class="flex gap-2 mt-1">
              <select id="entrega-ativo-select" class="flex-1 p-2.5 border rounded-xl text-sm outline-none bg-slate-50 focus:ring-2 focus:ring-engex-500">
                <option value="">Carregando estoque...</option>
              </select>
              <button onclick="adicionarAoKit()" class="bg-engex-600 hover:bg-engex-700 text-white font-bold px-3 py-2.5 rounded-xl text-sm transition">
                + Kit
              </button>
            </div>
          </div>

          <div class="border-t pt-3">
            <label class="text-xs font-semibold text-slate-600">2. Colaborador Responsável</label>
            <select id="entrega-colab-select" class="w-full p-2.5 border rounded-xl text-sm outline-none bg-slate-50 focus:ring-2 focus:ring-engex-500 mt-1">
              <option value="">Selecione o funcionário</option>
            </select>
          </div>

          <div>
            <label class="text-xs font-semibold text-slate-600">Acessórios Gerais do Kit</label>
            <input type="text" id="entrega-acessorios" placeholder="ex: Carregadores, Mochila, Periféricos" class="w-full p-2.5 border rounded-xl text-sm outline-none focus:ring-2 focus:ring-engex-500 mt-1">
          </div>

          <div>
            <label class="text-xs font-semibold text-slate-600">Observações de Guarda</label>
            <textarea id="entrega-obs" rows="2" placeholder="ex: Equipamentos do Kit testados e em pleno funcionamento." class="w-full p-2.5 border rounded-xl text-sm outline-none focus:ring-2 focus:ring-engex-500 mt-1"></textarea>
          </div>

          <button onclick="confirmarEntregaKit()" class="w-full bg-emerald-600 hover:bg-emerald-700 text-white font-bold py-3 rounded-xl transition shadow-md flex items-center justify-center gap-2">
            <span>🖨️ Finalizar Kit & Emitir Termo Unificado</span>
          </button>
        </div>

        <div class="lg:col-span-2 bg-white p-6 rounded-2xl shadow-sm border border-slate-200/80 flex flex-col justify-between">
          <div>
            <div class="flex justify-between items-center border-b pb-3 mb-4">
              <h3 class="font-bold text-base text-slate-800 flex items-center gap-2">
                <span>📋 Itens no Kit Atual</span>
                <span id="badge-kit-count" class="bg-engex-100 text-engex-800 text-xs font-extrabold px-2.5 py-0.5 rounded-full">0 Itens</span>
              </h3>
              <button onclick="limparKitAtual()" class="text-xs text-rose-600 hover:underline">Limpar Kit</button>
            </div>

            <div class="overflow-x-auto">
              <table class="w-full text-left text-sm">
                <thead class="bg-slate-50 text-slate-500 text-xs font-semibold uppercase">
                  <tr>
                    <th class="p-3">Código Tag</th>
                    <th class="p-3">Equipamento</th>
                    <th class="p-3">Nº Série</th>
                    <th class="p-3">Contrato/UN</th>
                    <th class="p-3 text-center">Ação</th>
                  </tr>
                </thead>
                <tbody id="tabela-kit-itens" class="divide-y divide-slate-100">
                  <tr><td colspan="5" class="p-6 text-center text-slate-400 italic">Nenhum equipamento adicionado ao Kit.</td></tr>
                </tbody>
              </table>
            </div>
          </div>

          <div class="bg-slate-50 p-4 rounded-xl border border-slate-200/60 mt-6 flex justify-between items-center text-xs text-slate-600">
            <span>ℹ️ Todos os patrimônios nesta lista serão consolidados em um <b>único documento PDF</b>.</span>
          </div>
        </div>
      </div>
    </section>

    <!-- ================= TAB 5: HISTÓRICO GERAL ================= -->
    <section id="tab-historico" class="tab-content space-y-6 hidden">
      <div class="bg-white rounded-2xl shadow-sm border border-slate-200/80 overflow-hidden">
        <div class="p-5 border-b border-slate-100">
          <h2 class="font-bold text-lg text-slate-800">Trilha de Auditoria & Histórico Geral</h2>
        </div>
        <div class="overflow-x-auto">
          <table class="w-full text-left text-sm">
            <thead class="bg-slate-50 text-slate-500 uppercase text-xs font-semibold">
              <tr>
                <th class="p-4">Data/Hora</th>
                <th class="p-4">Ativo(s) no Kit</th>
                <th class="p-4">Colaborador</th>
                <th class="p-4">Contrato / UN</th>
                <th class="p-4">Tipo</th>
                <th class="p-4 text-center">Ações</th>
              </tr>
            </thead>
            <tbody id="tabela-historico" class="divide-y divide-slate-100"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- ================= TAB 6: IMPORTAÇÃO CSV & NUVEM ================= -->
    <section id="tab-importacao" class="tab-content space-y-6 hidden">
      <div class="grid lg:grid-cols-2 gap-6">
        <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200/80 space-y-4">
          <div class="flex items-center gap-2 border-b pb-3">
            <span class="text-2xl">📥</span>
            <div>
              <h2 class="font-bold text-lg text-slate-800">Importação em Lote (.CSV)</h2>
              <p class="text-xs text-slate-500">Cadastre múltiplos patrimônios ou equipe via planilha</p>
            </div>
          </div>

          <div class="space-y-3">
            <label class="text-xs font-semibold text-slate-700 block">1. Baixar Modelos em CSV (Gabarito)</label>
            <div class="flex gap-3">
              <button onclick="downloadCSVTemplate('ativos')" class="flex-1 bg-engex-50 border border-engex-200 text-engex-700 hover:bg-engex-100 py-2 px-3 rounded-xl text-xs font-bold transition">
                📄 Modelo Patrimônios
              </button>
              <button onclick="downloadCSVTemplate('colaboradores')" class="flex-1 bg-emerald-50 border border-emerald-200 text-emerald-700 hover:bg-emerald-100 py-2 px-3 rounded-xl text-xs font-bold transition">
                📄 Modelo Colaboradores
              </button>
            </div>
          </div>

          <div class="border-t pt-4 space-y-3">
            <label class="text-xs font-semibold text-slate-700 block">2. Selecione o Tipo de Importação</label>
            <select id="csv-tipo-importacao" class="w-full p-2.5 border rounded-xl text-sm outline-none focus:ring-2 focus:ring-engex-500 bg-slate-50">
              <option value="ativos">Importar Patrimônios / Ativos</option>
              <option value="colaboradores">Importar Colaboradores / Funcionários</option>
            </select>

            <label class="text-xs font-semibold text-slate-700 block mt-2">3. Escolha o Arquivo CSV</label>
            <input type="file" id="arquivo-csv-input" accept=".csv" class="block w-full text-xs text-slate-500 file:mr-4 file:py-2.5 file:px-4 file:rounded-xl file:border-0 file:text-xs file:font-semibold file:bg-slate-100 file:text-slate-700 hover:file:bg-slate-200 cursor-pointer">

            <button onclick="processarImportacaoCSV()" class="w-full bg-slate-800 hover:bg-slate-900 text-white font-bold py-2.5 rounded-xl text-xs transition shadow mt-2">
              🚀 Processar e Salvar Planilha
            </button>
          </div>
        </div>

        <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200/80 space-y-6">
          <div>
            <h2 class="font-bold text-lg text-slate-800 flex items-center gap-2">
              <span>💾</span> Backup Geral e Nuvem Firebase
            </h2>
            <p class="text-xs text-slate-500 mt-1">Backup local ou recarregamento do projeto Firebase configurado.</p>
          </div>

          <div class="grid sm:grid-cols-2 gap-3">
            <button onclick="exportarBackupJSON()" class="p-4 border border-slate-200 bg-slate-50 hover:bg-slate-100 rounded-xl text-left transition">
              <div class="text-slate-800 font-bold text-sm">💾 Backup JSON</div>
              <div class="text-[11px] text-slate-500 mt-0.5">Cópia de segurança total</div>
            </button>
            <button onclick="exportarCSV()" class="p-4 border border-emerald-200 bg-emerald-50 hover:bg-emerald-100 rounded-xl text-left transition">
              <div class="text-emerald-700 font-bold text-sm">📊 Exportar Excel (.CSV)</div>
              <div class="text-[11px] text-emerald-800 mt-0.5">Relatório do Inventário</div>
            </button>
          </div>

          <div class="bg-amber-50 p-4 rounded-xl border border-amber-200 text-xs text-amber-900 space-y-1">
            <p class="font-bold text-amber-950">🔥 Projeto Firebase Configurado:</p>
            <p class="font-mono text-[11px]">engex-patrimonio</p>
            <p class="text-[11px] text-amber-800 mt-1">A sincronização em nuvem está vinculada diretamente a este arquivo HTML.</p>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- MODAIS DE EDIÇÃO -->

  <!-- Modal Editar Ativo -->
  <div id="modal-editar-ativo" class="fixed inset-0 bg-slate-900/60 backdrop-blur-sm hidden items-center justify-center z-50 p-4">
    <div class="bg-white p-6 rounded-2xl max-w-lg w-full shadow-2xl space-y-4">
      <div class="flex justify-between items-center border-b pb-3">
        <h3 class="font-bold text-base text-slate-800">✏️ Editar Patrimônio</h3>
        <button onclick="fecharModal('modal-editar-ativo')" class="text-slate-400 font-bold">✕</button>
      </div>
      <form id="form-edit-ativo" class="space-y-3">
        <input type="hidden" id="edit-ativo-id">
        <div>
          <label class="text-xs font-semibold text-slate-600">Código Tag</label>
          <input type="text" id="edit-ativo-tag" required class="w-full p-2 border rounded-xl text-sm font-mono font-bold text-engex-700 outline-none">
        </div>
        <div>
          <label class="text-xs font-semibold text-slate-600">Descrição / Modelo</label>
          <input type="text" id="edit-ativo-nome" required class="w-full p-2 border rounded-xl text-sm outline-none">
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="text-xs font-semibold text-slate-600">Categoria</label>
            <select id="edit-ativo-categoria" class="w-full p-2 border rounded-xl text-sm outline-none">
              <option value="Notebook">Notebook</option>
              <option value="Smartphone / Celular">Smartphone / Celular</option>
              <option value="Monitor / TV">Monitor / TV</option>
              <option value="Tablet">Tablet</option>
              <option value="Periféricos">Periféricos</option>
              <option value="Equipamento de Campo">Equipamento de Campo</option>
              <option value="Outros">Outros</option>
            </select>
          </div>
          <div>
            <label class="text-xs font-semibold text-slate-600">Nº de Série (S/N)</label>
            <input type="text" id="edit-ativo-sn" class="w-full p-2 border rounded-xl text-sm outline-none">
          </div>
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="text-xs font-semibold text-slate-600">Unidade de Negócio</label>
            <select id="edit-ativo-un" class="w-full p-2 border rounded-xl text-sm outline-none"></select>
          </div>
          <div>
            <label class="text-xs font-semibold text-slate-600">Contrato</label>
            <select id="edit-ativo-contrato" class="w-full p-2 border rounded-xl text-sm outline-none"></select>
          </div>
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="text-xs font-semibold text-slate-600">Estado</label>
            <select id="edit-ativo-estado" class="w-full p-2 border rounded-xl text-sm outline-none">
              <option value="Novo">Novo</option>
              <option value="Ótimo">Ótimo Estado</option>
              <option value="Usado">Usado</option>
              <option value="Avariado">Avariado</option>
              <option value="Manutenção">Em Manutenção</option>
            </select>
          </div>
          <div>
            <label class="text-xs font-semibold text-slate-600">Valor R$</label>
            <input type="number" step="0.01" id="edit-ativo-valor" class="w-full p-2 border rounded-xl text-sm outline-none">
          </div>
        </div>
        <button type="submit" class="w-full bg-engex-600 text-white font-bold py-2.5 rounded-xl text-sm hover:bg-engex-700 transition">Salvar Alterações</button>
      </form>
    </div>
  </div>

  <!-- Modal Editar Colaborador -->
  <div id="modal-editar-colaborador" class="fixed inset-0 bg-slate-900/60 backdrop-blur-sm hidden items-center justify-center z-50 p-4">
    <div class="bg-white p-6 rounded-2xl max-w-lg w-full shadow-2xl space-y-4">
      <div class="flex justify-between items-center border-b pb-3">
        <h3 class="font-bold text-base text-slate-800">✏️ Editar Colaborador</h3>
        <button onclick="fecharModal('modal-editar-colaborador')" class="text-slate-400 font-bold">✕</button>
      </div>
      <form id="form-edit-colaborador" class="space-y-3">
        <input type="hidden" id="edit-colab-id">
        <div>
          <label class="text-xs font-semibold text-slate-600">Nome Completo</label>
          <input type="text" id="edit-colab-nome" required class="w-full p-2 border rounded-xl text-sm outline-none">
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="text-xs font-semibold text-slate-600">Cargo</label>
            <input type="text" id="edit-colab-cargo" required class="w-full p-2 border rounded-xl text-sm outline-none">
          </div>
          <div>
            <label class="text-xs font-semibold text-slate-600">Unidade de Negócio</label>
            <select id="edit-colab-un" class="w-full p-2 border rounded-xl text-sm outline-none"></select>
          </div>
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="text-xs font-semibold text-slate-600">CPF / Doc</label>
            <input type="text" id="edit-colab-doc" required class="w-full p-2 border rounded-xl text-sm outline-none">
          </div>
          <div>
            <label class="text-xs font-semibold text-slate-600">E-mail</label>
            <input type="email" id="edit-colab-email" class="w-full p-2 border rounded-xl text-sm outline-none">
          </div>
        </div>
        <button type="submit" class="w-full bg-emerald-600 text-white font-bold py-2.5 rounded-xl text-sm hover:bg-emerald-700 transition">Salvar Alterações</button>
      </form>
    </div>
  </div>

  <!-- Modal QR Code -->
  <div id="modal-qr" class="fixed inset-0 bg-slate-900/60 backdrop-blur-sm hidden items-center justify-center z-50 p-4">
    <div class="bg-white p-6 rounded-2xl max-w-sm w-full text-center space-y-4 shadow-2xl">
      <div class="flex justify-between items-center border-b pb-2">
        <h3 class="font-bold text-base text-slate-800" id="qr-modal-title">QR Code</h3>
        <button onclick="fecharModal('modal-qr')" class="text-slate-400 font-bold">✕</button>
      </div>
      <div class="flex justify-center p-4 bg-slate-50 rounded-xl border" id="qr-modal-img"></div>
      <p class="text-xs font-mono font-bold text-engex-700" id="qr-modal-tag"></p>
      <button onclick="fecharModal('modal-qr')" class="w-full bg-slate-800 text-white font-medium py-2 rounded-xl text-sm">Fechar</button>
    </div>
  </div>

  <script>
    /* ==========================================================================
       CONFIGURAÇÃO OFICIAL DO FIREBASE (ENGEX-PATRIMONIO)
       ========================================================================== */
    const firebaseConfig = {
      apiKey: "AIzaSyAeL0CbEomeeqyKcyG2wa21QFulvLEiLCM",
      authDomain: "engex-patrimonio.firebaseapp.com",
      databaseURL: "https://engex-patrimonio-default-rtdb.firebaseio.com",
      projectId: "engex-patrimonio",
      storageBucket: "engex-patrimonio.firebasestorage.app",
      messagingSenderId: "816666200008",
      appId: "1:816666200008:web:ea339ef7b7920ac30162fd",
      measurementId: "G-L0MHQMSKTK"
    };

    const DB_NAME = 'ENGEX_ERP_PATRIMONIO_RAM_DB';
    const DB_VERSION = 3;
    let dbInstance = null;
    let firebaseDB = null;

    let stateCache = {
      ativos: [],
      colaboradores: [],
      contratos: [],
      unidades: [],
      movimentacoes: []
    };

    let kitAtualItens = [];
    let paginaAtualAtivos = 1;
    let tamanhoPaginaAtivos = 25;
    let buscaAtivosQuery = '';
    let searchTimeout = null;

    function parseBRLFloat(val) {
      if (typeof val === 'number') return isNaN(val) ? 0 : val;
      if (!val) return 0;
      let clean = val.toString().replace(/[^\d,-]/g, '').replace(',', '.');
      return parseFloat(clean) || 0;
    }

    function formatBRL(val) {
      const num = parseBRLFloat(val);
      return new Intl.NumberFormat('pt-BR', { style: 'currency', currency: 'BRL' }).format(num);
    }

    function initIndexedDB() {
      return new Promise((resolve) => {
        const request = indexedDB.open(DB_NAME, DB_VERSION);
        request.onupgradeneeded = (e) => {
          const db = e.target.result;
          ['ativos', 'colaboradores', 'contratos', 'unidades', 'movimentacoes'].forEach(store => {
            if (!db.objectStoreNames.contains(store)) db.createObjectStore(store, { keyPath: 'id' });
          });
        };
        request.onsuccess = (e) => {
          dbInstance = e.target.result;
          resolve();
        };
      });
    }

    function initFirebase() {
      try {
        if (typeof firebase !== 'undefined') {
          firebase.initializeApp(firebaseConfig);
          firebaseDB = firebase.firestore();
          
          const dot = document.getElementById('db-status-dot');
          const text = document.getElementById('db-status-text');
          const sub = document.getElementById('db-status-sub');
          
          if (dot) dot.className = 'w-3 h-3 rounded-full bg-amber-500 animate-pulse';
          if (text) text.innerText = 'Firebase Nuvem Conectado (engex-patrimonio)';
          if (sub) sub.innerText = 'Sincronização em tempo real ativa no projeto engex-patrimonio';
        }
      } catch (e) {
        console.warn("Falha na conexão do Firebase. Alternando para IndexedDB Local:", e);
      }
    }

    async function hydrateRAMCache() {
      for (let storeName of Object.keys(stateCache)) {
        stateCache[storeName] = await fetchStoreFromDB(storeName);
      }
      document.getElementById('ram-usage').innerText = `RAM: ${stateCache.ativos.length} Ativos`;
    }

    function fetchStoreFromDB(storeName) {
      if (firebaseDB) {
        return firebaseDB.collection(storeName).get().then(snap => snap.docs.map(d => d.data())).catch(() => fetchFromIndexedDB(storeName));
      }
      return fetchFromIndexedDB(storeName);
    }

    function fetchFromIndexedDB(storeName) {
      return new Promise((resolve) => {
        const tx = dbInstance.transaction(storeName, 'readonly');
        const store = tx.objectStore(storeName);
        const req = store.getAll();
        req.onsuccess = () => resolve(req.result || []);
      });
    }

    async function persistItem(storeName, item) {
      stateCache[storeName] = stateCache[storeName].filter(i => i.id !== item.id);
      stateCache[storeName].push(item);

      if (firebaseDB) {
        try { await firebaseDB.collection(storeName).doc(item.id).set(item); } catch(e){}
      }
      return new Promise((resolve) => {
        const tx = dbInstance.transaction(storeName, 'readwrite');
        tx.objectStore(storeName).put(item);
        tx.oncomplete = () => resolve();
      });
    }

    async function removeItem(storeName, id) {
      stateCache[storeName] = stateCache[storeName].filter(i => i.id !== id);
      if (firebaseDB) {
        try { await firebaseDB.collection(storeName).doc(id).delete(); } catch(e){}
      }
      return new Promise((resolve) => {
        const tx = dbInstance.transaction(storeName, 'readwrite');
        tx.objectStore(storeName).delete(id);
        tx.oncomplete = () => resolve();
      });
    }

    function switchTab(tabId) {
      document.querySelectorAll('.tab-content').forEach(el => el.classList.add('hidden'));
      document.querySelectorAll('nav button').forEach(el => {
        el.classList.remove('bg-engex-600', 'text-white', 'shadow');
        el.classList.add('text-engex-200', 'hover:bg-slate-800');
      });

      document.getElementById(`tab-${tabId}`).classList.remove('hidden');
      const btnActive = document.getElementById(`btn-tab-${tabId}`);
      if (btnActive) {
        btnActive.classList.add('bg-engex-600', 'text-white', 'shadow');
        btnActive.classList.remove('text-engex-200', 'hover:bg-slate-800');
      }

      renderAll();
    }

    function renderAll() {
      renderKPIs();
      renderPainelFinanceiro();
      renderDropdowns();
      renderAtivosPaginados();
      renderColaboradoresData();
      renderContratosEUnidades();
      renderKitBuilderUI();
      renderHistoricoData();
      renderDashboardSummary();
    }

    function renderKPIs() {
      document.getElementById('kpi-total-ativos').innerText = stateCache.ativos.length;
      document.getElementById('kpi-ativos-uso').innerText = stateCache.ativos.filter(a => a.responsavelId).length;
      document.getElementById('kpi-ativos-estoque').innerText = stateCache.ativos.length - stateCache.ativos.filter(a => a.responsavelId).length;
      document.getElementById('kpi-total-contratos').innerText = stateCache.contratos.length;
    }

    function renderPainelFinanceiro() {
      let valTotal = 0;
      let valCustodia = 0;
      let valEstoque = 0;

      const mapUN = {};
      const mapCT = {};
      const mapCat = {};

      stateCache.ativos.forEach(a => {
        const val = parseBRLFloat(a.valor);
        valTotal += val;

        if (a.responsavelId) {
          valCustodia += val;
        } else {
          valEstoque += val;
        }

        const unNome = a.un || 'Sem UN Definida';
        if (!mapUN[unNome]) mapUN[unNome] = { val: 0, qtd: 0 };
        mapUN[unNome].val += val;
        mapUN[unNome].qtd += 1;

        const ctNome = a.contrato || 'Sem Contrato';
        if (!mapCT[ctNome]) mapCT[ctNome] = { val: 0, qtd: 0 };
        mapCT[ctNome].val += val;
        mapCT[ctNome].qtd += 1;

        const catNome = a.categoria || 'Outros';
        if (!mapCat[catNome]) mapCat[catNome] = { val: 0, qtd: 0 };
        mapCat[catNome].val += val;
        mapCat[catNome].qtd += 1;
      });

      const avgVal = stateCache.ativos.length > 0 ? (valTotal / stateCache.ativos.length) : 0;

      document.getElementById('fin-val-total').innerText = formatBRL(valTotal);
      document.getElementById('fin-val-custodia').innerText = formatBRL(valCustodia);
      document.getElementById('fin-val-estoque').innerText = formatBRL(valEstoque);
      document.getElementById('fin-val-medio').innerText = formatBRL(avgVal);

      const tbUN = document.getElementById('fin-tabela-un');
      tbUN.innerHTML = Object.keys(mapUN).length === 0 ? '<tr><td colspan="3" class="p-3 text-center text-slate-400">Sem dados.</td></tr>' : '';
      Object.entries(mapUN).sort((a,b) => b[1].val - a[1].val).forEach(([un, data]) => {
        tbUN.innerHTML += `
          <tr class="hover:bg-slate-50">
            <td class="p-3 font-medium text-slate-800">${un}</td>
            <td class="p-3 font-semibold text-slate-500">${data.qtd}</td>
            <td class="p-3 text-right font-bold text-engex-700">${formatBRL(data.val)}</td>
          </tr>
        `;
      });

      const tbCT = document.getElementById('fin-tabela-contrato');
      tbCT.innerHTML = Object.keys(mapCT).length === 0 ? '<tr><td colspan="3" class="p-3 text-center text-slate-400">Sem dados.</td></tr>' : '';
      Object.entries(mapCT).sort((a,b) => b[1].val - a[1].val).forEach(([ct, data]) => {
        tbCT.innerHTML += `
          <tr class="hover:bg-slate-50">
            <td class="p-3 font-medium text-slate-800">${ct}</td>
            <td class="p-3 font-semibold text-slate-500">${data.qtd}</td>
            <td class="p-3 text-right font-bold text-engex-700">${formatBRL(data.val)}</td>
          </tr>
        `;
      });

      const tbCat = document.getElementById('fin-tabela-categoria');
      tbCat.innerHTML = Object.keys(mapCat).length === 0 ? '<tr><td colspan="3" class="p-3 text-center text-slate-400">Sem dados.</td></tr>' : '';
      Object.entries(mapCat).sort((a,b) => b[1].val - a[1].val).forEach(([cat, data]) => {
        tbCat.innerHTML += `
          <tr class="hover:bg-slate-50">
            <td class="p-3 font-medium text-slate-800">${cat}</td>
            <td class="p-3 font-semibold text-slate-500">${data.qtd}</td>
            <td class="p-3 text-right font-bold text-engex-700">${formatBRL(data.val)}</td>
          </tr>
        `;
      });
    }

    function renderDropdowns() {
      const selects = ['ativo-un', 'colab-un', 'contrato-un', 'edit-ativo-un', 'edit-colab-un'];
      selects.forEach(id => {
        const el = document.getElementById(id);
        if (el) {
          const val = el.value;
          el.innerHTML = '<option value="">Selecione uma UN</option>';
          stateCache.unidades.forEach(u => el.innerHTML += `<option value="${u.nome}">${u.nome}</option>`);
          el.value = val;
        }
      });

      const selectsCT = ['ativo-contrato', 'edit-ativo-contrato'];
      selectsCT.forEach(id => {
        const el = document.getElementById(id);
        if (el) {
          const val = el.value;
          el.innerHTML = '<option value="">Selecione um Contrato</option>';
          stateCache.contratos.forEach(c => el.innerHTML += `<option value="${c.num}">${c.num} - ${c.nome}</option>`);
          el.value = val;
        }
      });
    }

    function renderDashboardSummary() {
      const ultimas = [...stateCache.movimentacoes].reverse().slice(0, 5);
      const containerEntregas = document.getElementById('dash-ultimas-entregas');
      containerEntregas.innerHTML = ultimas.length === 0 ? '<p class="text-xs text-slate-400 italic">Nenhuma entrega efetuada.</p>' : '';

      ultimas.forEach(m => {
        const qtdItens = m.itens ? m.itens.length : 1;
        containerEntregas.innerHTML += `
          <div class="flex justify-between items-center p-3 bg-slate-50 rounded-xl border border-slate-100">
            <div>
              <span class="font-mono font-bold text-engex-700 text-xs">${m.isKit ? `Kit (${qtdItens} itens)` : m.ativoTag}</span>
              <span class="text-xs font-semibold text-slate-700 block">${m.colabNome} (${m.colabCargo})</span>
            </div>
            <span class="text-[11px] text-slate-400 font-medium">${m.data}</span>
          </div>
        `;
      });

      const containerUN = document.getElementById('dash-unidades');
      containerUN.innerHTML = '';

      stateCache.unidades.forEach(u => {
        const qtd = stateCache.ativos.filter(a => a.un === u.nome).length;
        const pct = Math.round((qtd / (stateCache.ativos.length || 1)) * 100);
        containerUN.innerHTML += `
          <div>
            <div class="flex justify-between text-xs mb-1">
              <span class="font-medium text-slate-700">${u.nome}</span>
              <span class="text-slate-500 font-bold">${qtd} itens (${pct}%)</span>
            </div>
            <div class="w-full bg-slate-100 rounded-full h-2 overflow-hidden">
              <div class="bg-engex-600 h-2 rounded-full" style="width: ${pct}%"></div>
            </div>
          </div>
        `;
      });
    }

    function renderAtivosPaginados() {
      const termo = buscaAtivosQuery.toLowerCase();
      const filtrados = stateCache.ativos.filter(a => 
        a.tag.toLowerCase().includes(termo) ||
        a.nome.toLowerCase().includes(termo) ||
        (a.contrato && a.contrato.toLowerCase().includes(termo)) ||
        (a.un && a.un.toLowerCase().includes(termo))
      );

      document.getElementById('info-qtd-ativos').innerText = `${filtrados.length} ativos cadastrados`;

      const totalPaginas = Math.ceil(filtrados.length / tamanhoPaginaAtivos) || 1;
      paginaAtualAtivos = Math.max(1, Math.min(paginaAtualAtivos, totalPaginas));

      const inicio = (paginaAtualAtivos - 1) * tamanhoPaginaAtivos;
      const paginaItens = filtrados.slice(inicio, inicio + tamanhoPaginaAtivos);

      const tabela = document.getElementById('tabela-ativos');
      tabela.innerHTML = paginaItens.length === 0 ? `<tr><td colspan="5" class="p-6 text-center text-slate-400">Nenhum patrimônio encontrado.</td></tr>` : '';

      paginaItens.forEach(ativo => {
        const colabAtual = stateCache.colaboradores.find(c => c.id === ativo.responsavelId);
        
        const statusBadge = colabAtual 
          ? `<span class="bg-amber-100 text-amber-800 text-xs font-semibold px-2.5 py-1 rounded-full">Com: <b>${colabAtual.nome}</b></span>`
          : `<span class="bg-emerald-100 text-emerald-800 text-xs font-semibold px-2.5 py-1 rounded-full">Estoque (${ativo.estado})</span>`;

        const acaoDevolver = colabAtual 
          ? `<button onclick="devolverAtivo('${ativo.id}')" class="text-xs bg-rose-100 text-rose-700 font-semibold px-2 py-1 rounded-lg mr-1">Devolver</button>`
          : '';

        tabela.innerHTML += `
          <tr class="hover:bg-slate-50 transition">
            <td class="p-4 font-mono font-bold text-engex-700">
              ${ativo.tag}
              <button onclick="verQR('${ativo.id}')" class="ml-1 text-slate-400 hover:text-engex-600">🔍</button>
            </td>
            <td class="p-4 font-medium">${ativo.nome} <br><span class="text-xs text-slate-400">${ativo.categoria} • ${formatBRL(ativo.valor)}</span></td>
            <td class="p-4 text-xs"><b>CT:</b> ${ativo.contrato || 'N/A'}<br><span class="text-slate-500"><b>UN:</b> ${ativo.un || 'N/A'}</span></td>
            <td class="p-4">${statusBadge}</td>
            <td class="p-4 text-center">
              ${acaoDevolver}
              <button onclick="abrirEdicaoAtivo('${ativo.id}')" class="p-1 text-slate-500 hover:text-engex-600 font-bold" title="Editar">✏️</button>
              <button onclick="excluirAtivo('${ativo.id}')" class="p-1 text-slate-500 hover:text-rose-600 font-bold" title="Excluir">🗑️</button>
            </td>
          </tr>
        `;
      });

      document.getElementById('pag-info-ativos').innerText = `Página ${paginaAtualAtivos} de ${totalPaginas}`;
      document.getElementById('btn-prev-ativo').disabled = (paginaAtualAtivos === 1);
      document.getElementById('btn-next-ativo').disabled = (paginaAtualAtivos === totalPaginas);
    }

    function renderColaboradoresData() {
      const termo = document.getElementById('busca-colab').value.toLowerCase();
      const tabela = document.getElementById('tabela-colaboradores');
      tabela.innerHTML = '';

      const filtrados = stateCache.colaboradores.filter(c => c.nome.toLowerCase().includes(termo) || c.cargo.toLowerCase().includes(termo));

      filtrados.forEach(c => {
        const itensPosse = stateCache.ativos.filter(a => a.responsavelId === c.id);
        const listaItens = itensPosse.length > 0
          ? itensPosse.map(i => `<span class="inline-block bg-slate-100 border text-engex-700 text-xs px-2 py-0.5 rounded font-mono font-bold mr-1 mb-1">${i.tag}</span>`).join('')
          : `<span class="text-xs text-slate-400">Sem itens</span>`;

        tabela.innerHTML += `
          <tr class="hover:bg-slate-50 transition">
            <td class="p-4 font-semibold">${c.nome} <br><span class="text-xs text-slate-400">${c.email || ''}</span></td>
            <td class="p-4 font-medium">${c.cargo} <br><span class="text-xs text-slate-500">UN: ${c.un || 'N/A'}</span></td>
            <td class="p-4 font-mono text-xs">${c.doc}</td>
            <td class="p-4">${listaItens}</td>
            <td class="p-4 text-center">
              <button onclick="abrirEdicaoColaborador('${c.id}')" class="p-1 text-slate-500 hover:text-engex-600 font-bold" title="Editar">✏️</button>
              <button onclick="excluirColaborador('${c.id}')" class="p-1 text-slate-500 hover:text-rose-600 font-bold" title="Excluir">🗑️</button>
            </td>
          </tr>
        `;
      });
    }

    function renderContratosEUnidades() {
      const tabelaUN = document.getElementById('tabela-un');
      tabelaUN.innerHTML = stateCache.unidades.length === 0 ? `<tr><td colspan="2" class="p-4 text-center text-slate-400">Nenhuma UN cadastrada.</td></tr>` : '';
      stateCache.unidades.forEach(u => {
        tabelaUN.innerHTML += `
          <tr>
            <td class="p-3 font-semibold text-slate-700">${u.nome}</td>
            <td class="p-3 text-center">
              <button onclick="excluirUN('${u.id}')" class="p-1 text-slate-500 hover:text-rose-600 font-bold">🗑️</button>
            </td>
          </tr>
        `;
      });

      const tabelaC = document.getElementById('tabela-contratos');
      tabelaC.innerHTML = stateCache.contratos.length === 0 ? `<tr><td colspan="4" class="p-4 text-center text-slate-400">Nenhum contrato cadastrado.</td></tr>` : '';
      stateCache.contratos.forEach(c => {
        tabelaC.innerHTML += `
          <tr>
            <td class="p-3 font-mono font-bold text-engex-700">${c.num}</td>
            <td class="p-3 font-medium">${c.nome}</td>
            <td class="p-3 text-xs text-slate-500">${c.un}</td>
            <td class="p-3 text-center">
              <button onclick="excluirContrato('${c.id}')" class="p-1 text-slate-500 hover:text-rose-600 font-bold">🗑️</button>
            </td>
          </tr>
        `;
      });
    }

    function renderKitBuilderUI() {
      const selectAtivo = document.getElementById('entrega-ativo-select');
      const selectColab = document.getElementById('entrega-colab-select');

      selectAtivo.innerHTML = '<option value="">Selecione um Ativo em Estoque</option>';
      selectColab.innerHTML = '<option value="">Selecione o Colaborador Recebedor</option>';

      const disponiveis = stateCache.ativos.filter(a => !a.responsavelId && !kitAtualItens.some(k => k.id === a.id));

      disponiveis.forEach(a => {
        selectAtivo.innerHTML += `<option value="${a.id}">${a.tag} - ${a.nome} (${formatBRL(a.valor)})</option>`;
      });

      stateCache.colaboradores.forEach(c => {
        selectColab.innerHTML += `<option value="${c.id}">${c.nome} - ${c.cargo} (${c.un || 'Sem UN'})</option>`;
      });

      const tabelaKit = document.getElementById('tabela-kit-itens');
      document.getElementById('badge-kit-count').innerText = `${kitAtualItens.length} Itens`;

      if (kitAtualItens.length === 0) {
        tabelaKit.innerHTML = `<tr><td colspan="5" class="p-6 text-center text-slate-400 italic">Nenhum equipamento adicionado ao Kit.</td></tr>`;
        return;
      }

      tabelaKit.innerHTML = '';
      kitAtualItens.forEach((item, index) => {
        tabelaKit.innerHTML += `
          <tr class="hover:bg-slate-50 transition">
            <td class="p-3 font-mono font-bold text-engex-700">${item.tag}</td>
            <td class="p-3 font-medium text-slate-800">${item.nome} <br><span class="text-xs font-bold text-engex-600">${formatBRL(item.valor)}</span></td>
            <td class="p-3 font-mono text-xs text-slate-500">${item.sn || 'N/A'}</td>
            <td class="p-3 text-xs"><b>CT:</b> ${item.contrato || 'N/A'}<br><b>UN:</b> ${item.un || 'N/A'}</td>
            <td class="p-3 text-center">
              <button onclick="removerDoKit(${index})" class="text-xs text-rose-600 font-bold">Remover</button>
            </td>
          </tr>
        `;
      });
    }

    function renderHistoricoData() {
      const tabela = document.getElementById('tabela-historico');
      tabela.innerHTML = stateCache.movimentacoes.length === 0 ? `<tr><td colspan="6" class="p-6 text-center text-slate-400">Sem histórico.</td></tr>` : '';

      [...stateCache.movimentacoes].reverse().forEach(m => {
        const itensResumo = m.isKit 
          ? m.itens.map(i => `<span class="inline-block bg-slate-100 border text-engex-700 text-xs px-2 py-0.5 rounded font-mono font-bold mr-1 mb-1">${i.tag}</span>`).join('')
          : `<span class="font-mono font-bold text-engex-700">${m.ativoTag}</span>`;

        const tipoBadge = m.tipo === 'ENTREGA'
          ? `<span class="bg-emerald-100 text-emerald-800 text-xs font-bold px-2 py-0.5 rounded-full">${m.isKit ? 'KIT' : 'ENTREGA'}</span>`
          : `<span class="bg-slate-100 text-slate-700 text-xs font-bold px-2 py-0.5 rounded-full">DEVOLUÇÃO</span>`;

        tabela.innerHTML += `
          <tr class="hover:bg-slate-50 transition">
            <td class="p-4 text-xs font-medium text-slate-500">${m.data}</td>
            <td class="p-4">${itensResumo}</td>
            <td class="p-4 font-medium">${m.colabNome} <br><span class="text-xs text-slate-400">${m.colabCargo}</span></td>
            <td class="p-4 text-xs"><b>UN:</b> ${m.un || 'N/A'}</td>
            <td class="p-4">${tipoBadge}</td>
            <td class="p-4 text-center">
              ${m.tipo === 'ENTREGA' ? `<button onclick="imprimirTermoKitPDF('${m.id}')" class="bg-engex-50 text-engex-700 text-xs font-bold px-2 py-1 rounded border border-engex-200">🖨️ PDF</button>` : '-'}
              <button onclick="excluirMovimentacao('${m.id}')" class="p-1 text-slate-400 hover:text-rose-600 font-bold ml-1" title="Excluir">🗑️</button>
            </td>
          </tr>
        `;
      });
    }

    function abrirEdicaoAtivo(id) {
      renderDropdowns();
      const a = stateCache.ativos.find(x => x.id === id);
      if (!a) return;

      document.getElementById('edit-ativo-id').value = a.id;
      document.getElementById('edit-ativo-tag').value = a.tag;
      document.getElementById('edit-ativo-nome').value = a.nome;
      document.getElementById('edit-ativo-categoria').value = a.categoria;
      document.getElementById('edit-ativo-sn').value = a.sn || '';
      document.getElementById('edit-ativo-un').value = a.un || '';
      document.getElementById('edit-ativo-contrato').value = a.contrato || '';
      document.getElementById('edit-ativo-estado').value = a.estado;
      document.getElementById('edit-ativo-valor').value = a.valor || '';

      abrirModal('modal-editar-ativo');
    }

    document.getElementById('form-edit-ativo').addEventListener('submit', async (e) => {
      e.preventDefault();
      const id = document.getElementById('edit-ativo-id').value;
      const a = stateCache.ativos.find(x => x.id === id);

      if (a) {
        a.tag = document.getElementById('edit-ativo-tag').value.trim().toUpperCase();
        a.nome = document.getElementById('edit-ativo-nome').value.trim();
        a.categoria = document.getElementById('edit-ativo-categoria').value;
        a.sn = document.getElementById('edit-ativo-sn').value.trim();
        a.un = document.getElementById('edit-ativo-un').value;
        a.contrato = document.getElementById('edit-ativo-contrato').value;
        a.estado = document.getElementById('edit-ativo-estado').value;
        a.valor = document.getElementById('edit-ativo-valor').value;

        await persistItem('ativos', a);
        fecharModal('modal-editar-ativo');
        renderAll();
      }
    });

    function abrirEdicaoColaborador(id) {
      renderDropdowns();
      const c = stateCache.colaboradores.find(x => x.id === id);
      if (!c) return;

      document.getElementById('edit-colab-id').value = c.id;
      document.getElementById('edit-colab-nome').value = c.nome;
      document.getElementById('edit-colab-cargo').value = c.cargo;
      document.getElementById('edit-colab-un').value = c.un || '';
      document.getElementById('edit-colab-doc').value = c.doc;
      document.getElementById('edit-colab-email').value = c.email || '';

      abrirModal('modal-editar-colaborador');
    }

    document.getElementById('form-edit-colaborador').addEventListener('submit', async (e) => {
      e.preventDefault();
      const id = document.getElementById('edit-colab-id').value;
      const c = stateCache.colaboradores.find(x => x.id === id);

      if (c) {
        c.nome = document.getElementById('edit-colab-nome').value.trim();
        c.cargo = document.getElementById('edit-colab-cargo').value.trim();
        c.un = document.getElementById('edit-colab-un').value;
        c.doc = document.getElementById('edit-colab-doc').value.trim();
        c.email = document.getElementById('edit-colab-email').value.trim();

        await persistItem('colaboradores', c);
        fecharModal('modal-editar-colaborador');
        renderAll();
      }
    });

    async function excluirAtivo(id) {
      if (confirm('Deseja realmente excluir este patrimônio?')) {
        kitAtualItens = kitAtualItens.filter(k => k.id !== id);
        await removeItem('ativos', id);
        renderAll();
      }
    }

    async function excluirMovimentacao(id) {
      if (confirm('Deseja realmente remover este registro do histórico?')) {
        await removeItem('movimentacoes', id);
        renderAll();
      }
    }

    function abrirModal(id) {
      document.getElementById(id).classList.remove('hidden');
      document.getElementById(id).classList.add('flex');
    }

    function fecharModal(id) {
      document.getElementById(id).classList.add('hidden');
      document.getElementById(id).classList.remove('flex');
    }

    function downloadCSVTemplate(tipo) {
      let csv = '';
      let filename = '';

      if (tipo === 'ativos') {
        csv = "Tag;Nome;Categoria;SN;UN;Contrato;Estado;Valor\nENG-NB-001;Notebook Dell i7;Notebook;SN12345;UN - Infraestrutura;CT-2026/089;Novo;4500.00\nENG-CEL-002;Smartphone Samsung;Smartphone / Celular;;UN - Edificacoes;;Otimo;1200.00";
        filename = "modelo_importacao_patrimonios.csv";
      } else {
        csv = "Nome;Cargo;UN;CPF;Email\nRoberto Santos;Engenheiro Residente;UN - Infraestrutura;123.456.789-00;roberto@engex.com.br\nAna Paula;Analista de TI;UN - Tecnologia;987.654.321-11;ana@engex.com.br";
        filename = "modelo_importacao_colaboradores.csv";
      }

      const blob = new Blob(["\ufeff" + csv], { type: 'text/csv;charset=utf-8;' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = filename;
      a.click();
    }

    function processarImportacaoCSV() {
      const fileInput = document.getElementById('arquivo-csv-input');
      const tipo = document.getElementById('csv-tipo-importacao').value;

      if (!fileInput.files || !fileInput.files[0]) {
        return alert('Por favor, selecione um arquivo .CSV.');
      }

      const file = fileInput.files[0];
      const reader = new FileReader();

      reader.onload = async function(e) {
        const text = e.target.result;
        const linhas = text.split(/\r\n|\n/);
        if (linhas.length <= 1) return alert('Arquivo CSV está vazio.');

        let importadosCount = 0;
        const delimitador = text.includes(';') ? ';' : ',';

        for (let i = 1; i < linhas.length; i++) {
          const linha = linhas[i].trim();
          if (!linha) continue;

          const colunas = linha.split(delimitador).map(c => c.replace(/^"|"$/g, '').trim());

          if (tipo === 'ativos' && colunas.length >= 2) {
            const novoAtivo = {
              id: 'A-' + Date.now() + '-' + i,
              tag: colunas[0].toUpperCase(),
              nome: colunas[1],
              categoria: colunas[2] || 'Outros',
              sn: colunas[3] || '',
              un: colunas[4] || '',
              contrato: colunas[5] || '',
              estado: colunas[6] || 'Usado',
              valor: colunas[7] || '',
              responsavelId: null
            };
            await persistItem('ativos', novoAtivo);
            importadosCount++;
          } else if (tipo === 'colaboradores' && colunas.length >= 2) {
            const novoColab = {
              id: 'C-' + Date.now() + '-' + i,
              nome: colunas[0],
              cargo: colunas[1] || 'Colaborador',
              un: colunas[2] || '',
              doc: colunas[3] || '',
              email: colunas[4] || ''
            };
            await persistItem('colaboradores', novoColab);
            importadosCount++;
          }
        }

        alert(`Sucesso! ${importadosCount} registros importados.`);
        fileInput.value = '';
        renderAll();
      };

      reader.readAsText(file, 'UTF-8');
    }

    document.getElementById('form-ativo').addEventListener('submit', async (e) => {
      e.preventDefault();
      await persistItem('ativos', {
        id: 'A-' + Date.now(),
        tag: document.getElementById('ativo-tag').value.trim().toUpperCase(),
        nome: document.getElementById('ativo-nome').value.trim(),
        categoria: document.getElementById('ativo-categoria').value,
        sn: document.getElementById('ativo-sn').value.trim(),
        un: document.getElementById('ativo-un').value,
        contrato: document.getElementById('ativo-contrato').value,
        estado: document.getElementById('ativo-estado').value,
        valor: document.getElementById('ativo-valor').value,
        responsavelId: null
      });
      e.target.reset();
      renderAll();
    });

    document.getElementById('form-colaborador').addEventListener('submit', async (e) => {
      e.preventDefault();
      await persistItem('colaboradores', {
        id: 'C-' + Date.now(),
        nome: document.getElementById('colab-nome').value.trim(),
        cargo: document.getElementById('colab-cargo').value.trim(),
        un: document.getElementById('colab-un').value,
        doc: document.getElementById('colab-doc').value.trim(),
        email: document.getElementById('colab-email').value.trim()
      });
      e.target.reset();
      renderAll();
    });

    document.getElementById('form-un').addEventListener('submit', async (e) => {
      e.preventDefault();
      await persistItem('unidades', {
        id: 'UN-' + Date.now(),
        nome: document.getElementById('un-nome').value.trim()
      });
      e.target.reset();
      renderAll();
    });

    document.getElementById('form-contrato').addEventListener('submit', async (e) => {
      e.preventDefault();
      await persistItem('contratos', {
        id: 'CT-' + Date.now(),
        num: document.getElementById('contrato-num').value.trim(),
        nome: document.getElementById('contrato-nome').value.trim(),
        un: document.getElementById('contrato-un').value
      });
      e.target.reset();
      renderAll();
    });

    function adicionarAoKit() {
      const id = document.getElementById('entrega-ativo-select').value;
      if (!id) return alert('Selecione um patrimônio.');

      const item = stateCache.ativos.find(a => a.id === id);
      if (item) {
        kitAtualItens.push(item);
        renderKitBuilderUI();
      }
    }

    function removerDoKit(index) {
      kitAtualItens.splice(index, 1);
      renderKitBuilderUI();
    }

    function limparKitAtual() {
      kitAtualItens = [];
      renderKitBuilderUI();
    }

    async function confirmarEntregaKit() {
      if (kitAtualItens.length === 0) return alert('Adicione patrimônios ao Kit.');
      const colabId = document.getElementById('entrega-colab-select').value;
      if (!colabId) return alert('Selecione o funcionário.');

      const colab = stateCache.colaboradores.find(c => c.id === colabId);
      if (!colab) return;

      for (let item of kitAtualItens) {
        item.responsavelId = colab.id;
        await persistItem('ativos', item);
      }

      const movimentacao = {
        id: 'M-' + Date.now(),
        tipo: 'ENTREGA',
        isKit: true,
        data: new Date().toLocaleDateString('pt-BR') + ' ' + new Date().toLocaleTimeString('pt-BR', {hour:'2-digit', minute:'2-digit'}),
        colabId: colab.id,
        colabNome: colab.nome,
        colabCargo: colab.cargo,
        colabDoc: colab.doc,
        un: colab.un,
        acessorios: document.getElementById('entrega-acessorios').value.trim(),
        obs: document.getElementById('entrega-obs').value.trim(),
        itens: kitAtualItens.map(i => ({
          tag: i.tag,
          nome: i.nome,
          sn: i.sn,
          categoria: i.categoria,
          contrato: i.contrato,
          un: i.un,
          valor: i.valor
        }))
      };

      await persistItem('movimentacoes', movimentacao);
      const mId = movimentacao.id;
      kitAtualItens = [];
      document.getElementById('entrega-acessorios').value = '';
      document.getElementById('entrega-obs').value = '';

      renderAll();
      imprimirTermoKitPDF(mId);
    }

    async function devolverAtivo(ativoId) {
      const ativo = stateCache.ativos.find(a => a.id === ativoId);
      if (ativo && confirm(`Confirmar a devolução do ativo ${ativo.tag}?`)) {
        const colab = stateCache.colaboradores.find(c => c.id === ativo.responsavelId);
        
        const movimentacao = {
          id: 'M-' + Date.now(),
          tipo: 'DEVOLUÇÃO',
          isKit: false,
          data: new Date().toLocaleDateString('pt-BR') + ' ' + new Date().toLocaleTimeString('pt-BR', {hour:'2-digit', minute:'2-digit'}),
          ativoTag: ativo.tag,
          ativoNome: ativo.nome,
          colabNome: colab ? colab.nome : 'N/A',
          colabCargo: colab ? colab.cargo : 'N/A',
          un: ativo.un || (colab ? colab.un : '')
        };

        ativo.responsavelId = null;
        await persistItem('ativos', ativo);
        await persistItem('movimentacoes', movimentacao);
        renderAll();
      }
    }

    async function excluirUN(id) { await removeItem('unidades', id); renderAll(); }
    async function excluirContrato(id) { await removeItem('contratos', id); renderAll(); }
    async function excluirColaborador(id) { await removeItem('colaboradores', id); renderAll(); }

    function verQR(id) {
      const a = stateCache.ativos.find(x => x.id === id);
      if (!a) return;

      document.getElementById('qr-modal-title').innerText = a.nome;
      document.getElementById('qr-modal-tag').innerText = `TAG ENGEX: ${a.tag}`;
      document.getElementById('qr-modal-img').innerHTML = `<img src="https://api.qrserver.com/v1/create-qr-code/?size=160x160&data=${encodeURIComponent(a.tag)}">`;
      abrirModal('modal-qr');
    }

    function imprimirTermoKitPDF(movimentacaoId) {
      const m = stateCache.movimentacoes.find(x => x.id === movimentacaoId);
      if (!m) return;

      const listaItens = m.itens || [{ tag: m.ativoTag, nome: m.ativoNome, sn: m.ativoSN, contrato: m.contrato, un: m.un, valor: m.valor }];

      const linhasTabelaHTML = listaItens.map(i => `
        <tr>
          <td style="padding: 8px; border-bottom: 1px solid #e2e8f0; font-family: monospace; font-weight: bold; color: #2b7a8d;">${i.tag}</td>
          <td style="padding: 8px; border-bottom: 1px solid #e2e8f0;">${i.nome} <br><span style="font-size: 10px; color: #64748b;">${i.categoria || ''}</span></td>
          <td style="padding: 8px; border-bottom: 1px solid #e2e8f0; font-family: monospace;">${i.sn || 'Não informado'}</td>
          <td style="padding: 8px; border-bottom: 1px solid #e2e8f0; font-size: 11px;">${i.contrato || 'N/A'} / ${i.un || 'N/A'}</td>
        </tr>
      `).join('');

      const win = window.open('', '', 'width=850,height=800');
      win.document.write(`
        <!DOCTYPE html>
        <html>
        <head>
          <title>Termo ENGEX - ${m.id}</title>
          <style>
            body { font-family: Arial, sans-serif; padding: 35px; color: #1e293b; line-height: 1.5; font-size: 12px; }
            .header { display: flex; justify-content: space-between; align-items: center; border-bottom: 3px solid #2b7a8d; padding-bottom: 12px; margin-bottom: 20px; }
            .company { font-size: 22px; font-weight: 900; color: #2b7a8d; letter-spacing: 2px; }
            .section { border: 1px solid #cbd5e1; padding: 14px; border-radius: 8px; margin-bottom: 15px; background-color: #f8fafc; }
            .grid { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
            .title { font-weight: bold; color: #2b7a8d; text-transform: uppercase; font-size: 11px; margin-bottom: 6px; border-bottom: 1px solid #e2e8f0; }
            table { width: 100%; border-collapse: collapse; margin-top: 5px; }
            th { text-align: left; background-color: #f1f5f9; padding: 8px; font-size: 10px; text-transform: uppercase; color: #475569; }
            .footer { margin-top: 50px; display: flex; justify-content: space-between; }
            .line { border-top: 1.5px solid #0f172a; width: 42%; text-align: center; padding-top: 6px; font-weight: bold; }
          </style>
        </head>
        <body>
          <div class="header">
            <div>
              <div class="company">ENGEX</div>
              <div style="font-size:10px; color:#64748b;">Gestão de Ativos & Termos por Kit</div>
            </div>
            <div style="text-align:right;">
              <h2 style="margin:0; font-size:15px; text-transform: uppercase;">TERMO DE CUSTÓDIA DE KIT</h2>
              <span style="font-size:11px; color:#64748b;">Emissão: ${m.data}</span>
            </div>
          </div>

          <div class="section">
            <div class="title">1. Responsável / Recebedor do Kit</div>
            <div class="grid">
              <p><b>Nome Completo:</b> ${m.colabNome}</p>
              <p><b>Cargo:</b> ${m.colabCargo}</p>
              <p><b>CPF / Matrícula:</b> ${m.colabDoc}</p>
              <p><b>Unidade de Negócio (UN):</b> ${m.un || 'N/A'}</p>
            </div>
          </div>

          <div class="section">
            <div class="title">2. Lista de Patrimônios Integrantes do Kit (${listaItens.length} itens)</div>
            <table>
              <thead>
                <tr>
                  <th>Código Tag</th>
                  <th>Equipamento / Descrição</th>
                  <th>Nº de Série</th>
                  <th>Contrato / UN</th>
                </tr>
              </thead>
              <tbody>
                ${linhasTabelaHTML}
              </tbody>
            </table>
            ${m.acessorios ? `<p style="margin-top:10px;"><b>Acessórios:</b> ${m.acessorios}</p>` : ''}
            ${m.obs ? `<p style="margin-top:4px;"><b>Observações:</b> ${m.obs}</p>` : ''}
          </div>

          <p style="text-align:justify; font-size:11px; margin-top:15px; color: #334155;">
            Declaramos que o <b>Kit de Equipamentos</b> acima discriminado foi entregue em perfeitas condições de uso e funcionamento ao colaborador qualificado. 
            O colaborador compromete-se a zelar pelo bom uso, conservação e integridade de todos os itens da <b>ENGEX</b>.
          </p>

          <div class="footer">
            <div class="line">${m.colabNome}<br><span style="font-size:10px; font-weight:normal;">Assinatura do Colaborador</span></div>
            <div class="line">ENGEX Engenharia<br><span style="font-size:10px; font-weight:normal;">Gestão de Patrimônio</span></div>
          </div>
        </body>
        </html>
      `);
      win.document.close();
      win.print();
    }

    async function exportarBackupJSON() {
      const a = document.createElement('a');
      a.href = "data:text/json;charset=utf-8," + encodeURIComponent(JSON.stringify(stateCache, null, 2));
      a.download = `backup_ENGEX_Kit_${new Date().toISOString().slice(0,10)}.json`;
      a.click();
    }

    async function exportarCSV() {
      let csv = "Codigo ENGEX;Nome Ativo;Categoria;Numero Serie;UN;Contrato;Estado;Valor R$;Responsavel\n";
      stateCache.ativos.forEach(a => {
        const c = stateCache.colaboradores.find(col => col.id === a.responsavelId);
        csv += `"${a.tag}";"${a.nome}";"${a.categoria}";"${a.sn||''}";"${a.un||''}";"${a.contrato||''}";"${a.estado||''}";"${a.valor||''}";"${c ? c.nome : 'Em Estoque'}"\n`;
      });
      const blob = new Blob(["\ufeff" + csv], { type: 'text/csv;charset=utf-8;' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = `ENGEX_inventario_${new Date().toISOString().slice(0,10)}.csv`;
      a.click();
    }

    function debounceSearchAtivos() {
      clearTimeout(searchTimeout);
      searchTimeout = setTimeout(() => {
        buscaAtivosQuery = document.getElementById('busca-ativo').value;
        paginaAtualAtivos = 1;
        renderAtivosPaginados();
      }, 150);
    }

    function mudarPaginaAtivos(d) { paginaAtualAtivos += d; renderAtivosPaginados(); }
    function alterarTamanhoPaginaAtivos(v) { tamanhoPaginaAtivos = parseInt(v); paginaAtualAtivos = 1; renderAtivosPaginados(); }

    window.addEventListener('DOMContentLoaded', async () => {
      await initIndexedDB();
      initFirebase();
      await hydrateRAMCache();
      switchTab('dashboard');
    });
  </script>
</body>
</html>
