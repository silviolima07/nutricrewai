# Roadmap de evoluções futuras — NutriCrewAI / Nutri Virtual

**Registro: 13/12/2026. Status: ideias e hipóteses para avaliação futura, não implementadas.**

## 1. Decisão de prioridade

Concluir primeiro a versão atual do NutriCrewAI, incluindo a [etapa 05 — otimização e interface visual](ETAPA_05_OTIMIZACAO_E_INTERFACE_VISUAL.md), testes, documentação e validação do fluxo ponta a ponta. Preservar o escopo atual. Não iniciar as evoluções abaixo antes da conclusão e validação da versão atual; não contratar infraestrutura comercial antecipadamente.

Manter a proposta educativa, referências nutricionais verificáveis, indicação das limitações da análise e aviso de que não substitui avaliação por profissional de saúde. Otimizar tokens, monitorar consumo e preservar o relatório e a interface já planejados.

## 2. Evoluções propostas (numeração indicativa)

| Versão proposta | Escopo futuro |
| --- | --- |
| V1.0 | Concluir e validar a aplicação atual de análise de refeições por fotografia. |
| V1.1 | Perfil e objetivos do usuário: manutenção de peso, redução de peso, hipertrofia, condicionamento; revisar o que já existe nas observações da versão atual. |
| V1.2 | Importação da ficha de treino fornecida pelo professor, por foto ou PDF, com confirmação e edição pelo usuário. |
| V1.3 | Relacionar informações educativas da refeição ao objetivo e à rotina de treino. |
| V1.4 | Histórico alimentar e de atividades, acompanhamento semanal e relatórios. |
| V1.5 | Jornada individual, avatar, níveis e conquistas por hábitos (gamificação). |
| V1.6 | Cartões de conquistas e compartilhamento social voluntário. |
| V2.0 | Avaliar plataforma comercial centralizada, nome de produto Nutri Virtual e parceria com academias. |
| V2.x ou posterior | Avaliar comunidade e desafios coletivos após validação individual. |

A numeração é uma proposta de roadmap, não representa releases publicados nem compromissos de implementação.

## 3. Integração entre alimentação, treinamento e objetivos

- Importar a ficha existente do aluno, sem gerar ou substituir a prescrição de exercícios do profissional.
- Extrair programação semanal, exercícios, séries, repetições, duração, intensidade e dias de descanso quando disponíveis. Solicitar confirmação quando o documento estiver ilegível, incompleto ou ambíguo.
- Registrar o treino planejado e, opcionalmente, o efetivamente realizado. Permitir atualização da ficha.
- Considerar o objetivo informado, a fotografia da refeição, porções confirmadas, horários e histórico disponível.
- Fornecer explicações educativas sobre nutrientes, energia, hidratação, recuperação e equilíbrio alimentar, sem concluir que uma refeição isolada determina o sucesso do objetivo.
- Não inferir necessidades calóricas precisas apenas pelo grupo muscular treinado, nem prometer estimativas exatas de calorias a partir de fotografias.
- A mesma refeição pode receber explicações diferentes conforme o objetivo. Exemplo: arroz, feijão, frango e salada em um dia de treino de pernas; discutir a função geral dos carboidratos, proteínas e fibras, deixando explícito o que não é possível avaliar sem as porções e o contexto alimentar completo.

## 4. Arquitetura a avaliar

Reaproveitar a API, interface Streamlit, fluxo de visão e análise nutricional existentes. Avaliar responsabilidades de visão, composição de alimentos, interpretação de treino, contexto, validação e relatório. Não criar um agente ou chamada de LLM para cada responsabilidade automaticamente: preferir regras e consultas determinísticas quando suficientes.

Processar uma ficha de treino apenas quando cadastrada ou alterada, guardar a estrutura validada e reutilizá-la. Enviar somente o contexto necessário à análise, medir latência, tokens e custo por solicitação. Consultar fontes como TBCA/USP, TACO/UNICAMP e Guia Alimentar para a População Brasileira, verificando licenças e adequação dos dados e registrando referências no relatório.

## 5. Hipótese comercial: Nutri Virtual

Nome comercial provisório, sujeito à pesquisa de marca e domínio. Produto educativo de acompanhamento alimentar associado à rotina de exercícios, complementar ao trabalho de professores de educação física e nutricionistas.

Modelo B2B2C: academias como parceiras de distribuição, alunos como usuários finais. Alternativas a validar:
- comissão recorrente por assinaturas ativas, com QR code/link de indicação exclusivo;
- licenciamento mensal para a academia oferecer o benefício aos alunos;
- inclusão do produto em um plano premium da academia.

Hipóteses iniciais de preço: R$ 19,90/mês e comissão de 20%, sem compromisso. Testar disposição de pagar, retenção, custo das APIs, taxas, impostos, suporte e margem real. Não presumir que as academias aceitarão o modelo ou que haverá determinada conversão.

Hospedagem futura: avaliar VPS centralizada, PostgreSQL, autenticação, controle de acesso, pagamentos, limites de utilização, backups externos, recuperação, painel administrativo e atribuição de comissões. Não contratar VPS para o produto antes de validar demanda e capacidade.

## 6. Benchmarking e validação comercial

Pesquisar e testar concorrentes antes de investir em expansão: Orvya (https://orvya.app/), SnapNutri (https://www.snapnutri.ai/), Wellmi (https://wellmi.com.br/), Guia da Nutri (https://guiadanutri.com/aplicativo/), Kyrey (https://kyrey.com.br/) e Hexis (https://hexis.live/athlete-app). A pesquisa exploratória de 13/12/2026 identificou ofertas de análise por foto, treino e parcerias comerciais; funcionalidades anunciadas ainda precisam de verificação prática. Não pressupor exclusividade da integração treino/alimentação.

Comparar as mesmas refeições com ingredientes e porções conhecidos, reconhecimento de alimentos, estimativas, fontes, clareza, custo, tempo de resposta, acessibilidade e integração com treinos. Avaliar também preços, limites e modelo comercial dos concorrentes.

Piloto sugerido após a versão atual concluída: uma academia em São José dos Campos, cerca de 20 adultos voluntários por 30 dias, mediante consentimento e condições adequadas de privacidade. Medir satisfação, frequência de uso, custo por análise, disposição de pagar e interesse da academia. Números apenas ilustrativos.

## 7. Segurança, privacidade e responsabilidade profissional

- Validar o conteúdo e os limites de atuação com nutricionista e, para informações sobre treino, profissional de educação física.
- Não prescrever dietas, exercícios ou tratamentos, diagnosticar doenças, identificar alergênicos com segurança por foto ou prometer emagrecimento.
- Explicitar incertezas de reconhecimento e estimativas de porções. Não classificar alimentos de forma moralizante ou incentivar restrições indevidas.
- Tratar informações de saúde como dados sensíveis quando aplicável. Definir base legal, transparência, minimização, retenção, exclusão/exportação, segurança e regras de uso de provedores externos antes do piloto.
- Academias não devem acessar histórico alimentar, objetivos de saúde, fotos ou informações sensíveis individuais para calcular comissões. Disponibilizar apenas informações comerciais estritamente necessárias, preferencialmente agregadas.
- Manter aviso no final dos relatórios: informações educativas, não substituem avaliação e orientação de profissional habilitado.

## 8. Critério para retomar este roadmap

Concluir a versão atual, validar seus testes e documentar pendências. Somente então revisar as prioridades futuras, começando por benchmarking e validação com usuários/profissionais antes de ampliar o escopo. Nenhuma funcionalidade futura foi implementada por este registro.

## 9. Gamificação da jornada e compartilhamento social

**Registro: 13/12/2026. Status: proposta futura, não implementada.** Preservar a prioridade da V1.0 e da etapa 05. A numeração abaixo é indicativa e deverá ser conciliada com as demais evoluções.

### 9.1. Experiência centrada no usuário

Pensar no Nutri Virtual como um sistema de acompanhamento contínuo, não apenas como uma ferramenta de análise de refeições. Adotar a perspectiva de quem usa o produto: por que retornar, o que gostaria de acompanhar e como perceber valor ao longo do tempo? Validar hipóteses com usuários, protótipos e testes de usabilidade antes de ampliar o escopo.

### 9.2. Jornada individual e avatar

- Permitir escolher objetivo pessoal, avatar e periodicidade de acompanhamento (por exemplo, semanal, quinzenal ou mensal), com possibilidade de alteração.
- Registrar a evolução ao longo do tempo, incluindo peso apenas se a pessoa desejar, metas de hábitos e atividades adequadas ao seu contexto. Mostrar histórico e tendências com explicações sobre oscilações naturais.
- Representar a jornada por degraus, níveis, medalhas, pontos de experiência e elementos visuais do avatar desbloqueáveis. Exemplos de níveis: Iniciante, Explorador, Determinado, Persistente e Conquistador.
- Recompensar regularidade, aprendizado, reflexão, hábitos sustentáveis e retomada da rotina, nunca velocidade ou magnitude do emagrecimento, restrição calórica ou comparação corporal. A aparência física do avatar não deve se tornar mais ou menos valorizada conforme o peso.
- Oferecer feedback acolhedor, sem punições, perda de conquistas ou mensagens culpabilizantes quando a pessoa não alcançar uma meta. Permitir pausas e desativação da gamificação e do acompanhamento de peso.
- Exemplo: após quatro semanas de acompanhamento, liberar uma medalha de dedicação e um novo acessório do avatar, independentemente de oscilações no peso. Metas de saúde devem ser individualizadas e, quando necessário, acordadas com profissional habilitado.

### 9.3. Conquistas compartilháveis

- Ao desbloquear uma conquista, oferecer um cartão visual personalizado com avatar (opcional), título, mensagem positiva, marca Nutri Virtual e, quando disponível, link público do produto.
- Permitir pré-visualização, edição e escolha do que compartilhar. Exemplo: “30 dias de dedicação — pequenas escolhas, grandes transformações”.
- Facilitar compartilhamento voluntário em LinkedIn, Facebook, X/Twitter, WhatsApp e Instagram, por mecanismos compatíveis com cada plataforma (link, imagem exportável ou compartilhamento nativo quando disponível). Nunca publicar automaticamente.
- Por padrão não incluir peso, medidas, diagnóstico, fotos de refeições ou outros dados pessoais de saúde. Não expor identificadores ou links que permitam acessar o histórico privado.
- Hipótese comercial: a celebração das conquistas pode melhorar engajamento, retenção e aquisição orgânica por indicação (viral loop). Validar esse efeito; não presumir crescimento.

### 9.4. Comunidade — hipótese posterior

Começar pelo acompanhamento individual. Em uma fase posterior, avaliar relatos de usuários que autorizem expressamente o compartilhamento, desafios coletivos de hábitos e exemplos de persistência. Evitar rankings de emagrecimento, comparação de corpos e divulgação de dados sensíveis. Definir moderação, consentimento, possibilidade de retirada e proteção de dados antes de qualquer recurso comunitário.

### 9.5. Implementação e avaliação

- Reutilizar o histórico e o perfil previstos nas V1.1 e V1.4. Avaliar tabelas de jornada, check-ins, conquistas, eventos de desbloqueio e preferências de privacidade; regras determinísticas e idempotentes para pontuação e progressão.
- Gerar cartões com Python/Pillow ou tecnologia equivalente, sem chamadas adicionais a LLM para medalhas, níveis ou renderização. Usar IA apenas quando houver benefício demonstrável, mantendo observabilidade de tokens.
- Critérios iniciais de aceite: escolher avatar e frequência; registrar check-in opcional; desbloquear conquista por hábito; preservar conquistas após uma pausa; exportar cartão sem dados sensíveis por padrão; confirmar qualquer compartilhamento; desativar o recurso.
- Avaliar retenção, frequência voluntária de retorno, satisfação, compartilhamentos opt-in, custo e possíveis efeitos adversos (pressão, culpa, comparação). Revisar com profissionais e usuários antes do lançamento.
- Hipótese de sequência: V1.5 — jornada individual e gamificação; V1.6 — cartões e compartilhamento; V2.x ou posterior — comunidade, condicionada à validação da experiência individual. Manter a V2.0 comercial já proposta, sem compromisso com a numeração.

