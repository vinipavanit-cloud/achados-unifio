# Achados e Perdidos UNIFIO — documentação técnica

## Integrantes

| Nome | RA |
| --- | --- |
| Luís Miguel Cassoni | 273195 |
| Luiz Henrique Azevedo Campese | 273740 |
| Vinicius Pavani Tossi | 271145 |
| Vinicius Francisco dos Santos Ramos | 272586 |

O sistema reúne avisos de objetos perdidos e encontrados no campus. Quem publica identifica o local da ocorrência e escolhe quais dos seus contatos deseja divulgar naquele aviso. Quem procura um objeto pode pesquisar as publicações e consultar esses contatos para combinar a devolução.

## Instruções de acesso

Abra a [tela de login do Achados e Perdidos UNIFIO](https://achados-unifio-roan.vercel.app/entrada/login).

**Com o back-end ativo.** A API roda em um GitHub Codespace temporário. Para testar o sistema completo, peça a um dos integrantes do grupo que inicie o Codespace e a API. Em seguida, entre com uma das contas de teste abaixo.

| Perfil | E-mail | Senha | O que testar |
|---|---|---|---|
| Usuário | `usuario01@unifio.edu.br` | `senhaforte123` | Cadastrar contatos, publicar um aviso e gerenciar as próprias publicações. |
| Administrador | `administrador01@unifio.edu.br` | `senhateste456` | Acessar o painel com os indicadores do sistema e gerenciar publicações de outros usuários. |

**Com o back-end desligado.** Na tela de login, selecione **Entrar como visitante**. Esse modo permite explorar grande parte das funcionalidades com dados simulados no navegador, sem precisar iniciar o Codespace ou informar credenciais.

| Referência | Versão analisada em 29/11/2026 |
|---|---|
| Interface Angular | [vinipavanit-cloud/achados-unifio · 55b94f6](https://github.com/vinipavanit-cloud/achados-unifio/tree/55b94f6e22e4edbd60ccb5e2bce1afd830ecff40) |
| API Spring Boot | [luis-miguel-cassoni-prof/projeto-integrador-back-end · 549de87](https://github.com/luis-miguel-cassoni-prof/projeto-integrador-back-end/tree/549de874d244e0c4b54881dae819582f6ec1b922) |
| Aplicação publicada | [Abrir a tela de login na Vercel](https://achados-unifio-roan.vercel.app/entrada/login) |

## Arquitetura e implantação

A interface é uma aplicação Angular 22 com TypeScript, Angular Material e RxJS. Os módulos de entrada e da área interna são carregados sob demanda. Os componentes chamam serviços em `src/app/core`, que concentram os contratos TypeScript e as requisições HTTP. A API usa Java 21, Spring Boot 4.1.2, Spring Security, Spring Data JPA e MySQL.

| Componente | Responsabilidade |
|---|---|
| Angular Router e guards | Carregar as telas, encaminhar visitantes sem sessão local ao login e restringir a rota do painel no cliente. |
| Interceptadores HTTP | Encaminhar chamadas ao simulador quando o modo visitante está ativo. No fluxo real, incluir credenciais e acrescentar o token CSRF nas operações de escrita. |
| Proxy da interface | Receber chamadas sob `/backend` na mesma origem da página e encaminhá-las à API sem esse prefixo. Por exemplo, `/backend/publicacao/minhas` chega ao Spring como `/publicacao/minhas`. |
| Controllers e DTOs | Receber parâmetros e corpos de requisição, validar entradas e devolver representações próprias para o cliente. O login é processado pelo filtro do Spring Security. |
| Services, repositories e entidades | Aplicar as regras de autoria, contatos e publicação, consultar dados com Spring Data e mapear o domínio para o MySQL com JPA. |

No deploy, a primeira regra de `vercel.json` encaminha `/backend/:path*` à porta 8080 de um GitHub Codespace específico. A segunda entrega `index.html` para as rotas da interface, inclusive quando o usuário abre um link diretamente. A página de login respondeu com HTTP 200 na consulta. A operação com dados reais depende da disponibilidade do Codespace e do banco.

## Telas e navegação

| Rota Angular | Comportamento |
|---|---|
| `/entrada/login` e `/entrada/cadastro` | Entrar com e-mail e senha ou criar uma conta institucional. A raiz `/` redireciona para o login. |
| `/entrada/recuperar-senha`, `/entrada/confirmar-codigo`, `/entrada/nova-senha` | Telas de recuperação. Nesta revisão, a navegação existe, mas a API não implementa envio de código nem redefinição da senha. |
| `/inicio` e `/inicio/pesquisar` | Consultar avisos. A pesquisa filtra nome ou descrição, tipo e status no navegador. O serviço carrega a primeira página com até 1.000 publicações, em ordem decrescente de ID. |
| `/inicio/detalhe/:id` | Consultar uma publicação e os contatos que o autor disponibilizou nela. |
| `/inicio/contatos` e `/inicio/publicar` | Manter os próprios contatos e selecionar pelo menos um ao publicar um aviso. |
| `/inicio/minhas-publicacoes` | Consultar e gerenciar os avisos do usuário autenticado. |
| `/inicio/dashboard` | Exibir totais de usuários, publicações ativas e finalizadas, itens perdidos e encontrados. A interface e a API verificam a permissão administrativa. |

**Modo visitante.** A tela de login consulta o endpoint de CSRF com limite de cinco segundos para verificar a disponibilidade do servidor. Ao entrar como visitante, o Angular ativa o `MockBackendService`, que trata as chamadas de `/backend` no navegador. O visitante recebe um perfil administrativo simulado para explorar também o painel. Os dados ficam em `sessionStorage` e são descartados ao sair desse modo.

## Diagrama de classes do domínio

A figura mostra as relações entre as cinco entidades do domínio e os valores possíveis de status, tipo de publicação e permissão do usuário.

![Diagrama de classes de Achados e Perdidos UNIFIO](mermaid-diagram%20%281%29.png)

Cada linha de `publicacao_contato` registra a escolha de um contato para um aviso. Assim, um autor pode divulgar o mesmo contato em dois avisos e escolher outro para um terceiro. `@EmbeddedId` e `@MapsId` mapeiam o par de IDs como chave primária. A coleção da publicação usa cascata e remoção de órfãos, de modo que remover um vínculo preserva o contato cadastrado.

| Tipo do domínio | Valores e significado |
|---|---|
| `Permissao` | `USUARIO` e `ADMIN`. O cadastro público atribui `USUARIO`. |
| `TipoPublicacao` | `PERDIDO` e `ENCONTRADO` descrevem a ocorrência. |
| `StatusPublicacao` | `ATIVA` e `FINALIZADA` descrevem o andamento do aviso. |

## Sessão e autorização

1. O cliente obtém um token em `GET /usuario/autenticacao/csrf` e mantém o cookie de sessão nas requisições seguintes.
2. Para entrar, envia `POST /usuario/autenticacao/login` com `Content-Type: application/x-www-form-urlencoded`, os campos `email` e `senha` e o cabeçalho `X-CSRF-TOKEN`. Sucesso retorna 200. Credenciais inválidas retornam 401.
3. Após o login, o Angular renova o token CSRF e consulta `GET /usuario/me`. O servidor identifica o usuário pela sessão. A interface guarda um resumo em `sessionStorage` para exibir o nome e controlar a navegação.
4. Nas escritas seguintes, o interceptador envia o token e as credenciais. O logout usa `POST /logout` e retorna 204 em caso de sucesso.

O cadastro exige e-mail terminado em `@unifio.edu.br` e senha com pelo menos oito caracteres. O serviço usa BCrypt para armazenar o hash. O autor ou um administrador pode editar e excluir o aviso. A lista de contatos pessoais é filtrada pelo usuário da sessão. A consulta dos contatos divulgados em um aviso tem um endpoint próprio, acessível a usuários autenticados.

## Contrato da API

Os caminhos abaixo são relativos à raiz do Spring. Pelo endereço da interface, acrescente `/backend`. A descrição OpenAPI fica em `/v3/api-docs` e a interface Swagger em `/swagger-ui/index.html`.

| Método | Caminho | Resultado |
|---|---|---|
| GET | `/usuario/autenticacao/csrf` | Token para as operações de escrita. |
| POST | `/usuario/autenticacao/cadastrar` | Cria conta com `nome`, `email` e `senha`. Retorna 201. |
| POST | `/usuario/autenticacao/login` · `/logout` | Abre ou encerra a sessão, respectivamente. |
| GET | `/usuario/me` · `/usuario/{id}` | Retorna `idUsuario`, `nome` e `permissao`. |
| GET | `/local/listarTodos` · `/local/{id}` | Lista locais do campus ou consulta um local. |
| POST | `/contato` | Cadastra um contato para o usuário da sessão. Retorna 201. |
| GET | `/contato/listarTodos` · `/contato/{id}` | Lista os próprios contatos ou consulta um registro autorizado. |
| PUT · DELETE | `/contato/{id}` | Edita ou exclui o contato. |
| POST | `/publicacao` | Cria um aviso ativo com os contatos selecionados. Retorna 201. |
| GET | `/publicacao/listarTodos` · `/publicacao/minhas` | Lista avisos paginados, de todos os autores ou apenas do usuário atual. |
| GET | `/publicacao/buscarPorNome?nome=chave` | Busca paginada por trecho do nome, sem distinguir maiúsculas e minúsculas. |
| GET · PUT · DELETE | `/publicacao/{id}` | Consulta, atualiza ou exclui o aviso. A exclusão bem-sucedida retorna 204. |
| GET · POST | `/publicacao/{idPublicacao}/contatos` | Lista os vínculos ou adiciona um contato do autor com o corpo `{"idContato": 7}`. |
| DELETE | `/publicacao/{idPublicacao}/contatos/{idContato}` | Remove um vínculo e retorna 204. O aviso precisa manter ao menos um contato. |
| GET | `/dashboard` | Retorna as cinco contagens do painel para administradores. |

### Exemplo de publicação

Para executar `POST /publicacao`, obtenha um `idLocal` pela listagem de locais e um `idContato` da conta autenticada. Os IDs abaixo são ilustrativos.

```json
{
  "idLocal": 1,
  "nome": "Chave com chaveiro azul",
  "descricao": "Encontrada perto da entrada do bloco.",
  "dataOcorrencia": "2026-11-29",
  "tipo": "ENCONTRADO",
  "idsContatos": [7]
}
```

O serviço atribui o autor a partir da sessão, define o status inicial como `ATIVA` e registra a data de criação. A resposta inclui o ID gerado, os resumos do autor e do local e a lista de contatos disponibilizados. O serviço rejeita IDs repetidos ou que não pertençam ao autor. Também impede excluir um contato pessoal quando ele é o único meio divulgado em algum aviso.

### Particularidades da revisão

- No `PUT /publicacao/{id}`, o serviço consulta o local já gravado. Enviar um novo `idLocal` no corpo não altera o local da ocorrência.
- A interface espera um campo `email` em `/usuario/me`, mas o DTO Java retorna apenas ID, nome e permissão. O e-mail pode ficar indefinido no resumo local.
- O painel retorna 401 para uma conta autenticada sem permissão administrativa. Como o interceptador trata esse código como perda de sessão fora do login, essa resposta pode redirecionar o cliente à entrada.
- Erros de domínio tratados por `GlobalExceptionHandler` trazem `codigoErro`, `mensagem`, `status`, `timestamp` e `path`. Respostas produzidas pelos filtros de segurança podem vir sem esse corpo.

## Execução local

**API.** Use um JDK 21, um servidor MySQL e uma base criada para a aplicação. Na raiz do repositório do back-end, execute em Bash com uma conta MySQL que tenha acesso à base. Substitua os valores de exemplo.

```bash
cd pi
export DB_URL='jdbc:mysql://localhost:3306/achados_unifio'
export DB_USERNAME='usuario_da_aplicacao'
export DB_PASSWORD='senha_da_aplicacao'
bash mvnw spring-boot:run
```

A porta padrão é 8080 e pode ser alterada por `PORT`. A configuração usa `spring.jpa.hibernate.ddl-auto=update`. Em uma base nova, confira os locais disponíveis antes de publicar. O arquivo `pi/src/main/resources/import.sql` contém locais e contas de exemplo. Se a lista estiver vazia, carregue os registros de locais necessários no banco de desenvolvimento.

**Interface.** Use uma versão do Node.js aceita pelo Angular CLI do projeto, por exemplo Node 24.15 ou superior da série 24. Na raiz do repositório do front-end, altere o `target` de `proxy.conf.json` para `http://localhost:8080` se quiser consumir a API local. A configuração versionada aponta para o Codespace. Preserve a remoção do prefixo `/backend` e reinicie o servidor Angular após alterar o proxy.

```bash
npm ci
npm start
```

Abra [a interface local](http://localhost:4200/entrada/login). Para conferir a integração antes de autenticar, abra [o endpoint CSRF pelo proxy local](http://localhost:4200/backend/usuario/autenticacao/csrf) e verifique se o corpo JSON contém `token`.

## Testes e verificação

| Verificação | Como executar | O que observar |
|---|---|---|
| Testes do front-end | `npm test` na raiz da interface | Suíte Angular com Vitest, incluindo casos para publicações e o back-end simulado. |
| Testes da API | `bash mvnw test` em `pi/`, com o MySQL de teste configurado | Testes de serviços e carregamento do contexto Spring. |
| Build da interface | `npm run build` | Geração dos arquivos estáticos para publicação. |
| Percurso integrado | Cadastrar, entrar, criar um contato, escolher um local e publicar | O aviso aparece em “Minhas publicações” e o detalhe traz o contato selecionado. |
| Regra do último contato | Em uma base de teste, tentar desvincular o único contato de um aviso | A operação deve ser rejeitada e o aviso deve conservar o contato. |

O repositório da API inclui uma [coleção Postman para exercitar as rotas](https://github.com/luis-miguel-cassoni-prof/projeto-integrador-back-end/blob/549de874d244e0c4b54881dae819582f6ec1b922/docs/Projeto-Integrador.postman_collection.json). Esta documentação foi conferida por leitura do código e consulta à página pública de login. Os testes automatizados e o percurso autenticado no deploy não foram executados nesta revisão.
