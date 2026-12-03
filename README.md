# VERDI — PERSONAL FINANCE MANAGEMENT PLATFORM

## 1. VISÃO GERAL DO PRODUTO

Desenvolva e aprimore o **Verdi**, uma plataforma web de gestão financeira pessoal, com identidade visual própria, experiência premium e arquitetura de software organizada.

**Nome:** Verdi  
**Categoria:** Personal Finance Management  
**Público:** Uso pessoal e individual  
**Objetivo:** Permitir o controle completo das receitas, despesas, saldo, economia e evolução financeira por meio de uma interface intuitiva, moderna e funcional.

O Verdi deve transmitir organização, confiança, clareza, controle e maturidade financeira.

Não desenvolver apenas um protótipo visual. O resultado deve ser uma aplicação funcional, consistente e preparada para evolução.

**IMPORTANTE:** Se já existir um projeto, examine sua estrutura e funcionalidades antes de realizar qualquer alteração. Preserve os recursos que já funcionam e evolua o produto sem reconstruções desnecessárias.

---

## 2. DIREÇÃO CRIATIVA E IDENTIDADE VISUAL

Crie uma identidade visual exclusiva para o Verdi.

### Conceito visual

- Minimalismo sofisticado.
- Estética inspirada em plataformas financeiras digitais premium.
- Interface limpa, elegante e profissional.
- Hierarquia visual muito bem definida.
- Uso estratégico de espaços em branco.
- Tipografia moderna e altamente legível.
- Elementos visuais discretos e consistentes.
- Animações sutis e naturais.

### Paleta de cores

Utilizar verde e branco como identidade principal.

- Verde principal: #16865A
- Verde escuro: #105C42
- Verde suave: #E8F5EE
- Branco: #FFFFFF
- Fundo: #F7F9F8
- Texto principal: #17231D
- Texto secundário: #77847C
- Vermelho para despesas e alertas.
- Tons neutros para divisões e elementos secundários.

Evitar excesso de cores, gradientes exagerados, sombras pesadas e efeitos desnecessários.

### Componentes visuais

- Cards com bordas discretas e arredondamento consistente.
- Botões com estados de hover, active, focus e disabled.
- Ícones profissionais e padronizados.
- Gráficos com boa legibilidade.
- Modais elegantes.
- Tabelas organizadas.
- Feedback visual para todas as ações.
- Skeleton loading quando necessário.

Não utilizar emojis como substitutos de ícones profissionais.

O resultado não pode apresentar aparência de dashboard genérico produzido automaticamente por IA.

---

## 3. ARQUITETURA DE NAVEGAÇÃO

Desenvolver três áreas principais, com navegação clara e consistente.

### PÁGINA 01 — DASHBOARD

Criar uma visão geral da situação financeira.

#### Cabeçalho

- Logotipo e nome Verdi.
- Identificação da página atual.
- Seletor de período.
- Acesso rápido às configurações.
- Data atual.

#### Indicadores financeiros

Apresentar quatro indicadores principais:

1. Saldo disponível.
2. Total de receitas.
3. Total de despesas.
4. Total economizado.

Cada indicador deve apresentar:

- Valor atualizado.
- Identificação clara.
- Ícone correspondente.
- Comparação com o período anterior, quando houver dados suficientes.
- Indicação visual positiva ou negativa quando aplicável.

#### Gráfico principal

Criar um gráfico interativo de movimentações financeiras.

Permitir visualizar:

- Receitas.
- Despesas.
- Evolução do saldo.
- Comparação entre períodos.

Disponibilizar filtros por semana, mês, trimestre e ano.

#### Últimas movimentações

Exibir as transações mais recentes, contendo:

- Descrição.
- Categoria.
- Data.
- Tipo de movimentação.
- Valor.

Incluir acesso para visualizar todas as movimentações.

#### Ações rápidas

- Adicionar receita.
- Adicionar despesa.
- Consultar análises.
- Visualizar movimentações.

---

### PÁGINA 02 — ANÁLISES FINANCEIRAS

Criar uma área dedicada à interpretação dos dados financeiros.

O objetivo é transformar movimentações em informações úteis para tomada de decisão.

#### Indicadores

- Total recebido.
- Total gasto.
- Economia acumulada.
- Média mensal de despesas.
- Média mensal de receitas.
- Percentual de economia.
- Categoria com maior gasto.

#### Visualizações

Implementar:

1. Gráfico de receitas versus despesas.
2. Gráfico de evolução financeira mensal.
3. Gráfico de distribuição de despesas por categoria.
4. Comparação entre meses.
5. Indicadores de evolução financeira.

#### Inteligência financeira

Criar uma seção de insights automáticos baseados exclusivamente nos dados registrados.

Exemplos:

- Categoria com maior concentração de gastos.
- Aumento ou redução das despesas.
- Evolução da economia.
- Comparação com o mês anterior.
- Identificação de períodos com maiores despesas.

Não apresentar recomendações sem dados suficientes.

Os insights devem ser calculados a partir das movimentações reais, sem geração de números fictícios.

---

### PÁGINA 03 — MOVIMENTAÇÕES

Criar uma área completa de gerenciamento financeiro.

#### Cadastro de movimentações

Permitir registrar receitas e despesas.

Campos:

- Tipo: Receita ou Despesa.
- Descrição.
- Valor.
- Categoria.
- Data.
- Observações opcionais.

#### Categorias de receitas

- Salário.
- Freelance.
- Serviços.
- Investimentos.
- Outros recebimentos.

#### Categorias de despesas

- Alimentação.
- Transporte.
- Moradia.
- Saúde.
- Educação.
- Lazer.
- Tecnologia.
- Assinaturas.
- Compras.
- Outros.

#### Gerenciamento

- Criar movimentações.
- Editar movimentações.
- Excluir movimentações.
- Consultar detalhes.
- Pesquisar por descrição.
- Filtrar por categoria.
- Filtrar por tipo.
- Filtrar por período.
- Ordenar por data e valor.

Implementar confirmação antes de excluir qualquer registro.

Todas as alterações devem atualizar automaticamente os indicadores, gráficos e informações do dashboard.

---

## 4. REGRAS DE NEGÓCIO E PRECISÃO FINANCEIRA

Esta seção é obrigatória.

Implementar uma lógica financeira centralizada, consistente e testável.

### Regras de cálculo

**Saldo disponível:**

Total de receitas menos total de despesas, considerando todas as movimentações registradas.

**Total economizado:**

Receitas menos despesas no período selecionado.

**Percentual de economia:**

\`(Receitas - Despesas) / Receitas × 100\`

Quando não houver receitas, apresentar um estado adequado, sem divisão por zero.

### Requisitos

- Utilizar cálculos centralizados.
- Evitar duplicação de regras financeiras.
- Trabalhar com valores monetários em centavos inteiros para evitar problemas de precisão decimal.
- Formatar os valores em Real brasileiro (BRL).
- Utilizar datas no padrão brasileiro.
- Tratar corretamente períodos, meses e anos.
- Não contar movimentações duas vezes.
- Não permitir valores negativos ou iguais a zero.
- Não permitir campos obrigatórios vazios.
- Não apresentar gráficos com dados inventados.
- Tratar corretamente períodos sem movimentações.

**Importante:** Os filtros devem afetar os indicadores e gráficos correspondentes de maneira consistente.

---

## 5. ENGENHARIA DE SOFTWARE

Utilizar obrigatoriamente:

- React.
- TypeScript.
- Tailwind CSS.
- Componentes reutilizáveis.
- Estrutura modular.
- Separação entre interface, regras de negócio e persistência.
- Tipagem rigorosa.

### Organização sugerida

Separar o projeto em módulos:

- components/
- pages/
- layouts/
- hooks/
- services/
- types/
- utils/
- contexts/

Criar componentes independentes para:

- Cards financeiros.
- Gráficos.
- Tabelas.
- Formulários.
- Modais.
- Filtros.
- Navegação.
- Indicadores.

Não concentrar toda a aplicação em um único arquivo.

Evitar componentes excessivamente grandes, lógica duplicada, dependências desnecessárias e abstrações sem utilidade.

---

## 6. PERSISTÊNCIA E FUNCIONAMENTO

Nesta primeira versão, desenvolver exclusivamente o Front-end.

### Armazenamento

Utilizar localStorage para persistência temporária.

Requisitos:

- Os dados devem permanecer após atualizar a página.
- Criar uma estrutura de dados organizada e versionada.
- Implementar leitura e gravação centralizadas.
- Tratar erros de leitura e gravação.
- Tratar dados inválidos ou corrompidos.
- Evitar perda acidental de informações.
- Atualizar a interface após cada alteração.

Criar uma camada de serviço para armazenamento, evitando acesso direto ao localStorage em diversos componentes.

### Limites desta versão

Não implementar:

- Supabase.
- Banco de dados externo.
- Autenticação.
- Integração bancária.
- Sincronização em nuvem.
- APIs financeiras externas.

A aplicação será utilizada por um único usuário, em ambiente local.

**Atenção:** localStorage é apenas persistência local e não oferece proteção real para dados financeiros sensíveis. Não apresentar esse armazenamento como seguro ou equivalente a um backend protegido.

---

## 7. EXPERIÊNCIA RESPONSIVA

Desenvolver com abordagem mobile-first.

### Desktop

- Sidebar organizada.
- Dashboard com boa distribuição dos cards.
- Gráficos amplos.
- Tabelas completas.
- Aproveitamento inteligente do espaço.

### Mobile

- Navegação adaptada.
- Cards reorganizados.
- Gráficos responsivos.
- Formulários confortáveis.
- Botões acessíveis ao toque.
- Tabelas adaptadas sem cortes.
- Nenhuma rolagem horizontal indesejada.

Garantir funcionamento em diferentes tamanhos de tela.

---

## 8. SEGURANÇA E PROTEÇÃO

Aplicar boas práticas de desenvolvimento seguro:

- Validar entradas no cliente.
- Evitar inserção insegura de conteúdo HTML.
- Prevenir XSS.
- Não utilizar eval ou funções inseguras.
- Não armazenar credenciais.
- Não expor chaves secretas.
- Não manipular DOM de forma insegura.
- Tratar dados persistidos como entradas não confiáveis.

Preparar a arquitetura para futura autenticação e autorização.

Não afirmar que o aplicativo possui segurança de backend nesta versão.

---

## 9. PREPARAÇÃO PARA SUPABASE

A arquitetura deve permitir futura migração para Supabase.

Planejar uma camada de persistência independente da interface.

No futuro, deverá ser possível substituir o armazenamento local por:

- PostgreSQL.
- Supabase Auth.
- Supabase Database.
- Row Level Security (RLS).
- Sincronização entre dispositivos.

Não implementar nenhuma dessas integrações agora.

Evitar dependência direta dos componentes em localStorage.

---

## 10. QUALIDADE, TESTES E VALIDAÇÃO

Antes de finalizar, realizar uma revisão técnica completa.

### Verificar

- Erros de TypeScript.
- Erros de compilação.
- Importações incorretas.
- Dependências desnecessárias.
- Componentes quebrados.
- Problemas de responsividade.
- Navegação.
- Formulários.
- Validação dos campos.
- Operações de cadastro.
- Edição e exclusão.
- Persistência após atualização.
- Cálculos financeiros.
- Filtros.
- Atualização dos gráficos.
- Estados vazios.
- Tratamento de erros.

Criar testes para as regras financeiras e principais operações de movimentação.

Não considerar uma funcionalidade concluída apenas porque sua interface foi criada.

---

## 11. CRITÉRIOS DE ENTREGA

O Verdi deve ser entregue com:

- Identidade visual consistente.
- Três páginas completas.
- Navegação funcional.
- Dashboard atualizado em tempo real após alterações.
- Análises baseadas em dados reais.
- Gerenciamento completo de movimentações.
- Persistência funcional.
- Responsividade.
- Código organizado.
- Ausência de erros críticos.
- Preparação para expansão futura.

### INSTRUÇÃO FINAL

Atue como uma equipe experiente de engenharia de software, design de produto e desenvolvimento frontend.

Antes de implementar:

1. Analise o projeto existente.
2. Identifique a arquitetura atual.
3. Identifique funcionalidades que já funcionam.
4. Apresente um plano de implementação.
5. Preserve o que estiver correto.

Implemente com atenção à qualidade técnica e visual.

Não altere funcionalidades existentes sem necessidade.

Não remova componentes funcionais.

Não substitua funcionalidades reais por simulações.

Não invente dados financeiros.

Não deixe botões sem ação.

Não utilize soluções provisórias.

Não adicione recursos que não foram solicitados.

**O resultado esperado é um produto financeiro pessoal com aparência premium, funcionamento confiável, código sustentável e experiência de utilização profissional.**
