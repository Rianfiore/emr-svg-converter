# EMR SVG Converter

Ferramenta web que transforma um SVG em componente React (TSX) já preso ao tema do design system: cada cor em hexadecimal que existe na paleta vira o token correspondente (`theme.colors.brand.*`), lido com o hook `useTheme` do styled-components.

Criei em 2023 na Eu Médico Residente para acabar com o trabalho manual de adicionar ícones ao EMR Design System.

## Como funciona

1. Cole o SVG no editor da esquerda.
2. Clique em **Converter**.
3. O editor da direita mostra o componente TSX com os tokens de tema, e o preview renderiza o resultado.

Cores que não existem na paleta continuam em hexadecimal.

## Stack

- Next.js 13 (app router), React 18 e TypeScript
- styled-components com tema
- react-ace para os editores de código
- SVGR e SVGO

## Decisões

- **Clean Architecture no núcleo:** entidade `SvgConverter`, caso de uso `ConvertSvgToReactComponentUseCase` e gateway separados em `src/.core`, para trocar o motor de conversão sem mexer na interface.
- **Mapeamento de cores isolado em utilitários puros** (`getThemeTokenByHexColor`, `applyThemeTokensToComponent`, `applyUseThemeHookToComponent`), fáceis de testar e de adaptar para outra paleta.

## Como rodar

```bash
yarn
yarn dev
```

Abra http://localhost:3000.

## Status

Projeto de 2023, sem manutenção ativa. A paleta em `src/styles/theme.tsx` é a do EMR Design System; para usar com outro design system, troque essa paleta.
