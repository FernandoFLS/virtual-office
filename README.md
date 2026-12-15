# 🏢 Fogaça.dev Virtual Office

Um escritório virtual multiplayer, desenvolvido para explorar novas formas de interação e colaboração em ambientes digitais.

O **Fogaça.dev Virtual Office** é um projeto pessoal de desenvolvimento web que busca proporcionar uma experiência de escritório compartilhado diretamente pelo navegador. Nele, os participantes podem explorar os ambientes, interagir com outros visitantes, conversar em tempo real e compartilhar suas telas em estações de trabalho.

O projeto está em desenvolvimento e atualmente funciona como uma demonstração pública e experimental de suas funcionalidades.

\<p align="center">
&#x20; \<strong>🌐 Um espaço virtual para trabalhar, conversar e compartilhar.\</strong>
\</p>

---

## 🚀 Demonstração

Acesse o escritório virtual:

[**Fogaça.dev Virtual Office**](https://fernandofls.github.io/virtual-office/)

Não é necessário instalar programas ou criar uma conta. Basta acessar o ambiente, escolher um nome e entrar.

---

## ✨ Funcionalidades

### 🌎 Ambiente multiplayer

- Entrada de visitantes sem necessidade de cadastro.
- Movimentação dos personagens em tempo real.
- Sincronização de presença e posições entre participantes.
- Ambientes e espaços compartilhados.
- Personalização de personagens.

### 💬 Comunicação

- Chat público em tempo real.
- Emotes e interações entre visitantes.
- Indicador de participantes conectados.
- Notificações opcionais de mensagens.

### 🖥️ Compartilhamento de tela

- Estações de compartilhamento distribuídas pelo escritório.
- Transmissão de tela utilizando WebRTC.
- Possibilidade de compartilhar áudio, conforme a disponibilidade do navegador e a fonte selecionada.
- Controle para silenciar ou reativar o áudio capturado.
- Visualização das transmissões por outros participantes da mesma estação.

### 🪑 Interações com o ambiente

- Interação com cadeiras, bancos, poltronas e outros móveis.
- Possibilidade de sentar e deitar em locais específicos.
- Diferentes ambientes e estações de trabalho.
- Sistema de colisões para controlar a movimentação pelo mapa.

### 🎮 Controles e navegação

- Movimentação utilizando WASD ou as setas do teclado.
- Controles adaptados para dispositivos com tela sensível ao toque.
- Câmera com modo de acompanhamento e visão geral.
- Controles de zoom e reposicionamento.

---

## 🛠️ Tecnologias utilizadas

O projeto utiliza tecnologias web e recursos de comunicação em tempo real.

| Tecnologia   | Aplicação                                       |
| ------------ | ----------------------------------------------- |
| HTML5        | Estrutura da aplicação                          |
| CSS3         | Interface, layout e responsividade              |
| JavaScript   | Lógica e funcionamento do escritório            |
| Canvas API   | Renderização do ambiente e dos personagens      |
| MQTT.js      | Comunicação e sincronização multiplayer         |
| MQTT / EMQX  | Broker utilizado na comunicação em tempo real   |
| WebRTC       | Transmissão de tela e áudio entre participantes |
| STUN         | Auxílio no estabelecimento das conexões WebRTC  |
| GitHub Pages | Hospedagem e publicação do projeto              |

O projeto utiliza uma arquitetura predominantemente front-end, sem exigir um servidor próprio de aplicação para executar a demonstração atual.

---

## 🧱 Estrutura do projeto

O repositório mantém uma estrutura simples:

```text
virtual-office/
│
├── index.html
├── README.md
│
└── projects/
    └── virtual-office.html
```

- `index.html`: ponto de entrada principal do escritório virtual.
- `README.md`: documentação e apresentação do projeto.
- `projects/virtual-office.html`: arquivo adicional do projeto.

---

## 💻 Executando localmente

O projeto pode ser executado localmente utilizando um servidor HTTP simples.

### 1. Clone o repositório

```bash
git clone https://github.com/FernandoFLS/virtual-office.git
```

### 2. Entre na pasta

```bash
cd virtual-office
```

### 3. Inicie um servidor local

Com Python instalado:

```bash
python -m http.server 8000
```

### 4. Acesse pelo navegador

```text
http://localhost:8000
```

É necessário ter conexão com a internet para utilizar os serviços externos de comunicação e bibliotecas carregadas pelo projeto.

Para utilizar o compartilhamento de tela, acesse por um contexto seguro, como HTTPS ou localhost, e conceda as permissões solicitadas pelo navegador.

---

## 📌 Escopo atual e limitações

O Fogaça.dev Virtual Office está sendo desenvolvido inicialmente como um ambiente público e demonstrativo.

Por essa razão, algumas funcionalidades ainda não fazem parte da versão atual:

- Sistema de cadastro e autenticação de usuários.
- Painel de administração.
- Gerenciamento de administradores e moderadores.
- Ferramentas administrativas de moderação.
- Estrutura privada de gerenciamento do escritório.

Esses recursos fazem parte de possíveis etapas futuras de evolução do projeto.

**Atenção:** a demonstração utiliza um broker MQTT público. Nomes, mensagens e informações transmitidas no ambiente não devem ser considerados privados. Não compartilhe senhas, dados pessoais ou informações sensíveis.

---

## 🗺️ Próximos passos

O desenvolvimento seguirá de forma incremental, priorizando a experiência dos visitantes e a evolução das funcionalidades existentes.

Algumas ideias para futuras versões:

- Aprimoramento da estabilidade multiplayer.
- Novas interações com o ambiente.
- Expansão dos espaços e estações de trabalho.
- Melhorias na experiência de comunicação.
- Desenvolvimento de uma infraestrutura privada para administração e gerenciamento.
- Implementação de permissões e ferramentas de moderação na futura versão privada.

---

## 👨‍💻 Sobre o projeto

O **Fogaça.dev Virtual Office** é um projeto pessoal desenvolvido por **Fernando Fogaça**, estudante de Ciência da Computação e entusiasta de desenvolvimento web e tecnologia.

A iniciativa surgiu como uma oportunidade de transformar conhecimentos teóricos em uma aplicação prática, explorando conceitos como:

- Desenvolvimento de aplicações web.
- Comunicação em tempo real.
- Sistemas multiplayer.
- WebRTC e transmissão de mídia.
- Integração entre tecnologias.
- Experiência e interação do usuário.

Mais do que um produto finalizado, este projeto representa um processo contínuo de aprendizado, experimentação e evolução.

---

\<p align="center">   Desenvolvido com 💜 por \<strong>Fernando Fogaça\</strong>   \<br>   \<a href="[https://github.com/FernandoFLS](https://github.com/FernandoFLS)">GitHub\</a>   ·   \<a href="[https://www.linkedin.com/in/fernandoflsbr/](https://www.linkedin.com/in/fernandoflsbr/)">LinkedIn\</a> \</p>

\<p align="center">   \<strong>FOGAÇA.DEV // SYSTEM ONLINE\</strong> \</p>
