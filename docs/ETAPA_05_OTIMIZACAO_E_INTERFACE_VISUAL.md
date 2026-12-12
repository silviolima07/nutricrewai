# Etapa 05 — Otimização e interface visual orientada por impacto

**Data:** 12/12/2026  
**Status:** Planejada, decisão aprovada; implementação pendente.  
**Versão-alvo:** 1.0. Complementa a etapa 5 de qualidade descrita em [ESCOPO_V1.md](ESCOPO_V1.md).

## Contexto e objetivo

A integração Streamlit → FastAPI → LangGraph → visão → CrewAI já está implementada na main. Em teste local relatado pelo usuário, uma fotografia foi analisada com sucesso, mas novas análises esbarraram em um limite de serviço/tokens. A etapa e o provedor responsáveis ainda não foram confirmados por logs.

Evoluir de um relatório nutricional longo para uma experiência visual de apoio à decisão, com menor consumo de tokens. Cenário de uso: uma pessoa sai da academia, vai a um restaurante, fotografa o prato ou sanduíche e seleciona seu objetivo (por exemplo, emagrecer). Em poucos segundos de leitura, deve entender quais alimentos merecem maior atenção e quais ajustes considerar, sem ler um relatório extenso. A latência de processamento deverá ser medida, sem promessa de tempo.

## Decisões de escopo

- Preservar fotografia original, arquitetura API-first, LangGraph, Groq Vision com fallback OpenRouter e CrewAI nutricional.
- Exibir uma tabela/ranking visual com todos os alimentos identificados, ordenados por prioridade em relação aos objetivos e restrições selecionados.
- Usar barras qualitativas, cores e rótulos textuais (não apenas cores); não apresentar percentuais, pontuações ou calorias fictícias.
- Explicar e recomendar principalmente os itens de maior impacto; agrupar ou citar brevemente os demais. Não repetir uma descrição extensa de cada alimento.
- Priorizar restrições alimentares e alertas de segurança antes de objetivos de estilo de vida.
- Não delimitar, segmentar ou anotar alimentos na fotografia. Não adicionar agentes, modelos ou chamadas de IA para renderização visual. O Streamlit gera tabelas e barras deterministicamente a partir dos dados.
- Não exigir novo cadastro, histórico, aplicativo mobile ou banco de dados nesta etapa.

## Classificação contextual

| Prioridade | Significado |
| --- | --- |
| Crítico / alerta | Possível conflito relevante com restrição ou alergia; distinguir confirmado, suspeito e desconhecido. |
| Alto | Potencial impacto negativo relevante para o objetivo. |
| Moderado | Atenção condicionada à porção, preparo ou contexto. |
| Baixo | Menor preocupação relativa ao objetivo, podendo ser favorável. |

A classificação é qualitativa, específica ao objetivo e ao prato, não um juízo universal sobre o alimento. Em múltiplos objetivos, preservar o contexto de cada avaliação, ordenar alertas primeiro e destacar conflitos. Não interpretar ausência visual como ausência de alérgenos. Não inferir porções exatas, ingredientes ocultos ou calorias com precisão; solicitar confirmação quando necessário. Emagrecimento não implica que carboidratos ou gorduras sejam proibidos.

### Exemplo ilustrativo

Objetivo: emagrecer. Foto original de arroz, feijão, linguiça, batata frita e salada.

| Alimento | Impacto | Recomendação prioritária |
| --- | --- | --- |
| Batata frita | Alto | Considerar batata assada; fritura pode aumentar a densidade calórica. |
| Linguiça | Alto | Considerar proteína mais magra. |
| Arroz | Moderado | Avaliar tamanho da porção. |
| Feijão | Baixo | Sem ajuste prioritário no exemplo. |
| Salada | Baixo | Sem ajuste prioritário no exemplo. |

Exemplo qualitativo, não avaliação de uma fotografia real. Para intolerância à lactose, um purê com possível leite deve receber alerta e orientação para confirmar ingredientes; não declarar presença ou ausência sem evidência. Incluir aviso de que a análise é informativa e não substitui avaliação profissional.

## Plano técnico

1. **Observabilidade:** instrumentar visão e nutrição separadamente com ID de requisição, provedor, modelo, latência, tokens de entrada/saída/total quando disponíveis, motivo de encerramento, fallback e código/categoria de erro. Diferenciar 429, limites de requisições/tokens por janela e falta de créditos quando a API informar; nunca registrar chaves, imagem ou observações sensíveis. Identificar etapa da falha e retornar mensagem controlada.
2. **Prompts e limites:** externalizar templates, remover exemplo extenso e exigência indiscriminada de vitaminas/calorias/benefícios. Solicitar identificação objetiva na visão e avaliação contextual estruturada na nutrição. Tornar limites configuráveis no .env e documentar em .env.example. Hipótese inicial a testar: 250 tokens de saída para cada provedor de visão (hoje 700 Groq e 4096 OpenRouter) e 500 para nutrição (hoje 1600), ajustando conforme completude e truncamento. Considerar redimensionamento de imagens somente após validar qualidade e impacto no consumo.
3. **Contrato estruturado:** propor saída JSON validada com objetivos/restrições, itens identificados, prioridade qualitativa, objetivo relacionado, motivo e recomendação concisos quando relevantes, alertas/incertezas e resumo curto. Validar schema, tratar truncamento e evitar retries ilimitados. Manter comportamento sem alimentos e compatibilidade do endpoint/relatório baixável, ou versionar explicitamente eventual mudança incompatível.
4. **Streamlit:** preservar foto original e apresentar ranking/tabela visual responsiva, rótulos e barras categóricas (crítico, alto, moderado, baixo), recomendações prioritárias e aviso informativo. Detalhes secundários opcionais, sem duplicação da lista. A renderização não usa LLM.
5. **Validação:** medir consumo real e latência antes/depois com imagens comparáveis, testar respostas válidas e falhas simuladas, executar ao menos cinco análises consecutivas com fotos distintas e registrar resultados, sem prometer que as cotas gratuitas comportarão qualquer volume.

## Critérios de aceite

- [ ] Identificar no log qual etapa, provedor e modelo falhou, inclusive fallback da visão; registrar uso quando disponível.
- [ ] Prompts e limites configuráveis; resposta estruturada válida, sem truncamento nos cenários de teste.
- [ ] Foto original e ranking visual legível em desktop e tela estreita; prioridade ordenada e compreensível sem relatório longo.
- [ ] Recomendações detalham os itens mais relevantes, citam brevemente os demais e mudam conforme os objetivos.
- [ ] Alertas de restrições não são omitidos para economizar tokens; incertezas e limitações da fotografia estão explícitas.
- [ ] Nenhuma chamada de IA adicional para gráficos, tabelas ou localização dos alimentos.
- [ ] Imagem sem alimentos, fallback, falhas de cota, JSON inválido, múltiplos objetivos e ausência de informação sobre ingredientes cobertos por testes.
- [ ] Medir consumo antes/depois e documentar cinco tentativas consecutivas, seus resultados e eventuais bloqueios externos.
- [ ] Atualizar README, instruções de configuração e testes; preservar funcionalidades existentes ou documentar migração.

**Resultado esperado:** menos texto repetitivo, menor consumo de tokens quando possível e informação visual acionável, preservando segurança e clareza. A etapa só será considerada concluída após implementação e validação.

## Complemento de escopo — Referências nutricionais verificáveis (12/12/2026)

Incluir no rodapé da interface de resultados e no relatório baixável uma seção fixa e discreta **Consulte calorias e nutrientes dos alimentos**:

- Referência principal: [TBCA — Tabela Brasileira de Composição de Alimentos (USP)](https://www.tbca.net.br/base-dados/composicao_alimentos.php), com busca pelo nome do alimento, preparo, composição por 100 g e medidas caseiras.
- Referência complementar: [TACO — Tabela Brasileira de Composição de Alimentos (NEPA/UNICAMP)](https://nepa.unicamp.br/publicacoes/).

Os links serão constantes da aplicação, não URLs geradas pelo LLM. Não requerem RAG, agente adicional, consulta automática ou tokens de IA. Nesta etapa, as tabelas são referências para consulta independente, não fontes automaticamente consultadas pelo agente; não alegar que uma recomendação específica foi verificada nelas quando não foi. Não copiar a base de dados ou comercializar seu conteúdo sem verificar as condições de uso. Não inferir calorias da porção fotografada sem peso e composição conhecidos.

Critérios adicionais de aceite:

- [ ] Links acadêmicos clicáveis no Streamlit e preservados no relatório baixável.
- [ ] Links fixos renderizados sem chamadas extras de IA.
- [ ] Diferenciar a classificação qualitativa do modelo dos valores de referência por peso e modo de preparo; informar que as tabelas são para consulta independente.

## Aviso profissional obrigatório — última linha do relatório

A análise do NutriCrewAI é uma orientação informativa gerada por IA a partir dos alimentos visíveis e dos objetivos/restrições informados. Não é diagnóstico, prescrição de dieta ou substituto da avaliação individual por profissional habilitado. O usuário deve avaliar criticamente as sugestões e buscar confirmação profissional, especialmente em caso de alergias, intolerâncias ou condições de saúde.

Texto fixo obrigatório, após as referências nutricionais, como última linha de toda análise nutricional exibida no Streamlit e do relatório baixável:

> Esta análise é informativa, foi gerada por inteligência artificial e não substitui a avaliação de um profissional de saúde. Confirme as orientações com um nutricionista e, em caso de dúvidas, consulte um profissional habilitado.

O aviso será inserido deterministicamente pela aplicação, não dependerá do texto gerado pelo modelo e não consumirá tokens adicionais. Não substitui alertas específicos sobre riscos ou ingredientes incertos.

- [ ] Testar que o aviso está presente na última linha da análise exibida e do relatório baixável, inclusive quando a resposta do modelo não o inclui.
