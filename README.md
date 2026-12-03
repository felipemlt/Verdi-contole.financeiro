Desenvolva e aprimore o **Verdi**, um aplicativo web de controle financeiro pessoal, com design premium, minimalista e identidade visual própria.

### 1. Design e identidade visual

- Verde e branco como cores principais.
- Verde-escuro para botões e destaques.
- Interface elegante, moderna e minimalista.
- Cards com cantos arredondados e sombras discretas.
- Tipografia profissional e ícones consistentes.
- Animações suaves e gráficos interativos.
- Layout responsivo para celular e computador.
- Evitar aparência genérica de interfaces criadas por IA.

### 2. Estrutura do aplicativo

Criar três páginas principais:

**INÍCIO**
- Saldo disponível.
- Total de receitas.
- Total de despesas.
- Total economizado.
- Gráfico de movimentações.
- Últimas transações.
- Botões para adicionar receita e despesa.
- Filtro por período.

**ANÁLISES**
- Comparação entre receitas e despesas.
- Evolução financeira mensal.
- Distribuição de gastos por categoria.
- Total economizado.
- Indicadores e insights baseados nas movimentações reais.

**MOVIMENTAÇÕES**
- Cadastrar receitas e despesas.
- Descrição, valor, categoria e data.
- Editar e excluir registros.
- Pesquisar e filtrar movimentações.
- Organizar por tipo, categoria e período.

Todas as alterações devem atualizar automaticamente os indicadores e gráficos.

### 3. Tecnologias e funcionamento

Utilizar:
- React.
- TypeScript.
- Tailwind CSS.

Requisitos:
- Código organizado e componentes reutilizáveis.
- Boa separação entre interface e lógica financeira.
- Cálculos financeiros precisos.
- Valores formatados em Real brasileiro (R$).
- Validação dos formulários.
- Tratamento de erros.
- Nenhum botão sem funcionalidade.
- Não utilizar dados fictícios nos gráficos.

### 4. Armazenamento

Nesta primeira versão:
- Utilizar exclusivamente localStorage.
- Garantir persistência após atualizar a página.
- Organizar o armazenamento para facilitar futuras alterações.

Não implementar Supabase, banco de dados ou autenticação agora.

Preparar a arquitetura para uma futura integração com Supabase, sem implementar essa integração.

### 5. Qualidade e entrega

Antes de finalizar:
- Verificar erros de TypeScript e compilação.
- Testar cadastro, edição e exclusão.
- Testar os cálculos financeiros.
- Verificar atualização dos gráficos.
- Testar navegação e responsividade.
- Corrigir problemas encontrados.

### INSTRUÇÃO FINAL

Primeiro analise o projeto existente. Preserve as funcionalidades que já estão funcionando e melhore o que for necessário.

Não reconstrua o aplicativo sem necessidade.

Priorize qualidade visual, funcionamento real, organização do código e experiência do usuário.

O resultado deve parecer um produto financeiro profissional, pronto para uso pessoal.
