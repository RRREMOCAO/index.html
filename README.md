# index.html
Tabela de recolhimento 
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Tabela de Recolhimentos — Cotação por CEP</title>
  <style>
    :root {
      --bg: #0f172a;
      --card: #1e293b;
      --card-2: #0b1220;
      --text: #f8fafc;
      --muted: #94a3b8;
      --line: #334155;
      --accent: #38bdf8;
      --accent-2: #22c55e;
      --warn: #f59e0b;
      --danger: #ef4444;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif;
      background: linear-gradient(180deg, #0b1120 0%, #0f172a 100%);
      color: var(--text);
      min-height: 100vh;
      padding: 16px;
    }
    .wrap { max-width: 980px; margin: 0 auto; }
    header {
      background: var(--card);
      border: 1px solid var(--line);
      border-radius: 14px;
      padding: 16px 18px;
      margin-bottom: 14px;
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      align-items: center;
      justify-content: space-between;
    }
    header h1 { margin: 0; font-size: 1.25rem; }
    header p { margin: 4px 0 0; color: var(--muted); font-size: 0.9rem; }
    .base-switch {
      display: flex;
      gap: 6px;
      flex-wrap: wrap;
      align-items: center;
    }
    .base-btn {
      border: 1px solid var(--line);
      background: var(--card-2);
      color: var(--text);
      padding: 7px 12px;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 600;
      cursor: pointer;
    }
    .base-btn.active {
      background: var(--accent);
      color: #062033;
      border-color: var(--accent);
    }
    .tabs {
      display: flex;
      gap: 8px;
      margin-bottom: 14px;
      flex-wrap: wrap;
    }
    .tab-btn {
      border: 1px solid var(--line);
      background: var(--card);
      color: var(--muted);
      padding: 10px 14px;
      border-radius: 10px;
      font-weight: 600;
      cursor: pointer;
    }
    .tab-btn.active {
      color: var(--text);
      border-color: var(--accent);
      background: #16253a;
    }
    .panel { display: none; }
    .panel.active { display: block; }
    .card {
      background: var(--card);
      border: 1px solid var(--line);
      border-radius: 14px;
      padding: 16px;
      margin-bottom: 14px;
    }
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 12px;
    }
    label { display: block; font-size: 0.82rem; color: var(--muted); margin-bottom: 5px; }
    input, select, textarea {
      width: 100%;
      background: var(--card-2);
      color: var(--text);
      border: 1px solid var(--line);
      border-radius: 10px;
      padding: 10px 12px;
      font-size: 0.95rem;
    }
    button.primary {
      background: var(--accent);
      color: #062033;
      border: 0;
      border-radius: 10px;
      padding: 11px 16px;
      font-weight: 700;
      cursor: pointer;
      font-size: 0.95rem;
    }
    button.secondary {
      background: var(--card-2);
      color: var(--text);
      border: 1px solid var(--line);
      border-radius: 10px;
      padding: 10px 14px;
      font-weight: 600;
      cursor: pointer;
    }
    button.success {
      background: var(--accent-2);
      color: #052e16;
      border: 0;
      border-radius: 10px;
      padding: 10px 14px;
      font-weight: 700;
      cursor: pointer;
    }
    .row { display: flex; gap: 10px; flex-wrap: wrap; align-items: center; }
    .mt-2 { margin-top: 10px; }
    .mt-3 { margin-top: 14px; }
    .hidden { display: none !important; }
    .badge {
      display: inline-block;
      padding: 3px 9px;
      border-radius: 999px;
      font-size: 0.78rem;
      font-weight: 700;
      background: #172554;
      color: #93c5fd;
    }
    .result-box {
      border: 1px solid var(--accent);
      background: #0d1d33;
      border-radius: 12px;
      padding: 14px;
    }
    .price { font-size: 1.8rem; font-weight: 800; color: #4ade80; }
    .muted { color: var(--muted); font-size: 0.88rem; }
    .status { margin-top: 8px; font-size: 0.88rem; color: var(--warn); }
    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.88rem;
      margin-top: 10px;
    }
    th, td {
      border-bottom: 1px solid var(--line);
      padding: 8px 6px;
      text-align: left;
    }
    .table-ref { display: none; }
    footer {
      text-align: center;
      color: var(--muted);
      font-size: 0.82rem;
      margin: 18px 0 6px;
    }
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div>
        <h1>Tabela de Recolhimentos</h1>
        <p>Base ativa: <strong id="labelBaseAtiva">Norte</strong> • Regras de rota tradicional e cotação rápida</p>
      </div>
      <div class="base-switch" aria-label="Selecionar base de origem">
        <button type="button" class="base-btn active" data-base="norte">Norte</button>
        <button type="button" class="base-btn" data-base="leste">Leste</button>
        <button type="button" class="base-btn" data-base="sul">Sul</button>
      </div>
    </header>

    <div class="tabs">
      <button type="button" class="tab-btn active" data-tab="cep">Cotação por CEP</button>
      <button type="button" class="tab-btn" data-tab="regiao">Região / Município</button>
      <button type="button" class="tab-btn" data-tab="gestao">Área de Gestão</button>
    </div>

    <section id="tab-cep" class="panel active">
      <div class="card">
        <div class="grid">
          <div>
            <label for="inputCep">CEP de destino (8 dígitos)</label>
            <input id="inputCep" type="text" inputmode="numeric" maxlength="9" placeholder="Ex.: 02011-000" />
          </div>
          <div style="display:flex;align-items:flex-end;gap:8px;">
            <button type="button" id="btnBuscarCep" class="secondary hidden">Buscar</button>
            <button type="button" id="btnBuscarCalcular" class="primary" style="width:100%;">Buscar e Calcular Valor</button>
          </div>
        </div>
        <div id="statusCep" class="status"></div>
      </div>

      <div id="cardResultadoCep" class="card hidden">
        <div class="result-box">
          <div class="row" style="justify-content:space-between;">
            <div>
              <div id="resDestino" style="font-weight:700;font-size:1.05rem;">—</div>
              <div id="resRota" class="muted">Rota tradicional: —</div>
            </div>
            <span id="resFonte" class="badge">Base</span>
          </div>
          <div class="row mt-2" style="justify-content:space-between;align-items:baseline;">
            <div>
              <div class="muted">Distância estimada (ida)</div>
              <div id="resKm" style="font-weight:700;font-size:1.15rem;">—</div>
            </div>
            <div style="text-align:right;">
              <div class="muted">Valor da cotação</div>
              <div id="resValor" class="price">R$ 0,00</div>
            </div>
          </div>
          <div class="row mt-3">
            <button type="button" id="btnCopiarZap" class="success">Copiar cotação WhatsApp</button>
            <button type="button" id="btnRecalcularOsrm" class="secondary">Recalcular rota (OSRM)</button>
          </div>
        </div>
      </div>

      <div id="cardManual" class="card hidden">
        <h3 style="margin-top:0;">Preenchimento manual (fallback)</h3>
        <div class="grid">
          <div>
            <label for="manualMunicipio">Município / Bairro</label>
            <input id="manualMunicipio" type="text" placeholder="Ex.: Guarulhos — Centro" />
          </div>
          <div>
            <label for="manualKm">Distância de ida (km)</label>
            <input id="manualKm" type="number" step="0.1" min="0" placeholder="Ex.: 24.5" />
          </div>
        </div>
        <div class="mt-2">
          <button type="button" id="btnCalcularManual" class="primary">Calcular manualmente</button>
        </div>
      </div>
    </section>

    <section id="tab-regiao" class="panel">
      <div class="card">
        <div class="grid">
          <div>
            <label for="selectRegiao">Região</label>
            <select id="selectRegiao">
              <option value="">Selecione...</option>
              <option value="Capital">São Paulo (Capital)</option>
              <option value="Grande ABC">Grande ABC</option>
              <option value="Grande SP">Grande São Paulo</option>
              <option value="Interior / Litoral">Interior / Litoral</option>
            </select>
          </div>
          <div>
            <label for="selectMunicipio">Município / Referência</label>
            <select id="selectMunicipio">
              <option value="">Selecione a região primeiro</option>
            </select>
          </div>
        </div>
        <div class="mt-3">
          <button type="button" id="btnCalcularRegiao" class="primary">Calcular por região</button>
        </div>
      </div>
    </section>

    <section id="tab-gestao" class="panel">
      <div id="boxLoginGestao" class="card">
        <h3 style="margin-top:0;">Área de Gestão</h3>
        <p class="muted">Digite a senha para editar a base local, importar ou exportar CSV.</p>
        <div class="row" style="max-width:360px;">
          <input id="inputSenhaGestao" type="password" placeholder="Senha" />
          <button type="button" id="btnEntrarGestao" class="primary">Entrar</button>
        </div>
        <div id="statusGestao" class="status"></div>
      </div>

      <div id="boxConteudoGestao" class="card hidden">
        <div class="row" style="justify-content:space-between;">
          <h3 style="margin:0;">Base de CEPs / Municípios</h3>
          <div class="row">
            <button type="button" id="btnExportarCsv" class="secondary">Exportar CSV</button>
            <label class="secondary" style="margin:0;cursor:pointer;">
              Importar CSV
              <input id="inputImportCsv" type="file" accept=".csv,text/csv" class="hidden" />
            </label>
            <button type="button" id="btnResetBase" class="secondary">Restaurar padrão</button>
          </div>
        </div>
        <div class="grid mt-3">
          <input id="cadCep" type="text" placeholder="CEP (8 dígitos ou vazio)" />
          <input id="cadMunicipio" type="text" placeholder="Município / Bairro" />
          <input id="cadRegiao" type="text" placeholder="Região (ex.: Grande ABC)" />
          <input id="cadKm" type="number" step="0.1" placeholder="Km ida" />
          <button type="button" id="btnSalvarItem" class="primary">Salvar item</button>
        </div>
        <table>
          <thead>
            <tr>
              <th>CEP</th>
              <th>Município</th>
              <th>Região</th>
              <th>Km</th>
              <th>Ação</th>
            </tr>
          </thead>
          <tbody id="tbodyBase"></tbody>
        </table>
      </div>
    </section>

    <div class="table-ref">
      <table><tbody id="tbodyRef"></tbody></table>
    </div>

    <footer>
      Recolhimentos • Base ativa: <span id="footerBase">Norte</span> • Sem exibição pública de endereços
    </footer>
  </div>

  <script>
    const STORAGE_KEY = "recolhimentos_base_v1";
    const ADMIN_PASS = "1234";

    const BASES_ORIGEM = {
      norte: { nome: "Norte", lat: -23.5045, lon: -46.6285, endereco: "Rua Antônio Pereira de Souza, 194, São Paulo, SP" },
      leste: { nome: "Leste", lat: -23.5166, lon: -46.4622, endereco: "Av. Jacu-Pêssego, 2139, São Paulo, SP" },
      sul:   { nome: "Sul",   lat: -23.6289, lon: -46.6435, endereco: "Rua Conde Moreira de Lima, 633, São Paulo, SP" }
    };

    const BASE_PADRAO = [
      { cep: "02011000", municipio: "Santana (São Paulo)", regiao: "Capital", km: 3.5, rota: "Trajeto urbano tradicional" },
      { cep: "06010000", municipio: "Osasco", regiao: "Grande SP", km: 18.0, rota: "Marginal Tietê / via tradicional" },
      { cep: "06401000", municipio: "Barueri", regiao: "Grande SP", km: 30.0, rota: "Castello Branco / via tradicional" },
      { cep: "09015000", municipio: "Santo André", regiao: "Grande ABC", km: 24.0, rota: "Av. do Estado / via tradicional" },
      { cep: "07010000", municipio: "Guarulhos", regiao: "Grande SP", km: 16.0, rota: "Dutra / via tradicional" },
      { cep: "11010000", municipio: "Santos", regiao: "Interior / Litoral", km: 78.0, rota: "Anchieta / Imigrantes" }
    ];

    let baseAtiva = "norte";
    let ultimaCotacao = null;
    let debounceTimer = null;

    function carregarBase() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return [...BASE_PADRAO];
        const parsed = JSON.parse(raw);
        return Array.isArray(parsed) && parsed.length ? parsed : [...BASE_PADRAO];
      } catch {
        return [...BASE_PADRAO];
      }
    }

    function salvarBase(lista) {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(lista));
      renderTabelaGestao();
      popularMunicipios();
    }

    function limparCep(v) {
      return (v || "").replace(/\D/g, "").slice(0, 8);
    }

    function formatarMoeda(v) {
      return v.toLocaleString("pt-BR", { style: "currency", currency: "BRL" });
    }

    function calcularPreco(km) {
      const d = Number(km) || 0;
      if (d <= 29.99) return { valor: 400, faixa: "Até 29,99 km" };
      if (d <= 50) return { valor: 500, faixa: "30 km a 50 km" };
      if (d <= 69.99) return { valor: 600, faixa: "50,01 km a 69,99 km" };
      return { valor: d * 2 * 5, faixa: "A partir de 70 km (ida x 2 x R$ 5,00)" };
    }

    function setBaseAtiva(chave, recalcular = true) {
      if (!BASES_ORIGEM[chave]) return;
      baseAtiva = chave;
      document.querySelectorAll(".base-btn").forEach(btn => {
        btn.classList.toggle("active", btn.dataset.base === chave);
      });
      document.getElementById("labelBaseAtiva").textContent = BASES_ORIGEM[chave].nome;
      document.getElementById("footerBase").textContent = BASES_ORIGEM[chave].nome;
      if (recalcular && ultimaCotacao && ultimaCotacao.cep) {
        executarBuscaECalculoCep(ultimaCotacao.cep, true);
      }
    }

    function exibirResultado(dados) {
      ultimaCotacao = dados;
      const calc = calcularPreco(dados.km);
      document.getElementById("resDestino").textContent = dados.destino;
      document.getElementById("resRota").textContent = `Rota: ${dados.rota || "Caminho tradicional"} • ${calc.faixa}`;
      document.getElementById("resFonte").textContent = dados.fonte;
      document.getElementById("resKm").textContent = `${Number(dados.km).toFixed(1).replace(".", ",")} km`;
      document.getElementById("resValor").textContent = formatarMoeda(calc.valor);
      document.getElementById("cardResultadoCep").classList.remove("hidden");
      document.getElementById("cardManual").classList.add("hidden");
    }

    async function geocodificarDestino(query) {
      const url = `https://nominatim.openstreetmap.org/search?format=json&limit=1&countrycodes=br&q=${encodeURIComponent(query)}`;
      const resp = await fetch(url, { headers: { "Accept": "application/json" } });
      if (!resp.ok) throw new Error("Falha na geocodificação");
      const arr = await resp.json();
      if (!arr.length) throw new Error("Destino não encontrado");
      return { lat: parseFloat(arr[0].lat), lon: parseFloat(arr[0].lon) };
    }

    async function calcularRotaOsrm(destinoTexto, cepLimpo) {
      const origem = BASES_ORIGEM[baseAtiva];
      const dest = await geocodificarDestino(`${cepLimpo ? cepLimpo + ", " : ""}${destinoTexto}, Brasil`);
      const url = `https://router.project-osrm.org/route/v1/driving/${origem.lon},${origem.lat};${dest.lon},${dest.lat}?overview=false`;
      const resp = await fetch(url);
      if (!resp.ok) throw new Error("Falha no OSRM");
      const data = await resp.json();
      if (!data.routes || !data.routes.length) throw new Error("Rota indisponível");
      return Number((data.routes[0].distance / 1000).toFixed(1));
    }

    async function buscarCep(cepLimpo) {
      const base = carregarBase();
      const local = base.find(item => limparCep(item.cep) === cepLimpo);
      if (local) {
        return {
          cep: cepLimpo,
          destino: `${local.municipio} (${local.regiao || "Base"})`,
          km: local.km,
          rota: local.rota || "Caminho tradicional",
          fonte: "Base Local / CSV"
        };
      }

      const resp = await fetch(`https://viacep.com.br/ws/${cepLimpo}/json/`);
      const via = await resp.json();
      if (via.erro) return null;

      const municipio = via.localidade || "Município";
      const bairro = via.bairro ? ` — ${via.bairro}` : "";
      const destinoBase = `${municipio}${bairro}`;
      const matchMun = base.find(i => i.municipio.toLowerCase().includes(municipio.toLowerCase()));

      try {
        const kmOsrm = await calcularRotaOsrm(`${municipio}, ${via.uf || "SP"}`, cepLimpo);
        return {
          cep: cepLimpo,
          destino: destinoBase,
          km: kmOsrm,
          rota: `OSRM via Base ${BASES_ORIGEM[baseAtiva].nome}`,
          fonte: "ViaCEP + OSRM"
        };
      } catch {
        if (matchMun) {
          return {
            cep: cepLimpo,
            destino: destinoBase,
            km: matchMun.km,
            rota: matchMun.rota || "Caminho tradicional",
            fonte: "ViaCEP + Base"
          };
        }
        return null;
      }
    }

    async function executarBuscaECalculoCep(cepForcado = null, silencioso = false) {
      const cepLimpo = limparCep(cepForcado || document.getElementById("inputCep").value);
      const status = document.getElementById("statusCep");
      if (cepLimpo.length !== 8) {
        if (!silencioso) status.textContent = "Informe um CEP válido com 8 dígitos.";
        return;
      }
      status.textContent = `Consultando CEP ${cepLimpo} pela base ${BASES_ORIGEM[baseAtiva].nome}...`;
      try {
        const dados = await buscarCep(cepLimpo);
        if (!dados) {
          status.textContent = "CEP não encontrado automaticamente. Preencha manualmente abaixo.";
          document.getElementById("cardManual").classList.remove("hidden");
          return;
        }
        status.textContent = "";
        exibirResultado(dados);
      } catch {
        status.textContent = "Falha na consulta online. Preencha manualmente abaixo.";
        document.getElementById("cardManual").classList.remove("hidden");
      }
    }

    function popularMunicipios() {
      const regiao = document.getElementById("selectRegiao").value;
      const select = document.getElementById("selectMunicipio");
      const base = carregarBase().filter(i => !regiao || i.regiao === regiao);
      select.innerHTML = base.length
        ? base.map((i, idx) => `<option value="${idx}" data-km="${i.km}" data-regiao="${i.regiao}">${i.municipio} (${i.km} km)</option>`).join("")
        : `<option value="">Nenhum item cadastrado</option>`;
    }

    function renderTabelaGestao() {
      const base = carregarBase();
      const tbody = document.getElementById("tbodyBase");
      tbody.innerHTML = base.map((item, i) => `
        <tr>
          <td>${item.cep || "—"}</td>
          <td>${item.municipio}</td>
          <td>${item.regiao || "—"}</td>
          <td>${item.km}</td>
          <td><button type="button" class="secondary" onclick="removerItem(${i})">Excluir</button></td>
        </tr>
      `).join("");
    }

    window.removerItem = function (idx) {
      const base = carregarBase();
      base.splice(idx, 1);
      salvarBase(base);
    };

    document.querySelectorAll(".base-btn").forEach(btn => {
      btn.addEventListener("click", () => setBaseAtiva(btn.dataset.base, true));
    });

    document.querySelectorAll(".tab-btn").forEach(btn => {
      btn.addEventListener("click", () => {
        document.querySelectorAll(".tab-btn").forEach(b => b.classList.remove("active"));
        document.querySelectorAll(".panel").forEach(p => p.classList.remove("active"));
        btn.classList.add("active");
        document.getElementById(`tab-${btn.dataset.tab}`).classList.add("active");
      });
    });

    document.getElementById("inputCep").addEventListener("input", (e) => {
      const limpo = limparCep(e.target.value);
      e.target.value = limpo.length > 5 ? `${limpo.slice(0, 5)}-${limpo.slice(5)}` : limpo;
      clearTimeout(debounceTimer);
      if (limpo.length === 8) {
        debounceTimer = setTimeout(() => executarBuscaECalculoCep(limpo, true), 450);
      }
    });

    document.getElementById("inputCep").addEventListener("keydown", (e) => {
      if (e.key === "Enter") {
        e.preventDefault();
        executarBuscaECalculoCep();
      }
    });

    document.getElementById("btnBuscarCep").addEventListener("click", () => executarBuscaECalculoCep());
    document.getElementById("btnBuscarCalcular").addEventListener("click", () => executarBuscaECalculoCep());

    document.getElementById("btnRecalcularOsrm").addEventListener("click", async () => {
      if (!ultimaCotacao) return;
      const status = document.getElementById("statusCep");
      status.textContent = "Recalculando rota via OSRM...";
      try {
        const km = await calcularRotaOsrm(ultimaCotacao.destino, ultimaCotacao.cep || "");
        exibirResultado({ ...ultimaCotacao, km, fonte: "OSRM Atualizado" });
        status.textContent = "";
      } catch {
        status.textContent = "Não foi possível recalcular no momento.";
      }
    });

    document.getElementById("btnCalcularManual").addEventListener("click", () => {
      const mun = document.getElementById("manualMunicipio").value.trim() || "Destino manual";
      const km = parseFloat(document.getElementById("manualKm").value);
      if (Number.isNaN(km) || km < 0) return;
      exibirResultado({ cep: "", destino: mun, km, rota: "Informado manualmente", fonte: "Manual" });
    });

    document.getElementById("selectRegiao").addEventListener("change", popularMunicipios);

    document.getElementById("btnCalcularRegiao").addEventListener("click", () => {
      const opt = document.getElementById("selectMunicipio").selectedOptions[0];
      if (!opt || !opt.dataset.km) return;
      exibirResultado({
        cep: "",
        destino: opt.textContent,
        km: parseFloat(opt.dataset.km),
        rota: "Caminho tradicional",
        fonte: opt.dataset.regiao || "Região"
      });
      document.querySelector('[data-tab="cep"]').click();
    });

    document.getElementById("btnCopiarZap").addEventListener("click", async () => {
      if (!ultimaCotacao) return;
      const calc = calcularPreco(ultimaCotacao.km);
      const texto = [
        `*Cotação de Recolhimento*`,
        `Base: ${BASES_ORIGEM[baseAtiva].nome}`,
        `Destino: ${ultimaCotacao.destino}`,
        `Distância (ida): ${Number(ultimaCotacao.km).toFixed(1).replace(".", ",")} km`,
        `Valor: ${formatarMoeda(calc.valor)}`
      ].join("\n");
      try {
        await navigator.clipboard.writeText(texto);
        alert("Cotação copiada para o WhatsApp!");
      } catch {
        prompt("Copie a cotação:", texto);
      }
    });

    document.getElementById("btnEntrarGestao").addEventListener("click", () => {
      const senha = document.getElementById("inputSenhaGestao").value;
      if (senha === ADMIN_PASS) {
        document.getElementById("boxLoginGestao").classList.add("hidden");
        document.getElementById("boxConteudoGestao").classList.remove("hidden");
        renderTabelaGestao();
      } else {
        document.getElementById("statusGestao").textContent = "Senha inválida.";
      }
    });

    document.getElementById("btnSalvarItem").addEventListener("click", () => {
      const cep = limparCep(document.getElementById("cadCep").value);
      const municipio = document.getElementById("cadMunicipio").value.trim();
      const regiao = document.getElementById("cadRegiao").value.trim() || "Geral";
      const km = parseFloat(document.getElementById("cadKm").value);
      if (!municipio || Number.isNaN(km)) return;
      const base = carregarBase();
      base.push({ cep, municipio, regiao, km, rota: "Caminho tradicional" });
      salvarBase(base);
      document.getElementById("cadCep").value = "";
      document.getElementById("cadMunicipio").value = "";
      document.getElementById("cadKm").value = "";
    });

    document.getElementById("btnResetBase").addEventListener("click", () => salvarBase([...BASE_PADRAO]));

    document.getElementById("btnExportarCsv").addEventListener("click", () => {
      const base = carregarBase();
      const linhas = ["cep,municipio,regiao,km,rota", ...base.map(i => `${i.cep || ""},"${i.municipio}","${i.regiao || ""}",${i.km},"${i.rota || ""}"`)];
      const blob = new Blob([linhas.join("\n")], { type: "text/csv;charset=utf-8;" });
      const a = document.createElement("a");
      a.href = URL.createObjectURL(blob);
      a.download = "base_recolhimentos.csv";
      a.click();
    });

    document.getElementById("inputImportCsv").addEventListener("change", (e) => {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        const linhas = String(reader.result).split(/\r?\n/).filter(Boolean);
        const itens = [];
        for (let i = 1; i < linhas.length; i++) {
          const cols = linhas[i].split(",").map(c => c.replace(/^"|"$/g, "").trim());
          if (!cols[1] || Number.isNaN(parseFloat(cols[3]))) continue;
          itens.push({
            cep: limparCep(cols[0] || ""),
            municipio: cols[1],
            regiao: cols[2] || "CSV",
            km: parseFloat(cols[3]),
            rota: cols[4] || "Caminho tradicional"
          });
        }
        if (itens.length) salvarBase(itens);
      };
      reader.readAsText(file);
    });

    popularMunicipios();
  </script>
</body>
</html>
