# Como contribuir

Obrigado pelo interesse no site do Veredas Linux! Correções de texto, melhorias de acessibilidade, layout e traduções são bem-vindas.

## Antes de começar

- Para mudanças grandes, abra uma [issue](../../issues) primeiro e descreva a ideia.
- Leia o [Código de Conduta](CODE_OF_CONDUCT.md).

## Fluxo

1. Faça um fork do repositório e crie uma branch a partir da `main`:
   ```sh
   git checkout -b fix/descricao-curta
   ```
2. Faça as mudanças. O site é HTML, CSS e JS puros, sem build.
3. Teste localmente:
   ```sh
   python -m http.server 8000
   # abra http://localhost:8000
   ```
4. Abra um Pull Request para a `main` preenchendo o modelo.

Ninguém faz push direto na `main`: toda mudança entra por Pull Request e precisa da aprovação do mantenedor ([CODEOWNERS](.github/CODEOWNERS)). O merge é feito por *squash*.

## Boas práticas

- Mantenha os caminhos relativos (o site roda em subpasta no GitHub Pages).
- Prefira PRs pequenos e com um único objetivo.
- Em mudanças visuais, anexe prints de antes e depois.
- Não adicione dependências externas (CDNs, frameworks) sem discutir antes em uma issue.
- Responda e resolva os comentários da revisão; o merge só acontece com todas as conversas resolvidas.

## Licença

Ao contribuir, você concorda que sua contribuição será licenciada sob a [Licença MIT](LICENSE).
