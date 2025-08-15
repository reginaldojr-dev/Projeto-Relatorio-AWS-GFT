# 🚀 Relatório de Implementação de Serviços AWS — Abstergo Industries

**Data:** 14/08/2025  
**Empresa:** Abstergo Industries  
**Responsável:** Reginaldo Junior  

> **Resumo executivo:** Proposta objetiva para iniciar a jornada Cloud na Abstergo com **apenas três serviços AWS**: **Amazon S3**, **AWS Lambda** e **Amazon Aurora Serverless v2**. O foco é **reduzir custos imediatamente**, **eliminar ociosidade** e **aumentar resiliência** sem complexidade operacional.

---

## 🎯 Objetivos
- **Reduzir custos** de armazenamento e computação desde o Dia 1.  
- **Pagar apenas pelo uso real**, sem servidores ociosos.  
- **Ganhar resiliência** e simplificar operação com serviços gerenciados.  

---

## 🧭 Visão Rápida (3 serviços, impacto direto)
| Serviço | Por que usar | Impacto na empresa |
|---|---|---|
| **Amazon S3** | Armazenar documentos operacionais (XML de NFs, relatórios), catálogos e mídias com alta durabilidade | **Queda de custo** em dados frios via Intelligent‑Tiering/Lifecycle; armazenamento seguro e escalável |
| **AWS Lambda** | Executar APIs e rotinas de negócio **sem servidores** (pagamento por invocação) | **Elimina ociosidade**, escala automática em picos, menos operação |
| **Amazon Aurora Serverless v2** | Banco relacional elástico e compatível (MySQL/PostgreSQL) para ERP/OMS | **Evita superdimensionamento**; HA gerenciada; custo acompanha a carga |

> **Importante:** Mantemos **exatamente 3 serviços** para simplificar adoção em uma empresa que está começando na nuvem.

---

## 🛠️ Descrição do Projeto

### Etapa 1 — Amazon S3 (Armazenamento econômico e seguro)
- **Foco:** repositório central de documentos e mídias.  
- **Caso de uso:** notas fiscais (XML/ZIP), relatórios, catálogos e materiais de produto.  
- **Configurações chave:**  
  - **Intelligent‑Tiering** para mover automaticamente dados pouco acessados a camadas baratas.  
  - **Lifecycle** para arquivar/expirar versões antigas e reduzir custo ao longo do tempo.  
  - Criptografia em repouso (SSE) e versionamento para segurança e auditoria.  
- **Ganho:** redução direta no custo de armazenamento, alta durabilidade e menos risco de perda de dados.

---

### Etapa 2 — AWS Lambda (Computação sob demanda)
- **Foco:** lógica de negócio sem gerenciar servidores.  
- **Caso de uso:** APIs de pedidos, conciliação de estoque/NFs, integrações B2B e rotinas agendadas.  
- **Configurações chave:**  
  - Exposição via **Lambda Function URL** (HTTPS) para simplicidade inicial.  
  - Escalonamento automático conforme volume de requisições.  
  - Observabilidade com métricas nativas (CloudWatch).  
- **Ganho:** **paga pelo uso** (invocação e tempo de execução), elimina máquinas 24/7 e reduz esforço operacional.

---

### Etapa 3 — Amazon Aurora Serverless v2 (Banco relacional elástico)
- **Foco:** base transacional do ERP/OMS com alta disponibilidade e compatibilidade.  
- **Caso de uso:** pedidos, clientes, catálogo e integrações transacionais.  
- **Configurações chave:**  
  - Escala **granular** de capacidade (para cima e para baixo) conforme a carga real.  
  - Backups automáticos, failover em múltiplas AZs e criptografia gerenciada.  
  - Possibilidade de **read replicas** para aliviar relatórios/BI (quando necessário).  
- **Ganho:** custo acompanha a demanda, sem superdimensionar; menos manutenção operacional.

---

## 🏗️ Arquitetura de Alto Nível (simples e objetiva)

```mermaid
flowchart LR
  A[Clientes/Parceiros B2B]
  B[Lambda Function URL]
  C[(Aurora Serverless v2)]
  D[S3 - Documentos e Relatórios]

  A -->|HTTPS| B
  B --> C
  B --> D

```

- **Lambda** = “funcionário por tarefa”.
Só “entra em ação” quando tem algo pra fazer (uma conta, uma validação, uma regra). Terminou, vai embora. Você paga só pelo serviço feito, sem máquina ligada à toa.

- **Aurora** (Serverless) = “sistema de cadastros e pedidos” que aumenta e diminui sozinho.
Guarda os dados importantes (clientes, pedidos, estoques) e ajusta a capacidade conforme o movimento. Em pico, cresce; em calma, encolhe. Sem pagar por excesso.

- **S3** = “depósito/armário de arquivos”.
Guarda documentos, notas fiscais, relatórios e mídias com alta segurança e custo baixo; o que é antigo vai para prateleiras mais baratas automaticamente 
- Começo rápido, com **baixo risco e alta visibilidade** de custo/benefício.

---

## ✅ Conclusão

### O que muda de verdade?

### Antes (hoje):

- Arquivos (XML de NFs, relatórios, mídias) espalhados em computadores locais, HDs externos ou num file server que vive lotando.

- Tarefas manuais/noturnas (scripts, integrações) rodando em máquinas ligadas 24/7 “só por via das dúvidas”.

- Banco do ERP crescendo e ficando lento porque mistura dados (pedidos/clientes) com anexos (NFs, PDFs, imagens).

## Depois (com 3 serviços):

- S3 vira o depósito central de arquivos: seguro, barato e com prateleiras que barateiam automaticamente o que é antigo (Intelligent-Tiering).

- Lambda vira o “profissional por tarefa”: só entra em ação quando precisa (validar pedido, gerar relatório, conciliar NF). Terminou, vai embora — sem servidor ocioso.

- Aurora Serverless v2 vira o cérebro do ERP: banco relacional que aumenta e diminui sozinho conforme o movimento do negócio.

### O que a empresa deixa de usar?

- File server/NAS para guardar PDFs/XMLs (vão para o S3).

- Servidores dedicados só para rodar tarefas de integração/cron (viram funções Lambda sob demanda).

- Banco de dados superdimensionado “para aguentar o pico” (o Aurora escala quando precisa e encolhe no resto do dia).

- Upgrades de hardware e janelas de manutenção frequentes para manter tudo de pé.

### Onde entram essas mudanças (na prática)?

- Operações/Logística: ao finalizar um pedido, a aplicação chama uma Lambda que valida dados, grava o pedido no Aurora e envia o XML/nota para o S3. Nada de salvar arquivo no servidor da expedição.

- Fiscal/Financeiro: relatórios e XMLs ficam no S3 com histórico/versionamento. Consulta por link autenticado; retenção automática por tempo legal (Lifecycle).

- TI/ERP: o ERP continua o “dono do processo”, mas o banco passa a ser o Aurora (ou começa híbrido: ERP local + banco na nuvem via VPN, migrando por fases). Os anexos não incham mais o banco: vão para o S3.

- ERP “linkado” à AWS? Sim. No curto prazo, dá para conectar o ERP existente ao Aurora (VPN) e gravar anexos no S3. No médio prazo, pode-se hospedar o ERP na AWS também — mas não é obrigatório para colher ganhos já.

## E a velocidade do processo, melhora?

**Sim, por três motivos simples:**

- Paralelismo sob demanda (Lambda): em horário de pico, várias funções rodam ao mesmo tempo, sem fila, porque a nuvem “abre mais caixas” automaticamente.

- Banco que acompanha o ritmo (Aurora): quando aumenta a carga (fechamento, promoção), o banco ganha fôlego; quando esvazia, respira — sem você pagar por capacidade sobrando.

- Arquivos fora do banco (S3): o ERP consulta dados no banco e busca arquivos no S3. Isso evita travar o banco com PDFs/XMLs pesados — tudo fica mais fluido.

### Exemplo do dia a dia:
- Chegaram 500 pedidos entre 11h e 14h. Cada pedido dispara uma Lambda que valida e grava no Aurora; os XMLs são jogados no S3. O sistema não engasga, porque escala sozinho. Às 18h, o movimento cai — e o custo cai junto.

### Por que isso faz sentido para o financeiro?

- Troca custo fixo por variável: paga-se pelo uso real (processamento e armazenamento), não por “máquina ligada”.

- Menos risco de parada cara: serviços gerenciados com alta disponibilidade e backups automáticos.

- Visibilidade: é fácil ver quem/qual área está gerando consumo (por tags e métricas) e ajustar políticas (ex.: mover arquivos antigos para camadas mais baratas).

Em uma frase:
Com S3, Lambda e Aurora Serverless, a Abstergo sai do peso morto (servidor ocioso, disco cheio) e entra num modelo leve, elástico e previsível, mantendo o ERP como está — só que mais rápido, mais barato e com menos dor de cabeça.
---

## 📈 Próximos Passos (rápido start)
1. Criar *buckets* no **S3** com **Intelligent‑Tiering** e **Lifecycle**.  
2. Publicar **Lambda Function URL** para as primeiras APIs de negócio.  
3. Provisionar **Aurora Serverless v2** e migrar dados gradualmente.  
4. Habilitar métricas e *budgets* para visibilidade de custos (FinOps básico).

---

## 📞 Contato
**Reginaldo Junior**  
GitHub: https://github.com/reginaldojr-dev  
LinkedIn: https://www.linkedin.com/in/reginaldo-junior-175148188/
