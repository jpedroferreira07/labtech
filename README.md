<p align="center">
  <img src="logo/labtech-logo.svg" alt="Logo do LabTech" width="320">
</p>

# LabTech

Design do aplicativo do **Laboratório de Tecnologia do Ibmec Barra da Tijuca**, feito no Figma na disciplina de **Design Gráfico e User Experience**.

O LabTech é um aplicativo de celular pensado para os alunos acompanharem o que acontece no laboratório: ver os projetos do lab, enviar os próprios projetos, marcar eventos no calendário e gerenciar o perfil.

> Este repositório documenta o **design** (telas, logo e protótipo). O aplicativo em si não foi desenvolvido.

## Links

- [Protótipo interativo no Figma](https://www.figma.com/proto/950IR04Vy9HjD45UaAFqhG/8003-LabTech-IBMEC---App?node-id=3-2&starting-point-node-id=3%3A2)
- [Arquivo de design no Figma](https://www.figma.com/design/950IR04Vy9HjD45UaAFqhG/8003-LabTech-IBMEC---App?node-id=2-2&p=f&t=H1gYPqWQRqPbJdlg-0)

## Minha participação

- Ajudei em todo o design do aplicativo: telas, navegação e protótipo interativo.
- Criei a **logo** do LabTech.

## Logo

A logo usa letras em estilo pixel, com "LAB" em amarelo e "TECH" em branco e azul, e um mascote robô ao lado. O estilo pixel remete a tecnologia e computação, e o robô dá uma cara amigável ao laboratório. O arquivo vetorial está em [`logo/labtech-logo.svg`](logo/labtech-logo.svg).

## Telas

### Entrada

| Login | Criar conta |
| --- | --- |
| <img src="screens/01-login.jpg" width="200"> | <img src="screens/06-criar-conta.jpg" width="200"> |

- **Login:** e-mail e senha, opção de lembrar a senha, "Esqueceu sua senha?" e entrada com Google, Facebook e GitHub. Quem ainda não tem conta segue para o cadastro.
- **Criar conta:** nome completo, e-mail, senha e confirmação de senha. Quem já tem conta volta ao login pelo link "Entrar".

### Navegação principal

A barra inferior dá acesso às quatro áreas do app: **Início**, **Laboratório**, **Meus Projetos** e **Perfil**.

| Início | Laboratório | Meus Projetos | Perfil |
| --- | --- | --- | --- |
| <img src="screens/02-inicio.jpg" width="160"> | <img src="screens/03-laboratorio.jpg" width="160"> | <img src="screens/04-meus-projetos.jpg" width="160"> | <img src="screens/05-perfil.jpg" width="160"> |

- **Início:** saudação ao aluno, três números do lab (projetos no lab, meus projetos e cursos), acesso rápido a "Projetos do Lab" e "Meus Projetos" e a lista de projetos recentes, com botões de editar e excluir.
- **Laboratório:** lista dos projetos do laboratório, com campo de busca e filtros por área (Todos, ADS, Ciência de Dados e IA e Engenharia de Software).
- **Meus Projetos:** os projetos enviados pelo aluno, cada um com editar e excluir, e o botão "Novo".
- **Perfil:** foto, nome, e-mail e curso do aluno, matrícula e quantidade de projetos enviados, além de "Editar perfil", "Carteirinha virtual", "Meu calendário" e "Sair da conta".

### Projetos

| Editar projeto | Novo projeto |
| --- | --- |
| <img src="screens/07-editar-projeto.jpg" width="200"> | <img src="screens/08-novo-projeto.jpg" width="200"> |

- **Editar projeto:** imagem de capa que pode ser trocada, curso, nome, descrição e status (por exemplo, "Em andamento"), com os botões "Excluir" e "Salvar alterações".
- **Novo projeto:** o mesmo formulário vazio, com envio da imagem de capa, seleção de curso e de status, e os botões "Cancelar" e "Enviar projeto".

### Calendário

| Meu calendário | Novo evento |
| --- | --- |
| <img src="screens/09-calendario.jpg" width="200"> | <img src="screens/10-novo-evento.jpg" width="200"> |

- **Meu calendário:** calendário mensal com os dias que têm evento marcados, o dia selecionado em destaque e a lista de eventos daquele dia, como "Entrega do projeto" e "Reunião do laboratório".
- **Novo evento:** título, data, horário e tipo do evento (Acadêmico, Laboratório ou Pessoal).

## Decisões de design

- **Cores:** azul-marinho como cor principal (botões e barra de navegação) e amarelo como destaque (a logo, o botão "Novo" e o card "Meus Projetos"), a mesma dupla da logo.
- **Cartões claros:** o conteúdo fica em cartões claros sobre fundo suave, com cantos arredondados, para a leitura ficar limpa em tela pequena.
- **Hierarquia:** títulos em destaque, apoio em cinza e ações de risco, como "Excluir" e "Sair da conta", em vermelho com contorno, separadas do botão principal.
- **Login com fundo temático:** foto de tecnologia escurecida atrás do formulário, que conecta o app ao laboratório.
- **Navegação previsível:** a mesma barra inferior em todas as áreas principais e um link "Voltar" ou "Cancelar" nas telas de formulário.

## Estrutura do repositório

```
labtech/
├── logo/
│   └── labtech-logo.svg
├── screens/
│   ├── 01-login.png
│   ├── 02-inicio.png
│   ├── 03-laboratorio.png
│   ├── 04-meus-projetos.png
│   ├── 05-perfil.png
│   ├── 06-criar-conta.png
│   ├── 07-editar-projeto.png
│   ├── 08-novo-projeto.png
│   ├── 09-calendario.png
│   └── 10-novo-evento.png
└── README.md
```

As capturas são do protótipo do Figma. Os dados que aparecem nas telas (nome, e-mail, matrícula e projetos) são exemplos do protótipo.
