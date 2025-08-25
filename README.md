# 🌱 Descarte Aqui

[![Open in Visual Studio Code](https://classroom.github.com/assets/open-in-vscode-2e0aaae1b6195c2367325f4f02e2d04e9abb55f0b24a779b69b11b9e10269abc.svg)](https://classroom.github.com/online_ide?assignment_repo_id=18966486&assignment_repo_type=AssignmentRepo)

Uma plataforma web que conecta pessoas aos locais de coleta e descarte adequados para diferentes tipos de resíduos, promovendo a conscientização ambiental e facilitando o descarte correto.

## 📋 Sobre o Projeto

O **Descarte Aqui** é uma solução web desenvolvida para resolver o problema da falta de informação sobre onde descartar corretamente diferentes tipos de lixo. A plataforma oferece:

- 🗺️ **Mapa interativo** com pontos de coleta georreferenciados
- 🗂️ **Filtros por tipo de resíduo** (papel, plástico, metal, vidro, eletrônicos, etc.)
- 📚 **Conteúdo educativo** sobre reciclagem e descarte correto
- 🎯 **Quiz interativo** para testar conhecimentos
- 💬 **Sistema de comentários** e avaliações dos locais
- 👤 **Cadastro de usuários** para funcionalidades personalizadas

## 🚀 Funcionalidades Principais

### 🔍 Busca e Localização

- Visualização de pontos de coleta em mapa interativo
- Filtros por tipo de material e localização
- Busca por nome, endereço ou tipo de resíduo
- Detalhes completos dos locais (horários, materiais aceitos, contatos)

### 📖 Educação Ambiental

- Guia completo dos tipos de lixo e como descartá-los
- Quiz educativo sobre reciclagem
- Dicas e curiosidades sobre sustentabilidade

### 👥 Comunidade

- Sistema de login e cadastro
- Comentários e avaliações dos locais
- Perfil personalizado do usuário

## 🛠️ Tecnologias Utilizadas

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Backend**: Node.js, Express.js
- **Banco de Dados**: JSON Server
- **Mapas**: Leaflet.js
- **Containerização**: Docker
- **Servidor Web**: Nginx
- **SSL**: Certbot (Let's Encrypt)

## 📁 Estrutura do Projeto

```
DescarteAqui/
├── codigo/                 # Código fonte da aplicação
│   ├── db/                # Banco de dados JSON
│   ├── public/            # Arquivos estáticos (HTML, CSS, JS)
│   ├── index.js           # Servidor Express
│   └── package.json       # Dependências Node.js
├── docs/                  # Documentação do projeto
├── docker-compose.yml     # Configuração Docker
├── Dockerfile            # Imagem Docker
└── nginx.conf            # Configuração Nginx
```

## 🚀 Como Executar

### Pré-requisitos

- Node.js (versão 14 ou superior)
- npm ou yarn
- Docker e Docker Compose (opcional)

### Execução Local

1. **Clone o repositório**

   ```bash
   git clone https://github.com/ICEI-PUC-Minas-CC-TI/ti1-2025-1-t2-manha-descarteaqui.git
   cd DescarteAqui
   ```

2. **Instale as dependências**

   ```bash
   cd codigo
   npm install
   ```

3. **Execute a aplicação**

   ```bash
   npm start
   ```

4. **Acesse no navegador**
   ```
   http://localhost:3000
   ```

### Execução com Docker

1. **Execute com Docker Compose**

   ```bash
   docker-compose up -d
   ```

2. **Acesse no navegador**
   ```
   http://localhost:3000
   ```

## 📊 Banco de Dados

A aplicação utiliza um banco de dados JSON com as seguintes estruturas principais:

- **Cidades**: Informações geográficas das cidades cadastradas
- **Locais**: Pontos de coleta com coordenadas e detalhes
- **Tipos de Lixo**: Categorias e orientações de descarte
- **Usuários**: Cadastro e perfis dos usuários
- **Quiz**: Questionários educativos
- **Comentários**: Avaliações dos locais pelos usuários

## 🎯 Casos de Uso

- **Cidadãos**: Encontrar locais próximos para descartar resíduos
- **Empresas**: Localizar pontos adequados para descarte empresarial
- **Educadores**: Usar o quiz e conteúdo educativo em sala de aula
- **Administradores**: Gerenciar pontos de coleta e usuários

## 👥 Equipe de Desenvolvimento

### Alunos

- **Mateus de Sousa Santos** - [GitHub](https://github.com/JomiAguiar)
- **Guilherme Pereira Da Costa** - [GitHub](https://github.com/Guilpc)
- **Samuel Vieira** - [GitHub](https://github.com/samuellucasrodrigues)
- **João Miguel Aguiar Alkmin** - [GitHub](https://github.com/JomiAguiar)
- **Gabriel Lima Emerique Caldeira** - [GitHub](https://github.com/Caldeira-Byte)

### Professores

- **Luciana Mara Freitas Diniz**
- **Hayala Nepomuceno Curto**
- **Wesley Dias Maciel**

## 📚 Documentação

Para mais detalhes sobre o projeto, consulte a [documentação completa](./docs/README.md) que inclui:

- Análise de requisitos
- Design thinking e metodologia
- Wireframes e protótipos
- Estruturas de dados detalhadas
- Casos de uso e funcionalidades

## 🌟 Contribuindo

1. Faça um fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença ISC. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## 🔗 Links Úteis

- [Protótipo Interativo](https://marvelapp.com/prototype/73826jh/screen/97466553)
- [Vídeo de Apresentação](https://www.youtube.com/watch?v=i7ToxVXRl_g)
- [Documentação de Design Thinking](docs/processo-dt.pdf)

---

<div align="center">
  <img src="./docs/images/capa.png" alt="Capa do projeto" width="400">
  <br>
  <em>Contribuindo para um futuro mais sustentável 🌍</em>
</div>
