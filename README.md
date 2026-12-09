# 📋 Case A3 (Lean / PDCA) — Eliminação de Retrabalho na Geração de TAGs de Engenharia

> **Artefato de Melhoria Contínua (Portfólio Higienizado):** Relatório A3 completo documentando o diagnóstico no Gemba, cronometragem antes/depois, análise de causa raiz (Ishikawa + 5 Porquês), contramedidas (*Estabilizar → Padronizar → Automatizar*) e padronização do fluxo de geração de TAGs sobre plantas AutoCAD (`.DXF`).  
> 📄 **Versão pronta para impressão (1 página paisagem):** [`Case_A3_Geracao_TAGs_Fernando.pdf`](./Case_A3_Geracao_TAGs_Fernando.pdf)  
> 💻 **Implementação técnica associada:** [`Automacao_Gerador_TAGs_DXF`](https://github.com/fernando-b-oliveira/Automacao_Gerador_TAGs_DXF)

---

## 1. Contexto & Problema
Na catalogação técnica de ativos e ramais em engenharia, cada Ordem de Serviço (PDF/imagem) exigia abertura manual de plantas pesadas no AutoCAD para localizar a rua, conferir o setor geográfico e digitar a nomenclatura da TAG técnica. O ciclo manual consumia **12 a 15 minutos por documento** (**~15 a 20 horas/mês** em demanda regular) e expunha o processo a erros de digitação e alocação incorreta de setor.

## 2. Condição Atual (Cronometragem do Fluxo Manual)

| Etapa do Processo Manual (Antes) | Tempo Medido | Desperdício Lean |
| :--- | :---: | :--- |
| Abrir PDF/OS e transcrever endereço manualmente | 2–3 min | Processamento excessivo |
| Abrir planta pesada no AutoCAD e localizar rua visualmente | 6–8 min | Espera / Movimentação |
| Conferir polígono do setor e tabela de siglas em planilha | 2–3 min | Processamento excessivo |
| Montar código da TAG e revisar digitação | 2 min | Defeito / Retrabalho |
| **Tempo de Ciclo Total (Estado Atual)** | **12–15 min/doc** | **~15–20 h/mês** |

```mermaid
flowchart LR
    A["OS em PDF (2-3 min)"] --> B["Abrir AutoCAD + Busca Visual (6-8 min)"]
    B --> C["Conferir Setor em Planilha (2-3 min)"]
    C --> D["Digitar e Revisar TAG (2 min)"]
    D --> E["Total: 12-15 min/doc + risco de erro"]
```

## 3. Meta
- Reduzir o tempo de ciclo por documento em **>95%** (de 12–15 min para <10 segundos).
- Eliminar erros manuais de classificação de setor e formatação de sigla (**Poka-Yoke**).
- Preservar integralmente os arquivos originais de projeto (modo estritamente somente-leitura).

## 4. Análise de Causa Raiz (Ishikawa 6M + 5 Porquês)
- **Método:** regra de nomenclatura dispersa em planilhas sem validação padronizada.
- **Software/Máquina:** dependência de abrir o AutoCAD completo apenas para consulta visual.
- **Entrada (Material):** PDFs escaneados com ruído exigindo leitura manual.
- **Medição:** inexistência de conferência geométrica automática entre rua e polígono do setor.
- **Causa Raiz (5 Porquês):** ausência de regra unificada de nomenclatura combinada a verificação geométrica determinística (ponto-em-polígono).

## 5. Contramedidas (Estabilizar → Padronizar → Automatizar)
1. **Estabilizar (5S de Dados):** consolidação da regra oficial `[EQUIP]-[SETOR]-[ID]` e saneamento da tabela de setores.
2. **Padronizar (Trabalho Padrão):** especificação formal (`SPEC`) e tabela de casos de aceite (`Entrada → TAG Esperada`).
3. **Prevenir Erros (Poka-Yoke Digital):** leitura estritamente *read-only* do `.DXF` e validação automática contra base oficial.
4. **Automatizar (pós-padrão):** extração de endereço via OCR (`PyMuPDF/PaddleOCR`) e cruzamento geométrico analítico (`ezdxf`) em modo *headless*.

```mermaid
flowchart LR
    A["OS em PDF"] --> B["OCR + Validação Poka-Yoke"]
    B --> C["Matching Analítico Ponto-em-Polígono (.DXF read-only)"]
    C --> D["TAG Padronizada (<3s/doc)"]
```

## 6. Resultados Verificados (Check)
- **Tempo de ciclo:** **12–15 min → <3 segundos por documento** (cronometragem comparativa de documentos de referência antes/depois).
- **Capacidade liberada:** **~15 a 20 horas/mês** redirecionadas para atividades técnicas de engenharia.
- **Qualidade:** zero erros de formatação ou classificação de setor nos casos de aceite validados.

## 7. Padronização & Governança (Act / PDCA)
- Regras de setor mantidas em configuração isolada (sem editar código a cada mudança de planta).
- Arquivos `.DXF` originais nunca são sobrescritos (execução *read-only*).
- Auditoria periódica de exceções de leitura OCR para alimentar novos ciclos PDCA.
