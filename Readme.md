# Planilha de Testes Não-Funcionais

Template HTML interativo para documentação completa de testes não-funcionais em projetos web/mobile.

## Sobre o Projeto

Este projeto foi desenvolvido durante meus estudos de **testes não-funcionais**, criando uma solução completa para documentar e acompanhar diferentes tipos de teste de qualidade de software. A planilha cobre desde performance até acessibilidade, organizando tudo em um formato profissional e exportável.

## Funcionalidades

### Dashboard Executivo
- Resumo automático de estatísticas
- Contadores dinâmicos de testes aprovados/reprovados
- Visão geral do progresso dos testes

### Tipos de Teste Cobertos

#### Testes de Performance
- **Core Web Vitals**: FCP, LCP, TTI, CLS
- **Métricas customizadas**: Speed Index, gargalos de rede
- **Metas definidas** baseadas nas melhores práticas do Google
- **Ferramentas sugeridas**: Lighthouse, GTmetrix, WebPageTest

#### Cross-Browser Testing
- **Browsers principais**: Chrome, Firefox, Safari, Edge
- **Versionamento** e compatibilidade
- **Sistema operacional** e resultados por plataforma
- **Integração** com LambdaTest

#### Mobile & PWA
- **Responsividade** em diferentes dispositivos
- **Gestos nativos**: touch, swipe, pinch-to-zoom
- **PWA específico**: Service Worker, offline-first, push notifications
- **Testes reais vs simulados**

#### Acessibilidade (WCAG)
- **Critérios AA**: Navegação por teclado, screen reader
- **Ferramentas de validação**: NVDA, axe DevTools
- **Contraste de cores** e ARIA labels
- **Geolocalização**: Permissões e precisão

#### Testes Visuais/Regressão
- **Baseline management** por versão
- **Diferenças visuais** automáticas
- **Aprovação de mudanças** visuais
- **Integração CI/CD** pronta

## Tecnologias Utilizadas

- **HTML5** - Estrutura semântica e acessível
- **CSS3** - Design responsivo com Grid/Flexbox
- **JavaScript Vanilla** - Funcionalidades interativas
- **Metodologia Mobile-First** - Responsividade garantida
- **Print-Friendly CSS** - Relatórios imprimíveis

## Como Usar

### 1. Setup Básico
```bash
# Clone ou baixe o arquivo HTML
# Abra diretamente no browser - não precisa de servidor!
open index.html
```

### 2. Preenchendo os Testes
1. **Personalize** o cabeçalho com dados do projeto
2. **Execute** seus testes usando as ferramentas sugeridas  
3. **Preencha** os resultados nas tabelas
4. **Atualize** status (passou/falhou/pendente)

### 3. Exportação e Relatórios
```javascript
// Exportar para CSV (automático)
exportToCSV() // Botão integrado

// Imprimir relatório
window.print() // Otimizado para impressão
```

## Estrutura de Dados

### Exemplo de Preenchimento - Performance:
```
Métrica: LCP (Largest Contentful Paint)
Meta: < 2.5s  
Valor: 1.8s
Status: Passou
Ferramenta: Lighthouse
URL: https://meusite.com
```

### Exemplo de Preenchimento - Cross-Browser:
```
Browser: Chrome
Versão: 120.0
OS: Windows 11
Status: Passou  
Data: 28/08/2025
Problemas: Nenhum
```

## Customização

### Cores e Temas
```css
/* Personalize as cores principais */
:root {
  --primary-color: #007bff;
  --success-color: #28a745; 
  --warning-color: #ffc107;
  --danger-color: #dc3545;
}
```

### Adicionando Novos Tipos de Teste
```html
<!-- Template para nova seção -->
<div class="test-section">
  <div class="section-header">
    Novo Tipo de Teste
  </div>
  <table>
    <!-- Suas colunas customizadas -->
  </table>
</div>
```

## Integração com Ferramentas

### Ferramentas Testadas:
- **LambdaTest** - Cross-browser e mobile
- **Chrome DevTools** - Performance e mobile simulation  
- **NVDA Speech Viewer** - Acessibilidade
- **Lighthouse** - Performance e PWA
- **axe DevTools** - Acessibilidade (planejado)
- **GTmetrix** - Performance detalhada (planejado)

### APIs e Automação:
```javascript
// Exemplo de integração com Lighthouse CI
const lighthouseResults = await lighthouse(url, options);
// Preencher automaticamente a tabela de performance
```

## Estudos e Aprendizados

### Conceitos Aplicados:
- **Core Web Vitals** e métricas modernas de UX
- **WCAG 2.1 AA** compliance e acessibilidade 
- **PWA** testing e Service Workers
- **Cross-browser** compatibility estratégies
- **Visual regression** testing workflows

### Ferramentas Exploradas:
- **LambdaTest** para testes em nuvem
- **NVDA** para simulação de screen readers
- **Chrome DevTools** para debugging avançado
- **Git workflows** para baselines visuais

## Melhorias Futuras

### Roadmap:
- [ ] **Integração API** com ferramentas de teste
- [ ] **Automação** de preenchimento via CI/CD
- [ ] **Gráficos interativos** de tendências
- [ ] **Templates** para diferentes tipos de projeto
- [ ] **Integração** com Jira/Azure DevOps
- [ ] **Multi-idioma** (EN/PT-BR)

### Contribuições:
- **Pull Requests** são bem-vindos
- **Issues** para bugs ou sugestões  
- **Documentação** sempre pode melhorar

## Licença

Este projeto foi criado para fins de **estudo e aprendizado**. Sinta-se livre para usar, modificar e distribuir.

---

## Sobre

Desenvolvido durante estudos de **Quality Assurance** e **Test Engineering**, focando em:

- **Testes não-funcionais** na prática
- **Documentação profissional** de testes
- **Ferramentas modernas** de QA
- **Metodologias ágeis** de teste

### Contato:
- Email: [seu-email]
- LinkedIn: [seu-linkedin] 
- GitHub: [seu-github]

---

**Se este projeto te ajudou, deixa uma estrela!**