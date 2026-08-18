# 🖥️ Análise de Interfaces Web: Tipografia, Cores e Usabilidade

> Trabalho prático para o curso Técnico de Desenvolvimento de Sistemas (Componente Curricular: Tipografia e Cores — Escola SENAI "A. Jacob Lafer").

---

## 📌 Sobre o Projeto

Este projeto consiste em uma pesquisa e análise comparativa de UI/UX, focado na aplicação de **normas de design, padronização, hierarquia visual, tipografia e paleta de cores** em ambientes web.

Foram selecionados dois websites com propostas e execuções opostas:
1. **Site A (Bom Exemplo):** Um ambiente moderno que aplica com maestria técnicas de design, legibilidade e direcionamento visual.
2. **Site B (Ruim Exemplo):** Um site comercial que viola boas práticas de legibilidade, responsividade, contraste e alinhamento.

---

## 👨‍💻 Informações do Grupo / Curso

- **Instituição:** Escola SENAI “A. Jacob Lafer”
- **Curso:** Técnico de Desenvolvimento de Sistemas
- **Turma:** 1IE
- **Componente Curricular:** Tipografia e Cores
- **Professor(a):** André Luis Denani
- **Aluno / Integrante:** Gabriel Santana Marcondes (Nº 10)
- **Data de Apresentação:** 18/08/2026

---

## 🟢 Site Bom: Awwwards

- **Website:** [https://www.awwwards.com/](https://www.awwwards.com/)
- **Descrição:** Plataforma fundada em 2009 que reconhece, avalia e premia os melhores projetos e ideias criativas da web mundial.

### 🌟 Qualidades & Pontos Positivos
- **Estética Moderna & Clean:** Predominância de preto e branco que confere um tom tecnológico, sóbrio e elegante.
- **Hierarquia e Fluxo Visual:** Elementos posicionados estrategicamente para guiar o olhar do usuário através dos pontos vitais (SOTD, menus de navegação e títulos).
- **Alto Contraste:** Textos e elementos principais destacam-se perfeitamente do fundo, evitando desconforto visual.
- **Apresentação de Conteúdo:** Demonstrações visuais claras, minimalistas e organizadas para votação de novos sites.

### ⚠️ Desvantagens & Aspectos a Melhorar
- **Elementos Muito Grandes em Telas Médias:** Informações/títulos em escala elevada podem passar uma sensação de confinamento ou cortar imagens à primeira vista.

### 🛠️ Propostas de Solução
- Ajustar os pontos de quebra (*breakpoints*) no CSS e utilizar unidades relativas (`vw`, `rem`) mais responsivas para suavizar a transição em telas de resoluções intermediárias.

---

## 🔴 Site Ruim: Pacific Northwest X-Ray Inc.

- **Website:** [http://www2.pnwx.com/](http://www2.pnwx.com/)
- **Descrição:** Site de contato e catálogo de uma empresa norte-americana avaliada em mais de $5 milhões, fornecedora de equipamentos de radiografia e raio-X para uso médico.

### ⚠️ Problemas & Defeitos Identificados
- **Pessímo Contraste:** Uso de textos verdes sobre fundos em tons similares, dificultando severamente a leitura e violando normas de acessibilidade (WCAG).
- **Fundo Repetitivo (Pattern Bug):** Imagem de fundo em ladrilho (*tile*) que se repete indefinidamente independente da resolução ou zoom da tela.
- **Falta de Responsividade e Quebra no Zoom:** Alterar o zoom desalinha drasticamente imagens e textos (quanto maior o zoom, mais dispersos os elementos ficam).
- **Navegação Prejudicada:** O cabeçalho/barra de navegação não é fixo, exigindo rolar toda a página para retornar ao topo.
- **Layout Desorganizado:** Botões de compra e informações essenciais ficam "escondidos" no final da página, sem alinhamento e sem hierarquia visual clara.
- **Design Defasado:** Mantém a mesma estrutura legada desde a sua fundação (1997), voltado estritamente ao mercado B2B interno sem preocupação com UX moderno.

### 🛠️ Propostas de Solução
- **Redesign Completo da Paleta de Cores:** Substituir cores primárias conflitantes por um fundo neutro (ex: `#FFFFFF` ou `#F8F9FA`) com texto em cinza escuro/preto para alto contraste.
- **Adoção de CSS Grid / Flexbox:** Reestruturar o layout em cartões (*cards*) padronizados para exibição de produtos, similar a e-commerces modernos (ex: Amazon).
- **Menu Fixo (*Sticky Header*):** Manter a barra de pesquisa e navegação sempre no topo da tela.
- **Layout Responsivo:** Implementar *media queries* para garantir estabilidade visual independente do nível de zoom do navegador.

---

## 📊 Tabela Comparativa

| Critério | Awwwards (Bom) | PNWX (Ruim) |
| :--- | :--- | :--- |
| **Contraste de Cores** | Excelente (Alto Contraste) | Péssimo (Baixo Contraste) |
| **Tipografia & Legibilidade** | Clara e Hierarquizada | Sem padrões e de difícil leitura |
| **Responsividade & Zoom** | Adaptável e Estável | Quebra de layout ao aplicar zoom |
| **Arquitetura de Informação** | Guia o olhar do usuário | Informações dispersas e poluídas |
| **Navegação (UI)** | Fluida e Minimalista | Elementos soltos, cabeçalho estático |

---

## 📐 Lições Aprendidas

Com esta pesquisa, compreendemos na prática que a **Tipografia e a Escolha de Cores** não são meros detalhes estéticos, mas pilares de **Acessibilidade, Usabilidade e Credibilidade Comercial**. Mesmo empresas multimilionárias podem transmitir amadorismo se negligenciarem as normas fundamentais de design de interfaces.
