# Portfólio de Paulo Alves

## Resumo

Portfólio de design e desenvolvimento pensado como uma vitrine para projetos. A interface usa preto e branco, tipografia em destaque e animações suaves para acompanhar a exploração dos trabalhos.

A versão atual contém dois cases fictícios, **Maré** (identidade visual) e **Intervalo** (produto digital), com imagens demonstrativas geradas por IA. A navegação inclui transição da capa para o case, revelação de conteúdo durante a rolagem e acesso ao próximo projeto.

O cabeçalho se esconde ao rolar para baixo e reaparece ao rolar para cima. No desktop, os links ficam visíveis. No celular, ficam em um menu. O rodapé tem margens laterais, cantos superiores arredondados e base alinhada ao fim da página. As animações respeitam a preferência do sistema por movimento reduzido.

## Tecnologias utilizadas

- **Astro 6** para componentes, rotas e geração de páginas estáticas. O arquivo `package-lock.json` registra a versão exata instalada.
- **TypeScript** para os dados dos projetos e os comportamentos da interface.
- **HTML e CSS** para estrutura, layout responsivo, estilos e animações.
- **Astro ClientRouter e View Transitions** para transições entre páginas.
- **Intersection Observer** para identificar a entrada de seções na área visível.
- **Astro Image** para gerar imagens WebP em tamanhos responsivos.
- **npm** para instalar dependências e executar os comandos do projeto.

## Como instalar

### Pré-requisitos

- Node.js **22.12.0 ou superior**. O projeto foi executado com Node.js 24.
- npm, incluído na instalação do Node.js.

### Instalação e desenvolvimento

Abra um terminal na pasta do projeto e instale as dependências.

```powershell
cd C:\Users\PauloAlves\Projetos\portfolio-astro
npm install
npm run dev
```

Abra o endereço informado no terminal. Por padrão, o Astro usa `http://localhost:4321`. As alterações nos arquivos de origem aparecem durante o desenvolvimento.

### Compilação e prévia

```sh
npm run build
npm run preview
```

O build gera o site estático em `dist/`. O comando de prévia serve essa compilação localmente. Rode o build novamente para incluir alterações feitas depois da última compilação.

### Onde editar

| Arquivo ou pasta | Função |
| --- | --- |
| `src/pages/index.astro` | Página inicial e galeria de projetos. |
| `src/pages/projetos/[slug].astro` | Modelo que gera uma página para cada projeto. |
| `src/projects.ts` | Textos, identificadores e informações dos cases. |
| `src/layouts/Base.astro` | Estrutura compartilhada, cabeçalho, menu, rodapé e scripts de navegação. |
| `src/components/Artwork.astro` | Componente das imagens dos projetos. |
| `src/assets/` | Imagens de origem. |
| `src/styles.css` | Estilos, responsividade e animações. |

Edite os arquivos de `src/`. As pastas `dist/` e `.astro/` são geradas pelo Astro, e alterações manuais nelas podem ser substituídas. Essas pastas e `node_modules/` estão no `.gitignore`.

## Devlog

**Antes de qualquer commit, atualize este devlog com a data e um resumo das mudanças incluídas naquele commit.** Inclua a atualização do README no mesmo commit. Use o formato `AAAA-MM-DD` e mantenha as entradas mais recentes primeiro. A regra também está registrada no `AGENTS.md`.

### 2026-12-05

- Refinada a distribuição responsiva do rodapé, com descrição, navegação vertical e crédito com ano gerado automaticamente. Incluídas essas alterações e a documentação do projeto no primeiro commit de refinamento.
- Reestruturado o README com resumo, tecnologias, instalação, comandos e mapa dos principais arquivos.
- Registrada no `AGENTS.md` a obrigação de atualizar o devlog antes de cada commit.
- Remodelado o rodapé com margens laterais, sem margem inferior e com arredondamento apenas nos cantos superiores. O nome ocupa a área principal, seguido por descrição, links e crédito na faixa inferior.
- Implementado o cabeçalho que se esconde na rolagem para baixo e reaparece na rolagem para cima. Ele permanece acessível no topo, durante o uso do menu e ao receber foco pelo teclado.
- Aplicada a paleta preto e branco à interface, com imagens dos projetos coloridas. Adicionados links visíveis no cabeçalho desktop e reservado o botão de menu para o celular.
- Salvo o projeto em `C:\Users\PauloAlves\Projetos\portfolio-astro` e removida a cópia antiga da área de trabalho do Codex.
- Validado o build das três páginas após os ajustes de cabeçalho e rodapé. A última mudança do rodapé e o comportamento de ocultação do cabeçalho ainda aguardam conferência visual no navegador.

### 2026-11-30

- Criada a base em Astro com página inicial e rotas estáticas para os cases Maré e Intervalo.
- Adicionadas transições entre galeria e cases, entrada de títulos, revelação de seções e feedback de interação.
- Incluídos suporte a movimento reduzido e adaptação dos layouts para telas estreitas.
- Ampliados os cases com capítulos, imagens de detalhe, declaração de conceito e navegação para o próximo projeto.
- Geradas quatro imagens demonstrativas e configuradas versões WebP responsivas pelo Astro.
