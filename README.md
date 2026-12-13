# nutricrewai
Projeto usando CrewAI.

## API de análise

Use Python 3.12 e preencha as credenciais e os modelos no arquivo local
`.env`, com base em `.env.example`. O modelo de nutrição usa
`GROQ_NUTRITION_MODEL`, com o modelo de visão como padrão quando o campo
está vazio.

```sh
uv sync --locked --python 3.12
uv run --locked python -m uvicorn app.api:app
```

Abra [a documentação interativa](http://127.0.0.1:8000/docs) para testar
`POST /api/v1/analisar`. Envie o arquivo no campo `imagem` e, se houver,
repita o campo `observacoes` para cada objetivo ou restrição. O endpoint
aceita JPEG e PNG de até 5 MiB e 25 megapixels. A resposta contém
`status`, `descricao` e `relatorio`.

Os testes da API exercitam o endpoint com um executor simulado. Execute
`uv run --locked python -m pytest` na raiz do projeto.

## Interface Streamlit

Mantenha o Uvicorn rodando e, em outro terminal na raiz do projeto, execute:

```sh
uv run --locked python -m streamlit run app.py
```

A interface usa a API em `http://127.0.0.1:8000`. Para outro endereço,
configure `NUTRICREW_API_URL` no `.env`. Na página **Carregar imagem**,
selecione uma foto e as observações e clique em **Analisar refeição**.
Quando houver relatório, o botão **Baixar análise** salva o texto em Markdown.

## Próxima etapa — 05: otimização e interface visual

**Status: planejada (12/12/2026).** A integração Streamlit/API está implementada; a próxima etapa prioriza a classificação qualitativa dos alimentos por impacto sobre os objetivos e restrições do usuário, com foto original, ranking visual, recomendações concisas e observabilidade do consumo de tokens.

Sem segmentação da imagem ou chamadas adicionais de IA para a visualização. Consulte o [plano de implementação e critérios de aceite da etapa 05](docs/ETAPA_05_OTIMIZACAO_E_INTERFACE_VISUAL.md).

## Roadmap — evoluções futuras

**Prioridade: concluir e validar a versão atual e a etapa 05 antes de ampliar o escopo.**

As ideias de integração entre alimentação, objetivos pessoais e ficha de treinamento, bem como a hipótese comercial Nutri Virtual, parcerias com academias e benchmarking de concorrentes, estão registradas no [roadmap de evoluções futuras](docs/ROADMAP_EVOLUCOES_FUTURAS.md). São propostas para avaliação posterior, não funcionalidades implementadas.
