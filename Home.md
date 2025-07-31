<h1 align="center">Projeto final POS 2024</h1>
<p align="center">Projeto final desenvolvido para o encerramento da disciplina Programação Orientada a Serviços</p>
<p align="center"><b>Dupla:</b> Wenderson da Silva e Izac do Nascimento</p>



## Sobre
Esse projeto busca criar uma API com um comportamento parecido com a [JSON Placeholder](https://jsonplaceholder.typicode.com/). Nessa API, é possível realizar cadastro de usuários, to-dos, álbuns e fotos.

### Tecnologias
![Static Badge](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=green)
![Static Badge](https://img.shields.io/badge/django%20rest-ff1709?style=for-the-badge&logo=django&logoColor=white)
![Static Badge](https://img.shields.io/badge/Node%20js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Static Badge](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Static Badge](https://img.shields.io/badge/React_Router-CA4245?style=for-the-badge&logo=react-router&logoColor=white)

## Execução
### Como funciona
- Para criar uma *todo*, é necessário ter no mínimo um usuário cadastrado.
- Para criar um álbum também precisa de ao menos um usuário cadastrado.
- Para cadastrar fotos, é preciso ter ao menos um álbum criado.
### Rotas e JSON's
#### Users
```json
{
    "id": number,
    "name": string
}
```
- `GET /api/users/` - Listar usuarios
- `POST /api/users/` - Criar usuario
- `PUT /api/users/<id>/` - Atualizar usuario
- `DELETE /api/users/<id>/` - Deletar usuario

#### Todos
```json
{
    "id": number,
    "title": "string",
    "user": "string",
    "user_id": int,
    "is_complete": boolean,
}
```
- `GET /api/todos/` - Listar todos
- `POST /api/todos/` - Criar todo
- `PUT /api/todos/<id>/` - Atualizar todo
- `DELETE /api/todos/<id>/` - Deletar todo

#### Photos
```json
{
    "id": number,
    "title": "string",
    "url": "string",
    "album": "string",
}
```
- `GET /api/photos/` - Listar fotos
- `POST /api/photos/` - Criar foto
- `PUT /api/photos/<id>/` - Atualizar foto
- `DELETE /api/photos/<id>/` - Deletar foto

#### Albuns
```json
{
    "id": number,
    "title": "string",
    "user": "string",
    "user_id": int,
}
```
- `GET /api/albuns/` - Listar albuns
- `GET /api/albuns/<id>/photos/` - Listar fotos de um album
- `POST /api/albuns/` - Criar album
- `PUT /api/albuns/<id>/` - Atualizar album
- `DELETE /api/albuns/<id>/` - Deletar album

## Referências
- [Django](https://docs.djangoproject.com/en/5.2/)
- [Django Rest Framework](https://www.django-rest-framework.org/)
- [React](https://react.dev/)
- [React Router v6.30.1](https://reactrouter.com/6.30.1)

## Colaboradores

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/izacnascimento" title="Izac do Nascimento">
        <img src="https://avatars.githubusercontent.com/u/115838994?v=4" width="100px;" alt="collaborators pictures"/><br>
        <sub>
          <b>Izac do Nascimento</b>
        </sub>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/devwenderson" title="Wenderson Nascimento">
        <img src="https://avatars.githubusercontent.com/devwenderson" width="100px;" alt="collaborators pictures"/><br>
        <sub>
          <b>Wenderson Nascimento</b>
        </sub>
      </a>
    </td>
  </tr>
</table>