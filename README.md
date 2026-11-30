# FinConvert — Guia de implementação

## 1. Objetivo

Transformar o repositório [convert](https://github.com/SheltonFarias/convert) em uma plataforma de câmbio, simulação de investimentos e análise financeira. O produto complementa, em vez de duplicar, o aplicativo de finanças pessoais.

O desenvolvimento será manual: este guia especifica responsabilidades e resultados, não fornece implementações prontas.

### Escopo inicial (MVP)

- Conversor de moedas com cotações externas e histórico cambial.
- Simuladores de juros compostos e financiamento SAC/Price.
- Comparador de renda fixa (CDB, LCI/LCA e poupança, conforme regras aplicáveis).
- Dashboard de indicadores econômicos.
- Login e salvamento opcional de simulações.

Ações, FIIs e carteira de investimentos ficam para a segunda versão.

## 2. O que aproveitar, adaptar e criar

A classificação parte da descrição anterior do projeto convert (HTML, CSS, JavaScript e taxas fixas), não de uma auditoria atual dos arquivos. Antes de alterar, confira a implementação real e registre as divergências.

| Componente | Ação | Orientação |
|---|---|---|
| Repositório Git | Aproveitar | Preservar commits; criar branch de evolução e renomear para finconvert se desejar. |
| HTML e formulário atual | Adaptar | Usar como referência para componentes React. |
| CSS e identidade visual | Adaptar | Reutilizar estilos úteis, criando layout responsivo e consistente. |
| Função de conversão | Adaptar | Separar cálculo do DOM; receber valor e taxa como parâmetros. |
| Formatação monetária | Aproveitar/adaptar | Reutilizar se correta; padronizar com Intl.NumberFormat. |
| Taxas fixas | Substituir | Obter taxas de uma fonte externa, com data e tratamento de falhas. |
| Frontend React/TypeScript | Criar | Migrar gradualmente após refatorar o JS existente. |
| Backend financeiro | Criar | API REST para dados externos, cache e simulações salvas. |
| SecureAuth API | Adaptar (opcional) | Reaproveitar autenticação após revisar segurança e compatibilidade. |
| PostgreSQL e Prisma | Criar | Modelar dados financeiros e relacionamentos. |
| Simuladores e gráficos | Criar | Implementar cálculos, visualizações e testes. |

### Stack proposta

React, TypeScript, Vite, CSS Modules, React Router, Recharts e TanStack Query no frontend; Node.js, Express, TypeScript, Prisma e PostgreSQL no backend. Decimal.js para cálculos monetários que exigem precisão decimal. Vitest para testes. Docker opcional no desenvolvimento. Redis não é necessário no MVP.

## 3. Etapa 1 — Refatorar o projeto existente

**Objetivo:** consolidar JavaScript puro antes de migrar para React.

- [ ] Clonar o projeto, executar localmente e identificar arquivos de HTML, CSS e JS.
- [ ] Identificar onde ocorre a leitura do formulário, o cálculo e a atualização do DOM.
- [ ] Extrair uma função de conversão independente da interface.
- [ ] Validar entradas vazias, negativas, não numéricas e taxas inválidas.
- [ ] Permitir seleção de moeda de origem e destino, inclusive BRL.
- [ ] Consultar uma API de câmbio que permita uso no navegador, sem expor credenciais; se exigir chave privada, antecipar o backend.
- [ ] Mostrar carregamento, erro, fonte e horário da cotação; nunca substituir falhas por taxas inventadas.
- [ ] Testar conversão direta, inversa, mesma moeda e arredondamento.

**Concluído quando:** o conversor funciona com taxas externas e sua lógica pode ser testada sem acessar o DOM.

## 4. Etapa 2 — Banco de dados

**Aproveitar:** conhecimento de PostgreSQL/Prisma e, se compatível, o modelo de usuários da SecureAuth.

**Adaptar:** schema de autenticação e sessões somente se optar por incorporar a SecureAuth ao backend. Não duplicar usuários se usar um serviço de identidade separado.

**Criar:** schema financeiro e migrations. Começar apenas pelas tabelas do MVP.

| Tabela | Campos principais | Finalidade |
|---|---|---|
| users | id, email único, password_hash, created_at | Identidade, se autenticação local. |
| sessions | id, user_id, token_hash, expires_at, revoked_at | Sessões, se autenticação local. |
| currencies | code (PK), name | Catálogo ISO de moedas. |
| exchange_rates | id, base_code, quote_code, rate, observed_at, fetched_at, source | Histórico e cache cambial. |
| economic_indicators | id, code único, name, unit, frequency, source | Metadados de séries econômicas. |
| indicator_values | id, indicator_id, reference_date, value, fetched_at | Observações históricas. |
| simulations | id, user_id, type, inputs (JSONB), results (JSONB), formula_version, created_at | Simulações salvas e reproduzíveis. |

### Relacionamentos e regras

- Uma moeda pode aparecer em várias cotações como origem ou destino; ambas são chaves estrangeiras.
- Um indicador possui várias observações; uma observação pertence a um indicador.
- Um usuário possui várias simulações e sessões. Consultas privadas sempre filtram pelo usuário autenticado.
- Usar DECIMAL/NUMERIC para valores e taxas, com precisão definida conforme o domínio; não usar float para persistir dinheiro.
- Usar timestamps com fuso para cotações e datas de referência para séries econômicas.
- Criar restrição única para par de moedas + instante + fonte; para indicadores, indicador + data. Definir política de atualização quando a fonte revisar dados.
- Indexar consultas por par/data, indicador/data e usuário/data.

### Checklist

- [ ] Configurar PostgreSQL e Prisma; manter credenciais fora do Git.
- [ ] Desenhar relacionamentos e criar migration inicial.
- [ ] Criar seed com moedas e indicadores (não inventar cotações reais).
- [ ] Testar integridade referencial, duplicidade e consultas por período.
- [ ] Versionar migrations; não usar reset destrutivo em produção.

**Concluído quando:** o banco armazena e recupera dados históricos e simulações sem duplicidades indevidas.

## 5. Etapa 3 — Backend

### 5.1 Fundação (criar)

Configurar Node.js/Express com TypeScript, variáveis de ambiente, conexão Prisma, validação de entradas, tratamento centralizado de erros e logs sem informações sensíveis.

Organizar cada módulo em rotas (URL e método), controller (HTTP), service (regra de negócio), repository (persistência) e schemas (validação). Criar adaptadores para APIs externas, evitando dependência direta dos formatos dos provedores em toda a aplicação.

### 5.2 Câmbio (adaptar lógica e criar integração)

- Reaproveitar a lógica matemática validada na etapa 1; portar para TypeScript ou compartilhar em pacote puro.
- Criar serviço que consulta o provedor, normaliza a resposta e salva a cotação.
- Consultar cache antes de chamar a fonte externa; definir validade conforme frequência de atualização e limites do provedor.
- Se a fonte falhar, retornar erro claro ou dado anterior explicitamente marcado como desatualizado.
- Calcular taxa cruzada apenas com taxas compatíveis em fonte, referência e unidade. Exibir o sentido do par (unidades de destino por unidade de origem).

### 5.3 Simuladores (criar)

Implementar funções puras e testáveis. A API deve recalcular resultados ao salvar simulações, sem confiar em valores enviados pelo cliente.

| Simulador | Entradas | Resultado e regra |
|---|---|---|
| Juros compostos | Capital, aporte, taxa, prazo | Saldo, aportes e juros por período. Converter taxa anual efetiva em mensal equivalente; definir aporte no fim do mês. |
| SAC | Principal, taxa mensal, parcelas | Amortização constante, juros sobre saldo anterior e parcelas decrescentes. |
| Price | Principal, taxa mensal, parcelas | Parcela constante (salvo ajuste de arredondamento), juros e amortização variáveis. Tratar taxa zero. |
| Renda fixa | Capital, prazo, indexador, taxa, produto | Valor bruto, impostos aplicáveis, valor líquido e rentabilidade. Documentar hipóteses e vigência das regras tributárias. |

Para renda fixa, distinguir projeção de taxa futura de rendimento garantido; não aplicar indiscriminadamente isenção ou tabela de IR a todos os produtos. Verificar IOF, taxas, liquidez e regras vigentes antes de publicar. Para financiamentos, indicar que a simulação não representa CET sem todos os encargos.

### 5.4 Indicadores econômicos (criar)

Consultar séries oficiais, normalizar unidade e periodicidade, persistir observações e permitir consulta por intervalo. Não confundir CDI diário com taxa anualizada, nem meta Selic com Selic efetiva. Exibir fonte e data de referência.

### 5.5 Autenticação (adaptar SecureAuth, se utilizada)

- Auditar cadastro, login, hash de senha, JWT e middleware existentes.
- Reaproveitar somente componentes compatíveis e testados. Se houver SHA-256 simples para senhas, substituir por Argon2id ou bcrypt; planejar redefinição/migração de senhas existentes.
- Validar assinatura, expiração, emissor e audiência dos tokens; implementar renovação segura e revogação de sessões conforme a arquitetura escolhida.
- Manter ferramentas públicas sem login; exigir autenticação para salvar, listar e excluir simulações pessoais.
- Aplicar autorização por proprietário no servidor, não apenas esconder botões no frontend.
- Usar HTTPS em produção, rate limiting, CORS restrito e proteção CSRF quando aplicável a cookies.

### 5.6 Endpoints propostos

| Método e rota | Finalidade | Acesso |
|---|---|---|
| GET /currencies | Listar moedas | Público |
| GET /exchange-rates?base=USD&quote=BRL | Cotação atual | Público |
| GET /exchange-rates/history | Histórico por par e período | Público |
| GET /indicators | Catálogo de indicadores | Público |
| GET /indicators/:code/history | Série por período | Público |
| POST /simulators/:type/calculate | Calcular sem salvar | Público |
| POST /auth/register | Cadastro (se local) | Público |
| POST /auth/login | Login (se local) | Público |
| POST /auth/refresh | Renovar sessão | Sessão válida |
| POST /auth/logout | Revogar sessão | Autenticado |
| GET /users/me | Perfil | Autenticado |
| POST /simulations | Recalcular e salvar | Autenticado |
| GET /simulations | Listar próprias simulações | Autenticado |
| DELETE /simulations/:id | Excluir própria simulação | Autenticado |
| GET /health | Disponibilidade | Público |

Definir contratos JSON, validações, paginação e respostas de erro antes da integração. Usar 400 para entrada inválida, 401 para falta de autenticação, 403 para acesso proibido, 404 para recurso inexistente e 503 para indisponibilidade externa, conforme o caso.

### Checklist do backend

- [ ] Configurar API e testar conexão com banco.
- [ ] Implementar adaptador de câmbio, cache e histórico.
- [ ] Implementar simuladores e testes matemáticos.
- [ ] Implementar indicadores e séries históricas.
- [ ] Adaptar autenticação e testar isolamento entre usuários.
- [ ] Implementar persistência de simulações.
- [ ] Documentar endpoints com OpenAPI e testar via cliente HTTP.

**Concluído quando:** a API funciona independentemente do frontend e possui testes dos cálculos, permissões e falhas externas.

## 6. Etapa 4 — Frontend

**Aproveitar:** aparência, formulário e lógica validada do conversor original.

**Adaptar:** transformar HTML em componentes React, CSS em módulos e eventos DOM em estados e handlers. Migrar funções para TypeScript sem misturar cálculo com renderização.

**Criar:** layout, navegação, páginas financeiras, gráficos, consumo da API e autenticação.

| Página | Componentes e comportamento |
|---|---|
| Dashboard | Cards de câmbio e indicadores, gráficos históricos, fonte e atualização. |
| Câmbio | Campo de valor, seletores de moedas, inversão, resultado, gráfico por período. |
| Simuladores | Formulários, seleção de tipo, resultado, gráfico de evolução e tabela de parcelas quando aplicável. |
| Renda fixa | Formulário de cenários, comparação de valores brutos/líquidos e hipóteses. |
| Indicadores | Seletor de série e período, gráfico, unidade e data de referência. |
| Login/cadastro | Formulários validados, erros e fluxo de sessão. |
| Minhas simulações | Lista paginada, detalhes e exclusão com confirmação. |

### Organização sugerida

- `src/components`: inputs, cards, botões, gráficos e estados de erro reutilizáveis.
- `src/layouts` e `src/pages`: estrutura visual e páginas.
- `src/features`: módulos currency, simulators, indicators, auth e history.
- `src/services`: cliente HTTP e contratos de comunicação.
- `src/hooks`, `src/utils` e `src/types`: lógica compartilhada, formatação e tipos.

### Checklist do frontend

- [ ] Configurar React, Vite, TypeScript e rotas.
- [ ] Criar layout responsivo e migrar conversor existente.
- [ ] Integrar endpoints de moedas e gráficos históricos.
- [ ] Criar formulários e resultados dos simuladores.
- [ ] Criar dashboard e páginas de indicadores.
- [ ] Integrar login, sessão e histórico privado.
- [ ] Tratar carregamento, erro, ausência de dados e dados desatualizados.
- [ ] Testar navegação por teclado, contraste, telas pequenas e formatação pt-BR.

**Concluído quando:** todos os fluxos do MVP funcionam com dados da API e sem valores fictícios apresentados como reais.

## 7. Fontes de dados e estudo

| Fonte | Uso |
|---|---|
| [AwesomeAPI](https://docs.awesomeapi.com.br/api-de-moedas) | Câmbio. |
| [Banco Central — SGS](https://www.bcb.gov.br/estabilidadefinanceira/seriestemporais) | Séries econômicas. |
| [brapi](https://brapi.dev/) e [CVM](https://dados.cvm.gov.br/) | Ações e FIIs na versão 2. |
| [MDN](https://developer.mozilla.org/) | JavaScript, Fetch, Intl e formulários. |
| [React](https://react.dev/learn), [Express](https://expressjs.com/) e [Prisma](https://www.prisma.io/docs) | Implementação das camadas. |

As fontes são candidatas, não integrações verificadas. Conferir cobertura, autenticação, limites, licenças, periodicidade e regras de redistribuição antes de escolher. Manter chaves privadas no servidor.

## 8. Ordem prática de desenvolvimento

Embora o guia separe as camadas, implementar uma funcionalidade completa por vez facilita testar e aprender.

| Ordem | Entrega | Camadas |
|---|---|---|
| 1 | Refatorar conversor original | JavaScript puro |
| 2 | Configurar projeto, banco e API | Banco/backend/frontend |
| 3 | Câmbio atualizado e histórico | Banco → backend → frontend |
| 4 | Juros compostos, SAC e Price | Backend → frontend |
| 5 | Renda fixa | Backend → frontend |
| 6 | Indicadores e dashboard | Banco → backend → frontend |
| 7 | Autenticação e simulações salvas | Banco → backend → frontend |
| 8 | Testes, documentação e deploy | Todas |

### Validação final

- [ ] Conferir cálculos com exemplos independentes, inclusive taxa zero, prazos e arredondamentos.
- [ ] Testar indisponibilidade de provedores, limites de requisições e dados antigos.
- [ ] Testar que um usuário não acessa simulações de outro.
- [ ] Configurar build, migrations de produção, HTTPS e variáveis de ambiente.
- [ ] Atualizar README com arquitetura, instruções de execução, screenshots e limitações financeiras.

## 9. Versão 2 — Somente após concluir o MVP

Criar módulos de ações e FIIs (preços, proventos, indicadores fundamentalistas), listas de acompanhamento e carteira (transações, preço médio, rentabilidade e benchmarks). Expandir o banco com assets, asset_prices, dividends, portfolios, transactions e watchlists. Definir tratamento de eventos corporativos e metodologia de rentabilidade antes de calcular desempenho. Não apresentar projeções como recomendações ou garantias de retorno.

## 10. Decisões e limitações

O nome FinConvert, a stack e a arquitetura de monólito modular são propostas, não requisitos impostos pelo repositório atual. A SecureAuth é opcional e precisa de auditoria antes de ser reutilizada. Não houve inspeção atual linha por linha do convert nem validação dos planos dos provedores. Ajustar o guia após essa verificação. Priorizar cálculos corretos e um MVP publicado em vez de acumular módulos incompletos.
