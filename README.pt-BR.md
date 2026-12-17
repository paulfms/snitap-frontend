# Snitap

[English](./README.md) · **Português** · [Demonstração](https://paulfms.github.io/projeto-snitap-frontend/)

## Sobre

Página de patins que apresenta a marca por meio de texto animado, fotos em camadas e uma galeria de uso do produto.

## Capturas em diferentes dispositivos

![Snitap · Desktop](./docs/screenshots/desktop.jpg)

| Tablet | Celular |
| --- | --- |
| ![Snitap · Tablet](./docs/screenshots/tablet.jpg) | ![Snitap · Celular](./docs/screenshots/mobile.jpg) |

## Tecnologias e estrutura

| Local | Responsabilidade |
| --- | --- |
| [`index.html`](./index.html) | Organiza a apresentação do produto, o banner e a galeria de fotos. |
| [`styles`](./styles) | O CSS controla a composição, as transições e as animações por quadros-chave. |

[Notas e agradecimentos originais do projeto](https://github.com/paulfms/projeto-snitap-frontend/blob/5ea4722581c77498e262803aeeae92d9e3263e38/README.md)

## Como testar localmente

Na raiz do repositório, sirva os arquivos com Python 3 e abra <http://localhost:8000>.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Observe o texto animado no início da página, role até a galeria e passe o mouse sobre uma foto.
