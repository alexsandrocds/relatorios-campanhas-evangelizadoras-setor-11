# 🏛️ Sistema CEAD - Igreja Evangélica Assembleia de Deus em Pernambuco

## 📋 Sobre o Sistema

Sistema completo de **Controle e Acompanhamento de Atividades** desenvolvido para a Igreja Evangélica Assembleia de Deus em Pernambuco, sob a liderança do Pastor Presidente **Pr. Ailton José Alves** e Pastor Setorial **Pr. Sergio Correia**.

### ✨ Funcionalidades Principais

- 📊 **Formulário CEAD Completo** - Todas as seções obrigatórias
- 📈 **Dashboard Interativo** - Gráficos e análises em tempo real
- 🔐 **Painel de Validação** - Para coordenadores de área
- 🔄 **Sincronização Automática** - Entre todos os dispositivos
- 📱 **Totalmente Responsivo** - Mobile, tablet e desktop
- 📋 **Exportação Excel** - Com proteção por senha
- ✍️ **Assinaturas Digitais** - Canvas funcional no celular
- 🤖 **Readdy Agent** - Chat/voz para agendamentos
- 🚀 **Deploy Automático** - GitHub Pages

## 🚀 Como Usar no GitHub Pages

### **Método 1: Upload Direto (Mais Fácil)**

1. **Crie um repositório** no GitHub
2. **Faça upload** de todos os arquivos do projeto
3. **Configure GitHub Pages**:
   - Vá em `Settings` > `Pages`
   - Source: `GitHub Actions`
   - Salve as configurações
4. **Acesse seu site**: `https://seuusuario.github.io/nome-repositorio`

### **Método 2: Via Git (Linha de Comando)**

```bash
# 1. Clone ou inicialize o repositório
git init
git remote add origin https://github.com/seuusuario/sistema-cead.git

# 2. Adicione todos os arquivos
git add .
git commit -m "Sistema CEAD completo - Deploy inicial"

# 3. Faça push para o GitHub
git push -u origin main

# 4. Configure GitHub Pages (via interface web)
# Settings > Pages > Source: GitHub Actions
```

### **Método 3: Deploy Manual**

```bash
# Instalar dependências
npm install

# Build para produção
npm run build

# Deploy direto (se configurado gh-pages)
npm run deploy
```

## 🔐 Senhas do Sistema

| Funcionalidade | Senha | Descrição |
|---|---|---|
| **Dashboard** | `cead2024` | Acesso ao painel de controle |
| **Exportação Excel** | `export2024` | Exportar dados para planilha |
| **Coordenadores** | `coord01` a `coord10` | Validação por área |

## 📱 Compatibilidade

✅ **Dispositivos**: Mobile, Tablet, Desktop  
✅ **Navegadores**: Chrome, Firefox, Safari, Edge  
✅ **Sistemas**: Windows, macOS, Linux, iOS, Android  
✅ **Sincronização**: Automática entre dispositivos  
✅ **Offline**: Dados salvos localmente  

## 🛠️ Tecnologias Utilizadas

- **React 19** + TypeScript
- **TailwindCSS** - Estilização responsiva
- **Recharts** - Gráficos interativos
- **React Router** - Navegação SPA
- **XLSX** - Exportação Excel
- **Vite** - Build otimizado
- **GitHub Actions** - Deploy automático

## 📊 Estrutura do Sistema

### **1. Formulário CEAD**
- ✅ Informações Básicas (Congregação, Área, Período)
- ✅ Matrículas na CEAD (Dirigentes, Secretários, Membros)
- ✅ Atividades Realizadas (Evangelismo, Cultos, Visitas)
- ✅ Frequência nas Orações (Por categoria)
- ✅ Conversões e Decisões
- ✅ Bênçãos Agradecidas (Batismos, Renovos, Curas)
- ✅ Literatura Distribuída
- ✅ Atividades da Área (Conferências, Cruzadas)
- ✅ Discipulado Completo (Turmas, Alunos, Professores)
- ✅ Assinaturas Digitais (Dirigente, Secretário, Pastor)

### **2. Dashboard Analítico**
- 📊 **Visão Geral** - Cards de resumo e estatísticas
- 📈 **Gráficos Interativos** - Barras, linhas, pizza, área
- 📋 **Tabela Detalhada** - Histórico completo
- 🔍 **Filtros Avançados** - Por congregação, área, período
- ⚖️ **Comparação** - Entre relatórios diferentes
- 📊 **Análise de Tendências** - Performance ao longo do tempo

### **3. Painel de Validação**
- 🔐 **Acesso Restrito** - Apenas coordenadores
- ✅ **Validação por Área** - Aprovação de relatórios
- 📝 **Comentários** - Feedback para congregações
- 📊 **Status Tracking** - Acompanhamento de aprovações

## 🔄 Sincronização Automática

O sistema possui **sincronização automática permanente** que:

- 🔄 **Sincroniza a cada 30 segundos** entre dispositivos
- 💾 **Salva dados localmente** (localStorage)
- 🌐 **Compartilha entre navegadores** diferentes
- 📱 **Funciona offline** - dados salvos localmente
- 🔒 **Mantém integridade** - sem perda de dados

## 🤖 Readdy Agent Integrado

Sistema de **chat/voz inteligente** para:

- 📅 **Agendamento** de reuniões e atividades
- ❓ **Suporte** e esclarecimento de dúvidas
- 📞 **Atendimento** via chat ou voz
- 🔧 **Configuração** de calendário integrado

## 📋 Seções do Formulário CEAD

### **Dados Básicos**
- Congregação, Área, Mês/Ano, WhatsApp

### **Matrículas na CEAD**
- Total de Matriculados
- Dirigente, Vice Dirigente
- Secretária, Vice Secretária  
- Adultos, Jovens, Adolescentes, Crianças

### **Atividades Realizadas**
- Evangelismo (Pessoal, Trânsito, Infantil, Noturno, no Lar)
- Cultos (Relâmpago, Mensal, Missões, Jovem)
- Visitas (Enfermos, Não Convertidos)
- Ponto de Pregação, Consagração, Concentração

### **Frequência nas Orações**
- Por categoria (Dirigentes, Secretários, Membros)

### **Conversões e Bênçãos**
- Total de Conversões
- Batismos, Renovos, Curas Divinas

### **Literatura e Atividades da Área**
- Quantidade Distribuída
- Conferências, Pré-Congresso, Formaturas

### **Discipulado Completo**
- Turmas (Básico, Intermediário, Avançado)
- Total de Professores e Alunos
- Presenças, Ausências, Novos Alunos
- Visitas e Aconselhamento

## 🎯 Próximos Passos

Após o deploy no GitHub Pages:

1. **✅ Teste todas as funcionalidades**
2. **📱 Teste em dispositivos móveis**
3. **🔄 Verifique a sincronização**
4. **📊 Crie relatórios de teste**
5. **🔐 Teste as senhas de acesso**
6. **📋 Exporte dados para Excel**
7. **🤖 Configure o Readdy Agent**
8. **📅 Configure calendário (se necessário)**

## 📞 Suporte

Para suporte técnico ou dúvidas sobre o sistema:

- 🤖 **Use o Readdy Agent** (chat/voz no canto inferior direito)
- 📧 **Contate o administrador** do sistema
- 📱 **WhatsApp** (configurado no formulário)

## 🏛️ Igreja Evangélica Assembleia de Deus em Pernambuco

**Pastor Presidente**: Pr. Ailton José Alves  
**Pastor Setorial**: Pr. Sergio Correia  

---

## 🚀 **Sistema 100% Funcional e Pronto para Produção!**

✅ **Deploy Automático** - GitHub Actions configurado  
✅ **Responsividade Total** - Mobile/Desktop/Tablet  
✅ **Sincronização Permanente** - Entre todos os dispositivos  
✅ **Segurança** - Senhas e validações  
✅ **Performance** - Build otimizado  
✅ **Readdy Agent** - Chat/voz integrado  

**Seu Sistema CEAD está pronto para uso em produção no GitHub Pages!** 🎉