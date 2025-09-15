# 📊 Gestão Financeira com Dashboards e Insights

Este projeto foi desenvolvido para integrar e analisar **dados financeiros de contratos, notas fiscais (NFS-e) e boletos bancários**, gerando **dashboards e insights automáticos** que facilitam a tomada de decisão no ambiente empresarial.

---

## 💡 Objetivo
O principal objetivo é **agilizar a gestão financeira** das empresas, centralizando informações que normalmente ficam dispersas em planilhas, PDFs e sistemas diferentes.  
Com este projeto, é possível:

- Ter **visão consolidada** de contratos, notas fiscais e boletos em um só lugar.  
- Antecipar **riscos financeiros**, como boletos próximos do vencimento ou em atraso.  
- Obter **relatórios automáticos** de notas fiscais emitidas e contratos a vencer.  
- Usar **Machine Learning** para prever atrasos em boletos, auxiliando na gestão de fluxo de caixa.  

---

## 🛠️ Como Funciona
1. **Leitura dos Dados**  
   - Contratos e NFS-e são importados em CSV.  
   - Boletos são lidos diretamente de arquivos PDF com extração automática de informações como valor, vencimento e status.  

2. **Tratamento e Padronização**  
   - Datas, valores e status são tratados para padronizar os dados e evitar erros de análise.  

3. **Análise e Modelagem**  
   - São criadas **features financeiras** (valor, dias até vencimento, status).  
   - Um modelo de **Machine Learning (Random Forest)** é treinado para prever atraso em pagamentos.  

4. **Geração de Insights**  
   O sistema gera automaticamente insights como:  
   - Contratos próximos ao vencimento.  
   - Boletos que vencem na semana.  
   - Total de notas fiscais emitidas no mês.  
   - Notas fiscais pendentes de pagamento.  

5. **Exportação**  
   Todos os resultados (insights, dados extraídos, modelo treinado) são salvos em CSV e arquivos reutilizáveis.  

---

## 🚀 Benefícios Empresariais
- **Gestão proativa**: identifica riscos antes que virem problemas (ex.: boletos em atraso).  
- **Centralização da informação**: dados de diferentes fontes em um único painel.  
- **Redução de tempo**: automatiza tarefas que antes seriam manuais e repetitivas.  
- **Apoio à tomada de decisão**: dashboards claros e insights gerados em tempo real.  
- **Previsibilidade**: com o modelo de ML, a empresa pode prever inadimplência e planejar o fluxo de caixa com mais segurança.  

---

## 📂 Estrutura do Projeto
```
📂 data              # CSVs e PDFs de entrada
📂 outputs           # Resultados processados (insights, features, modelo treinado)
📂 notebooks         # Notebooks de análise
📂 src               # Código-fonte Python
```

---

## 📦 Tecnologias Utilizadas
- **Python 3**
- pandas  
- NumPy  
- matplotlib  
- scikit-learn  
- pdfplumber  

---


## 📈 Exemplo de Insights
- **Contrato 123** vence em 7 dias.  
- **5 notas fiscais** emitidas este mês (total R$ 25.000,00).  
- **3 boletos pendentes** de pagamento.  
- **Boleto 98765** vence em 2 dias (R$ 1.200,00).  

---


## Aviso ⚠️

Este projeto utiliza **dados fictícios e anonimizados**, criados apenas para fins de estudo e demonstração.  
Nenhuma informação real de clientes, contratos, boletos ou notas fiscais foi utilizada.  

O objetivo é apresentar um exemplo de análise de dados e geração de dashboards aplicáveis em um contexto empresarial,  
mas sem expor informações sensíveis ou que possam ferir a **LGPD (Lei Geral de Proteção de Dados)**.
