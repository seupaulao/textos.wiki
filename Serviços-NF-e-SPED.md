

✅ 🧾 1. API oficial (padrão nacional NFS-e)

NFS-e Nacional

O governo criou uma API nacional

Objetivo: padronizar todas as cidades

Permite integração direta via webservice 


👉 Problema:

Nem todas as cidades usam 100% ainda

Documentação é complexa

Exige certificado digital



---

🏙️ 2. Ceará (Fortaleza e outras cidades)

📍 Fortaleza (principal caso)

Fortaleza tem sistema próprio + integração via APIs privadas

👉 Exemplo real:

APIs como:

Focus NFe

IntegroBR

GerandoNotaFacil



Essas plataformas:

✔ Já são integradas com a prefeitura
✔ Traduzem o layout complexo
✔ Usam JSON simples
✔ Fazem emissão, cancelamento e consulta

📌 Exemplo: Fortaleza já está integrada nesses serviços 


---

🔹 Exemplo real de chamada API

POST /nfse
{
  "valor": 2000,
  "descricao": "Plantão médico",
  "cliente": {
    "nome": "Hospital X",
    "documento": "00.000.000/0001-00"
  }
}

👉 A API envia pra prefeitura automaticamente 


---

⚠️ 3. A verdade que ninguém te fala (importante pro seu sistema)

❌ Não existe “uma API única simples”

Você tem 3 cenários:

🟢 Cenário 1 (ideal)

Cidade usa padrão nacional
👉 usa API NFS-e Nacional


🟡 Cenário 2 (mais comum hoje)

Cidade tem sistema próprio
👉 precisa de integração específica


🔴 Cenário 3 (realista pra SaaS)

👉 você usa um gateway (Focus, PlugNotas, etc)


---

🧠 4. Melhor estratégia pra você (SaaS)

👉 Não tente integrar direto com prefeitura.

Faça isso:

Seu App
   ↓
Sua API
   ↓
Gateway NFS-e (Focus / Nuvem Fiscal / etc)
   ↓
Prefeitura (Fortaleza, etc)


---

💡 Por quê?

Porque você evita:

Regras diferentes por cidade

Mudanças de layout

Dor de cabeça com XML

Suporte infinito



---

🚀 5. Recomendação direta (sem enrolação)

Se você quer escalar:

🔥 Use:

Focus NFe → melhor custo-benefício
ou

Nuvem Fiscal → mais moderna



---

⚡ 6. Como isso encaixa no seu sistema

Quando o usuário lançar receita:

Usuário registra plantão
        ↓
Sistema detecta receita
        ↓
Chama API NFSe
        ↓
Nota emitida automaticamente
        ↓
Salva no Ledger


---

💥 Insight importante

👉 A emissão de nota é o “gatilho” do sistema todo:

gera receita

alimenta imposto

alimenta PGDAS

alimenta relatórios


Se isso estiver automático → seu SaaS vira ouro


---


Perfeito — aqui vai uma integração REAL, pronta pra usar com APIs de NFS-e no Brasil. Vou te dar dois caminhos:

🔵 Nuvem Fiscal (mais moderna, REST/JSON clean)

🟢 Focus NFe (muito usada, estável)


> Ambos funcionam no Ceará (ex.: Fortaleza) via integração com o provedor da prefeitura.




---

🧾 🔵 Integração completa — Nuvem Fiscal (recomendado)

1) Setup

npm init -y
npm install axios dotenv

Crie .env:

NUVEM_FISCAL_TOKEN=SEU_TOKEN_AQUI


---

2) Serviço de emissão (nfse.nuvemfiscal.js)

import axios from "axios";
import "dotenv/config";

const api = axios.create({
  baseURL: "https://api.nuvemfiscal.com.br",
  headers: {
    Authorization: `Bearer ${process.env.NUVEM_FISCAL_TOKEN}`,
    "Content-Type": "application/json"
  }
});

// Cria NFS-e
export async function emitirNFSeNuvemFiscal(dados) {
  try {
    const response = await api.post("/nfse", {
      natureza_operacao: "1", // tributação no município
      prestador: {
        cnpj: dados.prestador.cnpj,
        inscricao_municipal: dados.prestador.im
      },
      tomador: {
        razao_social: dados.tomador.nome,
        cpf_cnpj: dados.tomador.documento,
        email: dados.tomador.email
      },
      servico: {
        descricao: dados.descricao,
        valor_servicos: dados.valor,
        iss_retido: false,
        codigo_servico: dados.codigoServico,
        aliquota: dados.aliquota
      }
    });

    return response.data;
  } catch (error) {
    console.error("Erro Nuvem Fiscal:", error.response?.data || error.message);
    throw error;
  }
}

// Consulta status
export async function consultarNFSe(id) {
  const res = await api.get(`/nfse/${id}`);
  return res.data;
}


---

3) Uso real

import { emitirNFSeNuvemFiscal } from "./nfse.nuvemfiscal.js";

const nf = await emitirNFSeNuvemFiscal({
  prestador: {
    cnpj: "00000000000100",
    im: "123456"
  },
  tomador: {
    nome: "Hospital X",
    documento: "00000000000199",
    email: "financeiro@hospital.com"
  },
  descricao: "Plantão médico",
  valor: 2000,
  codigoServico: "4.01",
  aliquota: 0.05
});

console.log("NFSe criada:", nf);


---

4) Fluxo correto (importante)

Criar NFSe → Receber ID → Consultar status → Baixar PDF/XML


---

🧾 🟢 Integração completa — Focus NFe

1) Setup

npm install axios dotenv

.env:

FOCUS_TOKEN=SEU_TOKEN


---

2) Serviço (nfse.focus.js)

import axios from "axios";
import "dotenv/config";

const api = axios.create({
  baseURL: "https://api.focusnfe.com.br/v2",
  auth: {
    username: process.env.FOCUS_TOKEN,
    password: ""
  }
});

export async function emitirNFSeFocus() {
  try {
    const response = await api.post("/nfse", {
      prestador: {
        cnpj: "00000000000100",
        inscricao_municipal: "123456"
      },
      tomador: {
        razao_social: "Hospital X",
        cpf_cnpj: "00000000000199",
        email: "financeiro@hospital.com"
      },
      servico: {
        descricao: "Plantão médico",
        valor_servicos: 2000,
        aliquota: 0.05,
        codigo_servico: "4.01"
      }
    });

    return response.data;
  } catch (err) {
    console.error(err.response?.data || err.message);
    throw err;
  }
}


---

3) Consulta

export async function consultarNFSeFocus(ref) {
  const res = await api.get(`/nfse/${ref}`);
  return res.data;
}


---

🔁 🔥 Integração com seu sistema (automático)

📌 Fluxo ideal

Usuário lança receita (app)
        ↓
API salva no Ledger
        ↓
Webhook dispara emissão NFSe
        ↓
Nota emitida
        ↓
Atualiza banco + anexa PDF
        ↓
Alimenta cálculo de imposto


---

🧠 Exemplo de automação

async function processarReceita(receita) {
  // 1. Salvar no Ledger (ou DB)
  
  // 2. Emitir nota automaticamente
  const nf = await emitirNFSeNuvemFiscal({
    prestador: receita.empresa,
    tomador: receita.cliente,
    descricao: receita.descricao,
    valor: receita.valor,
    codigoServico: "4.01",
    aliquota: 0.05
  });

  // 3. Salvar retorno
  console.log("NF emitida:", nf.id);
}


---

⚠️ Coisas que você PRECISA configurar

Certificado digital A1 (em alguns casos)

Inscrição municipal correta

Código de serviço da cidade (Fortaleza usa tabela própria)

CNAE compatível



---

💰 Onde você monetiza isso

Cobrar por nota emitida (R$ 0,50 – R$ 2,00)

Plano mensal + limite de notas

Automação fiscal premium



---

Boa — aqui é onde seu sistema começa a conversar com o mundo contábil oficial (SPED/ECD).

Vou te entregar um DE-PARA completo (Ledger → ECD) em Node.js, pronto pra evoluir.


---

🧾 📊 O que é o ECD

O SPED ECD exige:

Plano de contas estruturado (plano referencial)

Lançamentos contábeis padronizados

Registros como:

I050 (plano de contas)

I200/I250 (lançamentos)



👉 Ou seja: precisamos traduzir seu plano do Ledger → plano SPED


---

🧠 🎯 Estratégia do DE-PARA

Ledger (Assets:Banco)
        ↓
Mapeamento (de-para)
        ↓
Conta SPED (1.01.01.01)
        ↓
Registro ECD (I050)


---

📚 1. Tabela DE-PARA (Ledger → SPED)

Aqui está um mapeamento inicial baseado no plano que te dei:

// depara.js
export const dePara = {
  // ATIVO
  "Assets:Caixa": "1.01.01.01",
  "Assets:Banco:ContaCorrente": "1.01.02.01",
  "Assets:Banco:ContaDigital": "1.01.02.02",
  "Assets:ContasAReceber:HospitalA": "1.01.03.01",
  "Assets:ContasAReceber:HospitalB": "1.01.03.02",

  "Assets:Imobilizado:Equipamentos": "1.02.01.01",
  "Assets:Imobilizado:Computadores": "1.02.01.02",

  // PASSIVO
  "Liabilities:Fornecedores": "2.01.01.01",
  "Liabilities:Impostos:DAS": "2.01.02.01",
  "Liabilities:Impostos:ISS": "2.01.02.02",
  "Liabilities:INSS": "2.01.02.03",
  "Liabilities:ProLabore": "2.01.03.01",

  // PATRIMÔNIO
  "Equity:CapitalSocial": "2.03.01.01",
  "Equity:LucrosAcumulados": "2.03.02.01",
  "Equity:DistribuicaoLucros": "2.03.02.02",

  // RECEITAS
  "Income:Plantao:HospitalA": "3.01.01.01",
  "Income:Plantao:HospitalB": "3.01.01.02",
  "Income:Consultas": "3.01.02.01",
  "Income:Rendimentos": "3.02.01.01",

  // DESPESAS
  "Expenses:Aluguel": "4.01.01.01",
  "Expenses:Internet": "4.01.01.02",
  "Expenses:Energia": "4.01.01.03",
  "Expenses:Software": "4.01.01.04",
  "Expenses:Contabilidade": "4.01.01.05",
  "Expenses:ProLabore": "4.02.01.01",
  "Expenses:INSS": "4.02.01.02",
  "Expenses:DAS": "4.03.01.01",
  "Expenses:ISS": "4.03.01.02",
  "Expenses:Tarifas": "4.04.01.01",
  "Expenses:Juros": "4.04.01.02"
};


---

⚙️ 2. Função de conversão (Ledger → SPED)

// mapper.js
import { dePara } from "./depara.js";

export function mapearConta(contaLedger) {
  const conta = dePara[contaLedger];

  if (!conta) {
    console.warn("Conta não mapeada:", contaLedger);
    return "9.99.99.99"; // conta genérica fallback
  }

  return conta;
}


---

📄 3. Gerar REGISTRO I050 (Plano de Contas)

// gerarI050.js
import { dePara } from "./depara.js";

export function gerarI050() {
  const linhas = [];

  Object.entries(dePara).forEach(([ledger, sped]) => {
    const nome = ledger.split(":").pop();

    const linha = [
      "I050",
      "01", // COD_NAT
      sped,
      "", // COD_CTA_SUP
      nome,
      "" // COD_CTA_REF
    ].join("|");

    linhas.push(`|${linha}|`);
  });

  return linhas.join("\n");
}


---

📘 4. Gerar lançamentos (I200 + I250)

Exemplo de entrada (Ledger parseado)

const lancamento = {
  data: "2026-04-28",
  historico: "Plantão Hospital A",
  itens: [
    { conta: "Assets:Banco:ContaCorrente", valor: 5000 },
    { conta: "Income:Plantao:HospitalA", valor: -5000 }
  ]
};


---

🔹 Conversão

import { mapearConta } from "./mapper.js";

export function gerarLancamentoECD(lancamento, numero) {
  const linhas = [];

  // I200 (cabeçalho)
  linhas.push(
    `|I200|${lancamento.data}|${numero}|${lancamento.historico}|`
  );

  // I250 (itens)
  lancamento.itens.forEach((item) => {
    const conta = mapearConta(item.conta);

    const debito = item.valor > 0 ? item.valor : "";
    const credito = item.valor < 0 ? Math.abs(item.valor) : "";

    linhas.push(
      `|I250|${conta}|${debito}|${credito}|`
    );
  });

  return linhas.join("\n");
}


---

🧪 5. Gerar arquivo ECD completo (simplificado)

// ecd.js
import { gerarI050 } from "./gerarI050.js";
import { gerarLancamentoECD } from "./lancamentos.js";

export function gerarECD(lancamentos) {
  let txt = "";

  // Plano de contas
  txt += gerarI050() + "\n";

  // Lançamentos
  lancamentos.forEach((l, i) => {
    txt += gerarLancamentoECD(l, i + 1) + "\n";
  });

  return txt;
}


---

📁 6. Exemplo de saída (real)

|I050|01|1.01.02.01||ContaCorrente|
|I050|01|3.01.01.01||HospitalA|

|I200|2026-04-28|1|Plantão Hospital A|
|I250|1.01.02.01|5000||
|I250|3.01.01.01||5000|


---

⚠️ O que ainda falta pra ECD válido

Isso aqui é o núcleo, mas o SPED exige mais:

Registro 0000 (abertura)

I010 (livro)

I030 (termos)

J100 (Balanço)

J150 (DRE)

Assinatura digital



---

🧠 Insight estratégico (muito importante)

Você acabou de criar:

👉 Um tradutor entre contabilidade técnica (Ledger)
e contabilidade fiscal (SPED)

Isso é raro.


---

🚀 Próximo passo (fortemente recomendado)

Posso te entregar:

📦 Gerador ECD COMPLETO validado no PVA

📊 Geração automática de Balanço + DRE (J100/J150)

🔐 Assinatura digital (ICP-Brasil)

📁 Exportação pronta para envio



---
