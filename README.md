<p align="center">
  <img src="marketplace-icon.png" alt="Logo Slick Icon Theme" width="128">
</p>

<h1 align="center">Slick Icon Theme</h1>

<p align="center">Ícones limpos para arquivos e pastas do Explorer.</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=EstevamSouza.slick-icon-theme"><img alt="Visual Studio Marketplace" src="https://img.shields.io/badge/Marketplace-0.0.2-0078D4"></a>
  <a href="https://github.com/estevam5s/slick-icon-theme/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/estevam5s/slick-icon-theme/actions/workflows/ci.yml/badge.svg"></a>
  <img alt="VS Code" src="https://img.shields.io/badge/VS%20Code-1.0.0%2B-2C2C32">
</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=EstevamSouza.slick-icon-theme">Marketplace</a> ·
  <a href="https://lojaextensoes.sysresearch.com.br/itens/EstevamSouza.slick-icon-theme">Encaixe</a> ·
  <a href="CHANGELOG.md">Mudanças</a> ·
  <a href="https://github.com/estevam5s/slick-icon-theme/issues">Problemas</a>
</p>

Um tema de ícones simples, com poucos traços, que ajuda a achar o arquivo pelo formato e pela cor.

## Índice

- [Instalação](#instalação)
- [Como usar](#como-usar)
- [Ícones](#ícones)
- [Desenvolvimento](#desenvolvimento)
- [Publicação e CI](#publicação-e-ci)
- [Problemas e sugestões](#problemas-e-sugestões)
- [Licença](#licença)

## Instalação

No VS Code, abra o painel de extensões (`Ctrl+Shift+X`), procure por **Slick Icon Theme** e clique em **Instalar**. Pelo terminal:

```bash
code --install-extension EstevamSouza.slick-icon-theme
```

Também dá para baixar o `.vsix` nas [releases](https://github.com/estevam5s/slick-icon-theme/releases) ou na [página da extensão na Encaixe](https://lojaextensoes.sysresearch.com.br/itens/EstevamSouza.slick-icon-theme) e usar **Instalar do VSIX** no menu do painel de extensões.

## Como usar

1. Abra a paleta de comandos.
2. Rode `Preferences: File Icon Theme`.
3. Escolha **Slick**.

## Ícones

![Ícones do tema](docs/icones.png)

O tema tem 58 ícones e reconhece 94 extensões e 0 nomes de arquivo.

## Desenvolvimento

```bash
git clone https://github.com/estevam5s/slick-icon-theme.git
cd slick-icon-theme
node scripts/verificar.mjs   # confere arquivos, JSON, comandos e chaves esquecidas
npm run empacotar             # gera o .vsix
```

Para testar no editor, abra a pasta no VS Code e aperte `F5`, ou instale o `.vsix` gerado com `code --install-extension slick-icon-theme-0.0.2.vsix`.

## Publicação e CI

Cada envio para a `main` passa pelo [GitHub Actions](.github/workflows/ci.yml): confere a extensão e gera o pacote.

Uma tag de versão publica:

```bash
npm version patch            # sobe a versão e cria a tag
git push --follow-tags
```

Se a versão do `package.json` ainda não saiu, crie só a tag: `git tag v0.0.2 && git push origin v0.0.2`.

O fluxo envia o `.vsix` e o código para a [Encaixe](https://lojaextensoes.sysresearch.com.br), que publica no Visual Studio Marketplace, e cria a release aqui com o pacote anexado. O repositório não guarda senha: a loja confere a identidade que o próprio GitHub assina em cada execução e só aceita a extensão deste repositório. Antes de criar a tag, escreva a versão nova no [CHANGELOG.md](CHANGELOG.md).

## Problemas e sugestões

Abra uma [issue](https://github.com/estevam5s/slick-icon-theme/issues) com a versão do VS Code, o que você fez e o que esperava ver. O que mudou em cada versão está no [CHANGELOG.md](CHANGELOG.md).

## Licença

Ainda sem licença definida. Enquanto isso, valem os direitos autorais padrão.
