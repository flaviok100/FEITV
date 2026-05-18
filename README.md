 FEI TV — Sistema de Busca e Gerenciamento de Vídeos

 1. Descrição do Projeto

O projeto FEI TV foi desenvolvido em Java utilizando arquitetura MVC, interface gráfica Swing e banco de dados PostgreSQL.

O sistema simula uma plataforma de vídeos semelhante a um serviço de streaming, permitindo que usuários realizem buscas de vídeos, registrem curtidas/descurtidas e gerenciem listas de reprodução favoritas.

O objetivo principal do projeto foi aplicar os conceitos de:

- Programação Orientada a Objetos
- Java Swing
- JDBC
- PostgreSQL
- Arquitetura MVC
- Persistência de dados
- Manipulação de interface gráfica

---

 2. Tecnologias Utilizadas

 Linguagem
- Java JDK 21

 IDE
- Apache NetBeans

 Banco de Dados
- PostgreSQL

 Bibliotecas
- JDBC PostgreSQL Driver

---

 3. Estrutura do Projeto

O sistema foi organizado utilizando o padrão MVC:

 Model
Responsável pelas entidades do sistema.

Exemplos:
- Cliente
- Video
- Favorito

---

 View
Responsável pela interface gráfica Swing.

Exemplos:
- MinhaFeiTv
- GerenciarFavoritos
- TelaLogin

---

 Controller
Responsável pela lógica do sistema.

Exemplos:
- ControleBuscarVideo
- ControleFavoritos
- ControleLogin

---

 DAO
Responsável pela comunicação com o banco de dados.

Exemplos:
- VideoDAO
- FavoritoDAO
- ClienteDAO
- Conexao

---

 4. Funcionalidades Implementadas

 4.1 Buscar Vídeos

O usuário pode pesquisar vídeos informando:

- Assunto
- Canal

O sistema consulta o banco PostgreSQL e informa se o vídeo foi localizado.

 Métodos Utilizados
- consultar()
- buscarVideo()

---

 4.2 Registrar Curtida

O usuário pode registrar curtidas nos vídeos.

Ao clicar no botão CURTIDA:
- o sistema atualiza o banco
- incrementa o valor da coluna curtida

 Método DAO
```sql
UPDATE tbvideo
SET curtida = curtida + 1
WHERE assunto = ? AND canal = ?
