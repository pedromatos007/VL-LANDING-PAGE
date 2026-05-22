# Valéria Leitão | Movimento & Alta Performance ⚡

Landing Page institucional premium desenvolvida para a marca pessoal de **Valéria Leitão**, Fisioterapeuta e Professora de Educação Física, criadora do **Método +Cura**. O projeto adota uma estética minimalista, escura e de alta precisão (inspirada nos padrões de curadoria do *Awwwards*).

---

## 💎 Características do Projeto

*   **Loader Cinemático:** Sequência de abertura fluida animando a tipografia e o desenho de linhas do logotipo em vetor (SVG).
*   **Engine de Cursor Customizado:** Sistema de amortecimento magnético de duas camadas (`#cursor-ponto` e `#cursor-anel`) exclusivo para desktop.
*   **Efeito Fumaça Interativa (HTML5 Canvas):** O rodapé renderiza o nome "VALÉRIA LEITÃO" mapeado através de dados de pixel, reagindo dinamicamente à passagem do mouse ou do toque na tela com física de partículas.
*   **Transições Inerciais Rápidas:** Links internos com rolagem suave controlada matematicamente via GSAP.
*   **Animações por Scroll:** Revelações baseadas no viewport do usuário gerenciadas com `ScrollTrigger`.
*   **Arquitetura Fluida e Segura:** Tipografia baseada em funções de escala matemática (`clamp()`) blindando a interface contra quebras textuais em dispositivos móveis.

---

## 🛠️ Tecnologias Utilizadas

*   **Semântica:** HTML5 estruturado.
*   **Estilização:** CSS3 puro (Arquitetura Vanilla baseada em Variáveis Nativas e Grid/Flexbox).
*   **Motion Design & Engines:**
    *   [GSAP (GreenSock Animation Platform)](https://greensock.com/gsap/) — Core de animações e Timelines.
    *   [GSAP ScrollTrigger](https://greensock.com/scrolltrigger/) — Gerenciador de eventos por rolagem de tela.
    *   [GSAP ScrollToPlugin](https://greensock.com/scrolltoplugin/) — Controle inercial de transição entre âncoras.
*   **Tipografia:** Fuentes carregadas via Google Fonts:
    *   *Syne* (Títulos impactantes de alta densidade).
    *   *Plus Jakarta Sans* (Corpo textual limpo e altamente legível).

---

## 📂 Estrutura de Arquivos

```text
├── index.html       # Código unificado (HTML, CSS embutido e Engenharia Javascript)
└── README.md        # Documentação do projeto
