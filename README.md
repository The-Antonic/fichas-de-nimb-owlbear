<p align="center">
  <img src="banner.svg" alt="Fichas de Nimb para Owlbear Rodeo" width="100%">
</p>

<p align="center">
  <img alt="Owlbear Rodeo SDK 3" src="https://img.shields.io/badge/Owlbear%20Rodeo-SDK%203-d13235?style=flat-square">
  <img alt="Hospedado no GitHub Pages" src="https://img.shields.io/badge/GitHub%20Pages-online-2a2427?style=flat-square">
  <img alt="Licença MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-3b3437?style=flat-square">
</p>

# Fichas de Nimb para Owlbear Rodeo

Extensão simples que coloca o [Fichas de Nimb](https://fichasdenimb.com.br/) na barra de extensões do Owlbear Rodeo. Com um clique você abre o site dentro da própria mesa, sem trocar de aba.

Ela não recria o site, não guarda dados e não faz rolagens. Só abre o Fichas de Nimb.

## Como funciona

Ao clicar no d20 da barra de extensões, abre um painel pequeno com dois botões:

| Botão | O que faz |
| --- | --- |
| **Abrir na mesa** | Abre `fichasdenimb.com.br` num modal do Owlbear (`OBR.modal.open()`). |
| **Abrir em nova aba** | Abre o site numa aba do navegador (`window.open()`). |

## Instalar no Owlbear Rodeo

1. No Owlbear Rodeo, abra o menu do perfil e entre em **Extensions**.
2. Escolha adicionar uma extensão personalizada e cole esta URL:

   ```
   https://the-antonic.github.io/fichas-de-nimb-owlbear/manifest.json
   ```

3. Ative a extensão na sala. O d20 aparece na barra de extensões.

## Se a janela da mesa ficar em branco

Alguns sites não permitem ser exibidos dentro de outra página. Se o modal abrir em branco, o Fichas de Nimb está bloqueando isso e a extensão não tem como contornar. Use **Abrir em nova aba**.

Mesmo quando o modal carrega, os navegadores costumam separar o armazenamento de sites exibidos dentro de outra página. Fichas salvas no modal podem não aparecer quando você abrir o site numa aba normal, e um login com janela extra pode não funcionar ali. Teste antes de usar numa sessão.

## Arquivos

```
.
├── index.html      # painel da extensão (botões e chamada ao SDK)
├── manifest.json   # descrição da extensão para o Owlbear
├── icon.svg        # ícone da barra de extensões
├── banner.svg      # imagem deste README
├── README.md
└── LICENSE
```

## Publicar a sua própria cópia

1. Faça um fork ou copie os arquivos para um repositório público.
2. Em **Settings → Pages**, publique a branch `main` na pasta `/ (root)`.
3. No `manifest.json`, troque `the-antonic` e `fichas-de-nimb-owlbear` pelo seu usuário e pelo nome do repositório nas três URLs.
4. Use a URL do seu `manifest.json` para instalar no Owlbear.

## Créditos

- Estrutura baseada no projeto [cris-owlbear](https://github.com/emixiszao/cris-owlbear), de emixiszao.
- [Fichas de Nimb](https://fichasdenimb.com.br/) é criado por Yuri Alessandro.
- Tormenta 20 é uma marca da Jambô Editora.

Este é um projeto não oficial e não tem ligação com o Fichas de Nimb, a Jambô Editora ou o Owlbear Rodeo.

## Licença

[MIT](LICENSE)
