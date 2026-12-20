# Super Evento DevOps

Exercício de DevOps: o site simples de um evento fictício, usado para praticar o fluxo do Git com branches, pull
requests e resolução de conflitos.

## O que faz

- `index.html`: página do evento, com link para `palestrantes.html`, a lista de palestrantes.
- `login.js` e `logoff.js`: simulam login e logoff no console, com um usuário de teste fixo no código.
- `.gitignore`: deixa `senhas.txt` e arquivos `.log` fora do repositório.

O histórico mostra o exercício: as branches `feature/login` e `feature/logoff` entraram na `main` por pull requests,
e os commits seguem o padrão Conventional Commits (`feat:`, `fix:`, `chore:`).

## Tecnologias

HTML, JavaScript (Node.js para os scripts), Git e GitHub.

## Como rodar

Abra o `index.html` no navegador. Para ver os scripts no terminal, com o Node.js instalado, rode `node login.js` e
`node logoff.js`.

## Autor

Arthur Cintra de Lacerda: [portfólio](https://arthur-cintra.vercel.app) e [GitHub](https://github.com/ThurCintra).
