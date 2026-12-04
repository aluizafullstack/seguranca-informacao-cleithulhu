<div align="center">

# 🔐 Relatório de Segurança da Informação

### Cleithulhu Tech · Backend (Node.js + TypeScript)

![Segurança da Informação](https://img.shields.io/badge/Seguran%C3%A7a%20da%20Informa%C3%A7%C3%A3o-1f6feb?style=for-the-badge&logo=hackthebox&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![LGPD](https://img.shields.io/badge/LGPD-2e7d32?style=for-the-badge)

[📄 **Ler o relatório (PDF)**](./Relatorio_Seguranca_Cleithulhu_Tech.pdf) · [▶️ **Assistir ao vídeo**](https://www.youtube.com/watch?v=zH_C4sXATFs)

</div>

---

# ▶️ Vídeo de apresentação

[Assistir ao vídeo de apresentação no YouTube](https://www.youtube.com/watch?v=zH_C4sXATFs)

---

# 📌 Sobre o projeto

Relatório técnico em que atuo como **consultora de segurança da informação** de uma empresa fictícia, a **Cleithulhu Tech**, uma plataforma de entregas rápidas de pescados exóticos e suprimentos náuticos. A análise foca no **backend em Node.js e TypeScript**, que concentra os dados mais sensíveis da empresa: CPF e endereço de clientes, credenciais de infraestrutura e chaves Pix.

> Projeto acadêmico da disciplina de **Segurança da Informação**. A empresa e o cenário são fictícios.

---

# ⚠️ O cenário

O backend da empresa dependia de três práticas de risco:

* **Credenciais mestras de banco compartilhadas** entre toda a equipe
* **Arquivos `.env` versionados no GitHub**
* **Acesso remoto sem MFA**

O relatório prioriza esses riscos e propõe controles gratuitos, que cabem na rotina de uma startup.

---

# 📚 O que o relatório contém

| Etapa | O que foi entregue |
| --- | --- |
| **1. Ativos e tríade CIA** | 3 ativos críticos (cadastro de clientes, credenciais de infraestrutura e chaves Pix/tokens de cartão), com o impacto de cada um em confidencialidade, integridade e disponibilidade |
| **2. Ameaças e vulnerabilidades** | Vazamento de segredos no GitHub e credential stuffing/phishing em acessos sem MFA, cada uma com agente, brecha e cenário de risco |
| **3. Controles de segurança** | Gestão de segredos, MFA com TOTP e menor privilégio no banco, com justificativa técnica |
| **4. Política do Guardanapo** | 3 regras inegociáveis para o time de desenvolvimento, cada uma com a forma de auditar |
| **5. Resposta a incidentes** | Plano em 3 fases (identificação, contenção e recuperação) para vazamento de credenciais |
| **6. Demonstração prática** | Exemplos em Node.js + TypeScript com código e saída de terminal |

---

# 🛡️ Defesa em profundidade

```mermaid
graph TD
A[Ameaças<br/>Segredos no GitHub e acesso sem MFA] --> B[Camada 1 · Prevenção<br/>Gestão de segredos]
B --> C[Camada 2 · Autenticação<br/>MFA com TOTP]
C --> D[Camada 3 · Contenção<br/>Menor privilégio]
D --> E[Ativos protegidos<br/>Clientes, credenciais, Pix e tokens]
style E fill:#1f6feb,color:#fff
```

| Controle | Ameaça mitigada | Como funciona |
| --- | --- | --- |
| **Gestão de segredos** | Vazamento de segredos no GitHub | `.gitignore` bloqueia `.env` e chaves, o código lê segredos só de variáveis de ambiente e falha cedo se faltar alguma, e um hook de pre-commit bloqueia commits com padrões de segredo |
| **MFA (TOTP)** | Credential stuffing e phishing | Rotas sensíveis, como a rotação de chave Pix, só respondem com um código temporário validado no servidor |
| **Menor privilégio** | Ameaças 1 e 2 (limita o dano) | Um login por serviço e por pessoa, com permissão mínima, no lugar da credencial mestra compartilhada |

---

# 🧪 Demonstração

Os exemplos do relatório mostram dois controles em Node.js + TypeScript:

* **Gestão de segredos:** o `.env` existe, mas o Git não o enxerga. Um commit com chave escrita direto no código é bloqueado pelo hook, e o código corrigido passa.
* **MFA:** a rota `POST /admin/rotacionar-chave-pix` responde **401** sem código, **401** com código errado e **200** com o código válido do app autenticador.

```ts
// Rota sensível só responde com o segundo fator validado no servidor
app.post('/admin/rotacionar-chave-pix', exigirMFA(buscarSegredo), (_req, res) => {
  res.json({ ok: true });
});
```

---

# 🧠 Conceitos aplicados

`Tríade CIA` · `Mapeamento de ativos` · `Análise de ameaças e vulnerabilidades` · `Defesa em profundidade` · `Gestão de segredos` · `MFA (TOTP)` · `Menor privilégio` · `Resposta a incidentes` · `LGPD`

---

# 📁 Conteúdo do repositório

```
.
├── README.md
└── Relatorio_Seguranca_Cleithulhu_Tech.pdf
```

---

<div align="center">

**Feito por [Ana Luiza](https://github.com/aluizafullstack)** · [LinkedIn](https://www.linkedin.com/in/analuizafullstack/)

</div>
