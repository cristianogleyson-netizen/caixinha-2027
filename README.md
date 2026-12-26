<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Caixinha dos Amigos 2027</title>
  <style>
    :root {
      --bg: #0b1110;
      --card: #121c1a;
      --card-border: #1e2d29;
      --accent: #10b981;
      --accent-hover: #059669;
      --danger: #ef4444;
      --warning: #f59e0b;
      --text: #f3f4f6;
      --muted: #9ca3af;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: system-ui, -apple-system, sans-serif; }
    body { background: var(--bg); color: var(--text); min-height: 100vh; padding: 16px; }
    .container { max-width: 1100px; margin: 0 auto; }
    header { display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 12px; margin-bottom: 20px; }
    .title-area h1 { font-size: 1.5rem; display: flex; align-items: center; gap: 8px; }
    .status { font-size: 0.85rem; color: var(--accent); margin-top: 4px; display: flex; align-items: center; gap: 6px; }
    .dot { width: 8px; height: 8px; border-radius: 50%; background: var(--accent); display: inline-block; }
    .tabs { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 20px; }
    .tab-btn { background: var(--card); color: var(--text); border: 1px solid var(--card-border); padding: 10px 18px; border-radius: 999px; cursor: pointer; font-weight: 600; transition: 0.2s; }
    .tab-btn.active { background: var(--accent); color: #052e16; border-color: var(--accent); }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 14px; margin-bottom: 20px; }
    .card { background: var(--card); border: 1px solid var(--card-border); border-radius: 14px; padding: 16px; }
    .card-label { font-size: 0.78rem; text-transform: uppercase; color: var(--muted); letter-spacing: 0.04em; margin-bottom: 6px; }
    .card-value { font-size: 1.6rem; font-weight: 700; }
    .green { color: var(--accent); }
    .red { color: var(--danger); }
    .yellow { color: var(--warning); }
    .sub { font-size: 0.8rem; color: var(--muted); margin-top: 4px; }
    .section { display: none; }
    .section.active { display: block; }
    .btn { background: var(--accent); color: #052e16; border: none; padding: 9px 16px; border-radius: 8px; font-weight: 700; cursor: pointer; transition: 0.2s; }
    .btn:hover { background: var(--accent-hover); }
    .btn-sm { padding: 5px 10px; font-size: 0.8rem; border-radius: 6px; border: 1px solid var(--card-border); background: #1a2825; color: var(--text); cursor: pointer; }
    .btn-sm.paid { background: rgba(16, 185, 129, 0.2); color: var(--accent); border-color: var(--accent); }
    .btn-sm.pend { background: rgba(239, 68, 68, 0.15); color: var(--danger); border-color: rgba(239, 68, 68, 0.4); }
    .btn-danger { background: rgba(239, 68, 68, 0.2); color: var(--danger); border: 1px solid var(--danger); padding: 6px 12px; border-radius: 6px; cursor: pointer; }
    .table-wrap { overflow-x: auto; background: var(--card); border: 1px solid var(--card-border); border-radius: 14px; padding: 12px; }
    table { width: 100%; border-collapse: collapse; min-width: 650px; }
    th, td { padding: 10px 8px; text-align: left; border-bottom: 1px solid var(--card-border); font-size: 0.9rem; }
    th { color: var(--muted); font-size: 0.78rem; text-transform: uppercase; }
    .row-form { display: flex; flex-wrap: wrap; gap: 10px; margin-bottom: 16px; align-items: center; }
    input, select { background: #0f1715; border: 1px solid var(--card-border); color: var(--text); padding: 9px 12px; border-radius: 8px; font-size: 0.9rem; }
    #toast { position: fixed; top: 20px; right: 20px; background: var(--accent); color: #052e16; font-weight: 700; padding: 10px 18px; border-radius: 10px; box-shadow: 0 8px 24px rgba(0,0,0,0.4); opacity: 0; pointer-events: none; transition: opacity 0.3s, transform 0.3s; transform: translateY(-10px); z-index: 9999; }
    #toast.show { opacity: 1; transform: translateY(0); }
    .rules-list { list-style: none; display: grid; gap: 8px; margin-top: 8px; font-size: 0.92rem; color: #d1d5db; }
  </style>
</head>
<body>
  <div id="toast">✓ Salvo!</div>

  <div class="container">
    <header>
      <div class="title-area">
        <h1>💰 Caixinha dos Amigos 2027</h1>
        <div class="status"><span class="dot"></span> <span id="syncStatus">Conectando ao Firebase...</span></div>
      </div>
    </header>

    <div class="tabs">
      <button class="tab-btn active" data-tab="resumo">Resumo</button>
      <button class="tab-btn" data-tab="mensalidades">Mensalidades</button>
      <button class="tab-btn" data-tab="emprestimos">Empréstimos</button>
      <button class="tab-btn" data-tab="sorteios">Sorteios</button>
    </div>

    <!-- ABA RESUMO -->
    <section id="resumo" class="section active">
      <div class="grid">
        <div class="card">
          <div class="card-label">Saldo em Caixa</div>
          <div class="card-value green" id="kpiSaldo">R$ 0,00</div>
          <div class="sub">Mensalidades + juros + sorteios (líq.) − emprestado</div>
        </div>
        <div class="card">
          <div class="card-label">Mensalidades Recebidas</div>
          <div class="card-value" id="kpiMensalidades">R$ 0,00</div>
          <div class="sub" id="kpiMembrosCount">3 membros</div>
        </div>
        <div class="card">
          <div class="card-label">Emprestado (Aberto)</div>
          <div class="card-value" id="kpiEmprestado">R$ 0,00</div>
          <div class="sub" id="kpiEmprestimosCount">0 em aberto</div>
        </div>
        <div class="card">
          <div class="card-label">A Receber de Empréstimos</div>
          <div class="card-value yellow" id="kpiAReceber">R$ 0,00</div>
          <div class="sub">Com juros de 20% a cada 30 dias</div>
        </div>
      </div>

      <div class="card">
        <div class="card-label">Regras Oficiais — 2027</div>
        <ul class="rules-list">
          <li>📅 <strong>Mensalidade:</strong> R$ 100,00 por membro, todo dia 01 de cada mês.</li>
          <li>💸 <strong>Empréstimo:</strong> exclusivo para membros, limite de R$ 1.000,00, juros de 20% a cada 30 dias.</li>
          <li>🎁 <strong>Sorteios:</strong> a cada 2 meses (Fev, Abr, Jun, Ago, Out, Dez). Valor: R$ 70,00 por pessoa. Prêmios: 1º R$ 200 (PIX) e 2º R$ 100 (PIX).</li>
        </ul>
      </div>
    </section>

    <!-- ABA MENSALIDADES -->
    <section id="mensalidades" class="section">
      <div class="row-form">
        <input type="text" id="novoMembroNome" placeholder="Nome do novo amigo" />
        <button class="btn" id="btnAddMembro">+ Adicionar Membro</button>
      </div>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>Membro</th>
              <th>Jan</th><th>Fev</th><th>Mar</th><th>Abr</th><th>Mai</th><th>Jun</th>
              <th>Jul</th><th>Ago</th><th>Set</th><th>Out</th><th>Nov</th><th>Dez</th>
            </tr>
          </thead>
          <tbody id="tabelaMensalidades"></tbody>
        </table>
      </div>
    </section>

    <!-- ABA EMPRÉSTIMOS -->
    <section id="emprestimos" class="section">
      <div class="card" style="margin-bottom: 16px;">
        <div class="card-label" style="margin-bottom: 10px;">Registrar Novo Empréstimo (Máx. R$ 1.000,00)</div>
        <div class="row-form" style="margin-bottom: 0;">
          <select id="empMembro"></select>
          <input type="number" id="empValor" placeholder="Valor (R$)" max="1000" min="1" />
          <input type="date" id="empData" />
          <button class="btn" id="btnAddEmprestimo">Registrar</button>
        </div>
      </div>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>Membro</th>
              <th>Valor Original</th>
              <th>Data</th>
              <th>Períodos (30d)</th>
              <th>Total c/ Juros (20%)</th>
              <th>Status</th>
              <th>Ações</th>
            </tr>
          </thead>
          <tbody id="tabelaEmprestimos"></tbody>
        </table>
      </div>
    </section>

    <!-- ABA SORTEIOS -->
    <section id="sorteios" class="section">
      <div id="listaSorteios" class="grid"></div>
    </section>
  </div>

  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
    import { getFirestore, doc, onSnapshot, setDoc } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";

    const firebaseConfig = {
      apiKey: "AIzaSyDxzDoxV30nO9Hq1hM8tGBy8eiSOFYp1kw",
      authDomain: "caixinha-amigos-2027.firebaseapp.com",
      projectId: "caixinha-amigos-2027",
      storageBucket: "caixinha-amigos-2027.firebasestorage.app",
      messagingSenderId: "550651828448",
      appId: "1:550651828448:web:a91fe23de678f34e581885",
      measurementId: "G-LCS71GQ2FY"
    };

    const app = initializeApp(firebaseConfig);
    const db = getFirestore(app);
    const docRef = doc(db, "caixinhas", "amigos-2027");

    const MESES = ["Jan","Fev","Mar","Abr","Mai","Jun","Jul","Ago","Set","Out","Nov","Dez"];
    const MESES_SORTEIO = ["Fevereiro", "Abril", "Junho", "Agosto", "Outubro", "Dezembro"];

    let state = {
      membros: ["Cristiano Silva", "Kátia Simone", "Alessandra Ferreira"],
      mensalidades: {}, // { "Cristiano Silva": [false, ...12] }
      emprestimos: [],  // { id, membro, valor, data, periodos, quitado }
      sorteios: MESES_SORTEIO.map(mes => ({ mes, pagos: {}, ganhador1: "", ganhador2: "" }))
    };

    const fmt = (v) => v.toLocaleString("pt-BR", { style: "currency", currency: "BRL" });

    let toastTimer;
    function showSavedToast() {
      const t = document.getElementById("toast");
      t.classList.add("show");
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => t.classList.remove("show"), 2200);
    }

    async function saveState() {
      try {
        await setDoc(docRef, state);
        showSavedToast();
      } catch (err) {
        console.error("Erro ao salvar no Firebase:", err);
        document.getElementById("syncStatus").textContent = "Erro ao sincronizar (verifique regras do Firestore)";
      }
    }

    function normalizeState() {
      state.membros.forEach(m => {
        if (!state.mensalidades[m]) state.mensalidades[m] = Array(12).fill(false);
      });
      if (!state.emprestimos) state.emprestimos = [];
      if (!state.sorteios || state.sorteios.length === 0) {
        state.sorteios = MESES_SORTEIO.map(mes => ({ mes, pagos: {}, ganhador1: "", ganhador2: "" }));
      }
    }

    function render() {
      normalizeState();

      // KPIs
      let totalMensalidades = 0;
      state.membros.forEach(m => {
        (state.mensalidades[m] || []).forEach(p => { if (p) totalMensalidades += 100; });
      });

      let empAberto = 0;
      let aReceber = 0;
      let jurosRecebidos = 0;
      let qtdAbertos = 0;
      state.emprestimos.forEach(e => {
        const totalComJuros = e.valor * (1 + 0.2 * e.periodos);
        const juros = totalComJuros - e.valor;
        if (e.quitado) {
          jurosRecebidos += juros;
        } else {
          empAberto += e.valor;
          aReceber += totalComJuros;
          qtdAbertos++;
        }
      });

      let sorteioRecebido = 0;
      let premiosPagos = 0;
      state.sorteios.forEach(s => {
        state.membros.forEach(m => { if (s.pagos && s.pagos[m]) sorteioRecebido += 70; });
        if (s.ganhador1) premiosPagos += 200;
        if (s.ganhador2) premiosPagos += 100;
      });

      const saldo = totalMensalidades + jurosRecebidos + (sorteioRecebido - premiosPagos) - empAberto;

      document.getElementById("kpiSaldo").textContent = fmt(saldo);
      document.getElementById("kpiMensalidades").textContent = fmt(totalMensalidades);
      document.getElementById("kpiMembrosCount").textContent = `${state.membros.length} membros`;
      document.getElementById("kpiEmprestado").textContent = fmt(empAberto);
      document.getElementById("kpiEmprestimosCount").textContent = `${qtdAbertos} em aberto`;
      document.getElementById("kpiAReceber").textContent = fmt(aReceber);

      // Tabela Mensalidades
      const tbMens = document.getElementById("tabelaMensalidades");
      tbMens.innerHTML = "";
      state.membros.forEach(m => {
        const tr = document.createElement("tr");
        let html = `<td><strong>${m}</strong></td>`;
        MESES.forEach((_, idx) => {
          const pago = state.mensalidades[m][idx];
          html += `<td><button class="btn-sm ${pago ? 'paid' : 'pend'}" data-m="${m}" data-i="${idx}">${pago ? 'Pago' : 'Pend.'}</button></td>`;
        });
        tr.innerHTML = html;
        tbMens.appendChild(tr);
      });
      tbMens.querySelectorAll("button").forEach(btn => {
        btn.onclick = () => {
          const m = btn.dataset.m;
          const i = Number(btn.dataset.i);
          state.mensalidades[m][i] = !state.mensalidades[m][i];
          render();
          saveState();
        };
      });

      // Select Empréstimo
      const sel = document.getElementById("empMembro");
      sel.innerHTML = state.membros.map(m => `<option value="${m}">${m}</option>`).join("");

      // Tabela Empréstimos
      const tbEmp = document.getElementById("tabelaEmprestimos");
      tbEmp.innerHTML = "";
      state.emprestimos.forEach(e => {
        const total = e.valor * (1 + 0.2 * e.periodos);
        const tr = document.createElement("tr");
        tr.innerHTML = `
          <td>${e.membro}</td>
          <td>${fmt(e.valor)}</td>
          <td>${e.data || "-"}</td>
          <td>
            <button class="btn-sm" data-act="minus" data-id="${e.id}">−30d</button>
            <strong style="margin:0 6px;">${e.periodos}</strong>
            <button class="btn-sm" data-act="plus" data-id="${e.id}">+30d</button>
          </td>
          <td class="yellow"><strong>${fmt(total)}</strong></td>
          <td><span class="btn-sm ${e.quitado ? 'paid' : 'pend'}">${e.quitado ? 'Quitado' : 'Aberto'}</span></td>
          <td style="display:flex;gap:6px;">
            <button class="btn-sm" data-act="toggle" data-id="${e.id}">${e.quitado ? 'Reabrir' : 'Quitar'}</button>
            <button class="btn-danger" data-act="del" data-id="${e.id}">X</button>
          </td>
        `;
        tbEmp.appendChild(tr);
      });
      tbEmp.querySelectorAll("button").forEach(btn => {
        btn.onclick = () => {
          const id = btn.dataset.id;
          const act = btn.dataset.act;
          const item = state.emprestimos.find(x => x.id === id);
          if (!item) return;
          if (act === "minus" && item.periodos > 1) item.periodos--;
          if (act === "plus") item.periodos++;
          if (act === "toggle") item.quitado = !item.quitado;
          if (act === "del") state.emprestimos = state.emprestimos.filter(x => x.id !== id);
          render();
          saveState();
        };
      });

      // Sorteios
      const listaSort = document.getElementById("listaSorteios");
      listaSort.innerHTML = "";
      state.sorteios.forEach((s, sIdx) => {
        const card = document.createElement("div");
        card.className = "card";
        const membrosHtml = state.membros.map(m => {
          const pago = s.pagos && s.pagos[m];
          return `<div style="display:flex;justify-content:space-between;align-items:center;margin:6px 0;font-size:0.88rem;">
            <span>${m}</span>
            <button class="btn-sm ${pago ? 'paid' : 'pend'}" data-s="${sIdx}" data-m="${m}">${pago ? 'Pago R$70' : 'Pend.'}</button>
          </div>`;
        }).join("");
        card.innerHTML = `
          <div class="card-label">Sorteio — ${s.mes} 2027</div>
          ${membrosHtml}
          <div style="margin-top:10px;padding-top:10px;border-top:1px solid var(--card-border);font-size:0.85rem;">
            <div>🥇 1º (R$ 200 PIX): <strong class="green">${s.ganhador1 || "A definir"}</strong></div>
            <div>🥈 2º (R$ 100 PIX): <strong class="yellow">${s.ganhador2 || "A definir"}</strong></div>
            <button class="btn" style="width:100%;margin-top:8px;padding:7px;" data-draw="${sIdx}">Sortear Ganhadores</button>
          </div>
        `;
        listaSort.appendChild(card);
      });
      listaSort.querySelectorAll("button[data-s]").forEach(btn => {
        btn.onclick = () => {
          const sIdx = Number(btn.dataset.s);
          const m = btn.dataset.m;
          if (!state.sorteios[sIdx].pagos) state.sorteios[sIdx].pagos = {};
          state.sorteios[sIdx].pagos[m] = !state.sorteios[sIdx].pagos[m];
          render();
          saveState();
        };
      });
      listaSort.querySelectorAll("button[data-draw]").forEach(btn => {
        btn.onclick = () => {
          const sIdx = Number(btn.dataset.draw);
          const pagos = state.membros.filter(m => state.sorteios[sIdx].pagos && state.sorteios[sIdx].pagos[m]);
          if (pagos.length < 2) {
            alert("É preciso ter pelo menos 2 membros pagos (R$ 70) para sortear.");
            return;
          }
          const emb = [...pagos].sort(() => Math.random() - 0.5);
          state.sorteios[sIdx].ganhador1 = emb[0];
          state.sorteios[sIdx].ganhador2 = emb[1];
          render();
          saveState();
        };
      });
    }

    // Eventos UI
    document.querySelectorAll(".tab-btn").forEach(btn => {
      btn.onclick = () => {
        document.querySelectorAll(".tab-btn").forEach(b => b.classList.remove("active"));
        document.querySelectorAll(".section").forEach(s => s.classList.remove("active"));
        btn.classList.add("active");
        document.getElementById(btn.dataset.tab).classList.add("active");
      };
    });

    document.getElementById("btnAddMembro").onclick = () => {
      const input = document.getElementById("novoMembroNome");
      const nome = input.value.trim();
      if (!nome || state.membros.includes(nome)) return;
      state.membros.push(nome);
      state.mensalidades[nome] = Array(12).fill(false);
      input.value = "";
      render();
      saveState();
    };

    document.getElementById("btnAddEmprestimo").onclick = () => {
      const membro = document.getElementById("empMembro").value;
      const valor = Number(document.getElementById("empValor").value);
      const data = document.getElementById("empData").value;
      if (!valor || valor <= 0 || valor > 1000) {
        alert("O valor deve ser entre R$ 1,00 e R$ 1.000,00.");
        return;
      }
      state.emprestimos.push({ id: String(Date.now()), membro, valor, data, periodos: 1, quitado: false });
      document.getElementById("empValor").value = "";
      render();
      saveState();
    };

    // Escuta em tempo real do Firestore
    onSnapshot(docRef, (snap) => {
      if (snap.exists()) {
        state = snap.data();
        document.getElementById("syncStatus").textContent = "Sincronizado em tempo real (Firebase)";
      } else {
        saveState();
        document.getElementById("syncStatus").textContent = "Banco iniciado no Firebase";
      }
      render();
    }, (err) => {
      console.error("Erro onSnapshot:", err);
      document.getElementById("syncStatus").textContent = "Sem permissão no Firestore (ative modo de teste)";
      render();
    });
  </script>
</body>
</html>
