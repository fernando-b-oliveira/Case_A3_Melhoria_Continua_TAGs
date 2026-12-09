# 📋 Case A3 (Lean / PDCA) — Eliminação de Retrabalho na Geração de TAGs de Engenharia

> **Artefato de Melhoria Contínua (Portfólio Higienizado):** Relatório A3 completo documentando o diagnóstico no Gemba, cronometragem por etapa, análise de causa raiz (Ishikawa + 5 Porquês), contramedidas (*Estabilizar → Padronizar → Automatizar*) e padronização do fluxo de geração de TAGs sobre plantas AutoCAD (`.DXF`).  
> 📄 **Versão pronta para impressão (1 página paisagem):** [`Case_A3_Geracao_TAGs_Fernando.pdf`](./Case_A3_Geracao_TAGs_Fernando.pdf)  
> 💻 **Implementação técnica associada:** [`Automacao_Gerador_TAGs_DXF`](https://github.com/fernando-b-oliveira/Automacao_Gerador_TAGs_DXF)

---

## 1. Contexto & Problema
Na catalogação técnica de ativos em engenharia, cada Ordem de Serviço (PDF/imagem) exigia abertura manual de plantas pesadas no AutoCAD para localizar a rua, conferir o setor geográfico e digitar a TAG técnica. Com volume médio de **70 a 90 documentos/mês** e ciclo manual de **12 a 15 minutos/doc**, o processo consumia **~15 a 20 horas/mês** e apresentava risco recorrente de erro de digitação ou alocação incorreta de setor.

## 2. Condição Atual (Cronometragem por Etapa)

| Etapa do Processo Manual (Antes) | Tempo Medido | Desperdício Lean |
| :--- | :---: | :--- |
| Abrir PDF/OS e transcrever endereço manualmente | 2–3 min | Processamento excessivo |
| Abrir planta pesada no AutoCAD e localizar rua visualmente | 6–7 min | Espera / Movimentação |
| Conferir polígono do setor e tabela de siglas em planilha | 2–3 min | Processamento excessivo |
| Montar código da TAG e revisar digitação | 2 min | Defeito / Retrabalho |
| **Tempo de Ciclo Total (Estado Atual)** | **12–15 min/doc** | **~15–20 h/mês (70–90 docs)** |

```mermaid
flowchart LR
    A["OS em PDF (2-3 min)"] --> B["Abrir AutoCAD + Busca Visual (6-7 min)"]
    B --> C["Conferir Setor em Planilha (2-3 min)"]
    C --> D["Digitar e Revisar TAG (2 min)"]
    D --> E["Total: 12-15 min/doc (~15-20 h/mês)"]
```

## 3. Meta
- Reduzir o tempo de ciclo total por documento (incluindo conferência) em **>95%**.
- Eliminar erros manuais de classificação de setor e formatação de sigla (**Poka-Yoke**).
- Preservar integralmente os arquivos originais de projeto (modo estritamente somente-leitura).

## 4. Análise de Causa Raiz (Ishikawa 6M + 5 Porquês)
- **Método:** regra de nomenclatura dispersa em planilhas sem validação padronizada.
- **Software/Máquina:** dependência de abrir o AutoCAD completo apenas para consulta visual.
- **Entrada (Material):** PDFs escaneados com ruído exigindo leitura manual.
- **Medição:** inexistência de conferência geométrica automática entre rua e polígono do setor.
- **Causa Raiz (5 Porquês):** ausência de regra unificada de nomenclatura combinada a verificação geométrica determinística (ponto-em-polígono).

## 5. Contramedidas (Estabilizar → Padronizar → Automatizar)
1. **Estabilizar (Saneamento da Base):** consolidação da regra oficial `[EQUIP]-[SETOR]-[ID]` e saneamento da tabela de setores.
2. **Padronizar (Trabalho Padrão):** especificação formal (`SPEC`) e tabela de casos de aceite (`Entrada → TAG Esperada`).
3. **Prevenir Erros (Poka-Yoke Digital):** leitura estritamente *read-only* do `.DXF` e validação automática contra base oficial.
4. **Automatizar (pós-padrão):** extração de endereço via OCR (`PyMuPDF/PaddleOCR`) e cruzamento geométrico analítico (`ezdxf`) em modo *headless*.

## 6. Resultados Verificados (Check)
- **Tempo de processamento (máquina):** **<3 segundos/documento**.
- **Tempo de ciclo total (com conferência visual rápida):** **~15–20 segundos/documento** (frente a 12–15 min no método manual).
- **Capacidade liberada:** **~15 a 20 horas/mês** (faixa típica para 70–90 docs/mês; intervalo teórico de 14–22 h/mês) redirecionadas para engenharia.
- **Tratamento de exceções:** documentos escaneados com baixa legibilidade no OCR são sinalizados para conferência humana, evitando classificação incorreta silenciosa.

## 7. Padronização & Governança (Act / PDCA)
- Regras de setor mantidas em configuração isolada (sem editar código a cada mudança de planta).
- Arquivos `.DXF` originais nunca são sobrescritos (execução *read-only*).
- Auditoria periódica da taxa de exceções de leitura OCR para alimentar novos ciclos PDCA.
