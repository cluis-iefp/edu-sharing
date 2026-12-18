# Manual simplificado do edu-sharing

[← Voltar ao início](../README.md)

Versão 1.0 · 17/12/2026

Resumo em português da documentação oficial do edu-sharing (versão 9.1), sem a instalação. Os nomes dos menus ficam em inglês, como na documentação; no ecrã podem aparecer traduzidos.

## Índice

- [1. O que é](#1-o-que-é)
- [2. Área de trabalho](#2-área-de-trabalho)
- [3. Pesquisa](#3-pesquisa)
- [4. Coleções](#4-coleções)
- [5. Permissões, partilha e licenças](#5-permissões-partilha-e-licenças)
- [6. Revisão (workflow) e QR](#6-revisão-workflow-e-qr)
- [7. Moodle](#7-moodle)
- [8. Administração](#8-administração)
- [8.1 Organizações, grupos e utilizadores](#81-organizações-grupos-e-utilizadores)
- [8.2 Permissões de funções](#82-permissões-de-funções-tool-permissions)
- [8.3 Acesso sem conta (convidados)](#83-acesso-sem-conta-convidados)
- [8.4 Estatísticas](#84-estatísticas)
- [8.5 Importar e exportar](#85-importar-e-exportar)
- [8.6 Metadados e configuração](#86-metadados-e-configuração)
- [9. Lista rápida do administrador](#9-lista-rápida-do-administrador)
- [Referência](#referência)

---

## 1. O que é

O edu-sharing é um repositório para guardar, descrever, encontrar e partilhar conteúdos de formação, e para os usar no Moodle sem os copiar.

| Peça | Para que serve |
| --- | --- |
| Área de trabalho (Workspace) | Gerir pastas, ficheiros, metadados e versões. |
| Pesquisa (Search) | Encontrar conteúdos, com filtros. |
| Coleções (Collections) | Juntar conteúdos por tema, sem os copiar. |
| Plugin Moodle | Usar os conteúdos nas disciplinas. |
| Admin Tools | Administrar o repositório. |

**Regra de ouro:** guarda-se uma vez, usa-se em muitos sítios. Quando se corrige um documento, a correção aparece em todo o lado.

[🏠 Início](../README.md) · [↑ Índice](#índice) · [2. Área de trabalho →](#2-área-de-trabalho)

---

## 2. Área de trabalho

### Áreas

| Área | O que tem |
| --- | --- |
| My contents | Os meus ficheiros e pastas. |
| Shared content | Pastas da organização e de grupo. |
| Shared with me / Shared by me | O que partilharam comigo e o que eu partilhei. |
| Assigned to me | Objetos que me foram atribuídos para rever. |
| Recycle | Objetos apagados, que ainda se podem recuperar. |

### Trabalho do dia a dia

1. **Criar pastas** e organizá-las (podem mudar de nome ou de sítio).
2. **Carregar ficheiros** arrastando-os para a pasta, ou acrescentar uma ligação web.
3. **Preencher os metadados** (título, descrição, palavras-chave, autor, licença e os campos próprios da organização).
   - *Edit Info*: todos os campos.
   - *Quick Edit*: só os mais usados.
4. **Gerir versões:** carregar um ficheiro novo sobre o objeto cria uma nova versão. As versões antigas veem-se e repõem-se no painel de informação.
5. **Apagar:** o objeto vai para a reciclagem, de onde se recupera ou se apaga de vez.

> Repor uma versão antiga muda o que o Moodle mostra, se a disciplina estiver em "versão mais recente".

[🏠 Início](../README.md) · [↑ Índice](#índice) · [3. Pesquisa →](#3-pesquisa)

---

## 3. Pesquisa

- **Pesquisa simples:** um campo que procura nos metadados e no texto de PDF e documentos Office.
- **Pesquisa avançada:** filtros definidos pelo administrador (área, tipo, UFCD...).
- **Pesquisas guardadas:** os filtros guardam-se com um nome e podem partilhar-se.
- **Com os resultados:** ver o detalhe, juntar a uma coleção ou ir à pasta onde o objeto está.

[🏠 Início](../README.md) · [↑ Índice](#índice) · [4. Coleções →](#4-coleções)

---

## 4. Coleções

Uma coleção guarda **referências** aos objetos; o mesmo objeto pode estar em várias coleções. As coleções podem ter subcoleções.

| Tipo | Quem vê |
| --- | --- |
| Privada | Só quem a criou. |
| Colaborativa | Quem for convidado. |
| Pública | Todos os utilizadores do repositório. |
| Editorial | Todos; é gerida por grupos editoriais e pode ficar fixada no topo. |

**Criar:** Add to collection (na área de trabalho ou na pesquisa) ou, na vista de coleções, o botão de criar → escolher o tipo → título, descrição, imagem e cor → NEXT.

> Estar numa coleção não dá acesso ao objeto: quem não tem permissão de leitura continua a não o ver.

[🏠 Início](../README.md) · [↑ Índice](#índice) · [5. Permissões, partilha e licenças →](#5-permissões-partilha-e-licenças)

---

## 5. Permissões, partilha e licenças

### Papéis

| Papel | Pode |
| --- | --- |
| Viewer | Ver e encontrar. |
| Collaborator | Também editar e criar versões. |
| Coordinator | Também dar permissões a outros. |
| Publish | Usar no Moodle e em coleções (junta-se ao Viewer ou ao Collaborator). |

**Dar permissões:** menu de contexto → Share → escolher a pessoa ou o grupo → escolher o papel → APPLY. Quem é convidado recebe um email; num grupo, o email vai para o endereço de contacto do grupo.

**Ligação de partilha:** Invite → SHARE DOWNLOAD LINK. Abre o conteúdo a quem tiver a ligação, mesmo sem conta; pode ter data de fim e palavra-passe. Só o dono ou um Coordinator a cria.

**Licenças:** CC0, Creative Commons (6 tipos), licença pessoal ou licenças especiais. Dar uma licença **não** torna o objeto público: publicar é um passo à parte.

[🏠 Início](../README.md) · [↑ Índice](#índice) · [6. Revisão (workflow) e QR →](#6-revisão-workflow-e-qr)

---

## 6. Revisão (workflow) e QR

**Workflow:** menu de contexto → Workflow. Define-se um responsável (pessoa ou grupo) e um estado:

1. *to check* (a verificar)
2. *has flaws* (com falhas)
3. *checked* (verificado)

O responsável encontra o objeto em **Assigned to me**. Tudo fica registado no histórico.

**QR:** vista de detalhe do objeto → menu de contexto → **QR Code Link**. Nos objetos que não são de domínio público nem Creative Commons, quem lê o QR tem de ter sessão iniciada.

[🏠 Início](../README.md) · [↑ Índice](#índice) · [7. Moodle →](#7-moodle)

---

## 7. Moodle

- O formador acrescenta o recurso **edu-sharing** à disciplina (Adicionar atividade ou recurso) ou usa o botão do editor de texto.
- Escolhe o conteúdo na pesquisa do repositório, ou carrega um novo.
- Escolhe a versão: **sempre a mais recente** (as correções aparecem logo) ou **a versão escolhida** (o conteúdo não muda).
- O formando vê o conteúdo dentro da disciplina, sem conta no edu-sharing.

[🏠 Início](../README.md) · [↑ Índice](#índice) · [8. Administração →](#8-administração)

---

## 8. Administração

### 8.1 Organizações, grupos e utilizadores

A estrutura tem três níveis: **organização → grupos → utilizadores**.

**Criar uma organização** (só o administrador do sistema):

1. Abrir **Permissions** na barra lateral.
2. Clicar em **CREATE ORGANIZATION**, escrever o nome e **SAVE**.

O sistema cria logo:

- um grupo com o nome da organização;
- um grupo de administradores, *NomeDaOrganização_Admins*, que começa vazio e a quem é preciso juntar pessoas;
- uma pasta da organização, que aparece em Shared files.

**Criar um grupo** (administradores da organização):

1. **Permissions** → separador **Organizations** → escolher a organização.
2. Separador **Groups** → botão de criar (canto superior direito).
3. Escrever o nome, o email de contacto, o tipo e a visibilidade → **SAVE**.

| Tipo de grupo | Para quê |
| --- | --- |
| Regular | Juntar pessoas, sem direitos extra. |
| Administradores | Gerir a organização (criado automaticamente). |
| Editores | Gerir coleções editoriais. |

O **email de contacto** do grupo recebe os avisos do grupo (por exemplo, quando lhe dão permissões); os membros não os recebem.

**Inscrição no grupo:** User administration → Groups → menu do grupo → **Configure enrollment**. Opções: sem inscrição própria (por defeito), livre, com palavra-passe ou com lista de espera.

**Utilizadores:** criam-se e editam-se (nome, email, grupos) na gestão de utilizadores, ou vêm sincronizados de outro sistema, como o LDAP.

### 8.2 Permissões de funções (tool permissions)

Permitem ou proíbem **funções** a organizações, grupos ou pessoas. Passam do nível global para a organização, o grupo e a pessoa, e **uma proibição em qualquer nível ganha à permissão**.

Exemplos do que se pode controlar:

- partilhar e criar ligações de partilha;
- publicar para todos e usar o diálogo de licenças;
- acesso à área de trabalho e a fontes externas (ex.: YouTube);
- acesso ao cofre;
- criar coleções editoriais e gerir as fixadas no topo;
- que repositórios aparecem na pesquisa (o local deve estar sempre permitido).

### 8.3 Acesso sem conta (convidados)

**Modo convidado no repositório**

1. Criar um utilizador normal para servir de convidado (a documentação sugere *esguest*) e anotar o nome e a palavra-passe.
2. Admin Tools → **Advanced System Configuration** → editar *homeapplication.properties.xml*.
3. Preencher **guest_username** e **guest_password** com os dados desse utilizador. Se os campos não existirem, criá-los no fim da lista.
4. Testar: abrir o repositório sem sessão iniciada.

**Convidados a partir do Moodle**

1. Entrar como administrador.
2. Admin Tools → **Global System configuration**.
3. Acrescentar ao **Cluster-Override** a linha:

```
repository.guest.enabled: true
```

> O convidado vê o que o utilizador convidado pode ver. A documentação não dá avisos de segurança: dê ao convidado permissão de leitura **só** nas pastas que podem ser abertas sem conta, nunca nas que têm manuais de fabricante ou matrizes de avaliação.

### 8.4 Estatísticas

Admin Tools → **Statistics** (só o administrador do sistema).

| Vista | Mostra |
| --- | --- |
| Over time | Acessos ao repositório e a partir do LMS, downloads e entradas, por dia, mês ou ano. |
| According to criterion | Interações num período, agrupadas (ex.: por organização). |
| According to object | Todos os objetos usados num período. |
| All events | Todas as interações num período. |

Cada vista tem datas de início e fim e um botão para descarregar os dados.

### 8.5 Importar e exportar

- **Importação por Excel (BulkImport):** uma linha por objeto, com os metadados; as coleções têm de existir antes.
- **Estrutura de coleções em XML:** cria de uma vez toda a árvore de coleções (Admin Tools → Importar).
- **Exportar registos:** o resultado de uma pesquisa sai em CSV (para Excel) ou JSON (para outros programas).
- **API, ETL e LTI:** para cargas grandes e para ligar outros sistemas.

### 8.6 Metadados e configuração

- Os formulários e filtros de pesquisa vêm de um ficheiro XML, o **conjunto de metadados**. O original (*mds.xml*) não se altera: as mudanças vão em *mds_override.xml*.
- As listas fechadas (ex.: UFCD) ficam na pasta *valuespaces*.
- Para aplicar mudanças: Admin Tools → Toolkit → recarregar App Info, e F5 no browser.
- **Herança de metadados:** menu da pasta → *Metadata template*. Por defeito só passam Palavras-chave e Descrição; o administrador escolhe que outros campos passam. Só recebem os dados os ficheiros guardados depois.
- **Modelos de pastas:** um XML cria de uma vez uma estrutura de pastas, com grupos e permissões.

[🏠 Início](../README.md) · [↑ Índice](#índice) · [9. Lista rápida do administrador →](#9-lista-rápida-do-administrador)

---

## 9. Lista rápida do administrador

- [ ] Criar a organização e juntar pessoas ao grupo de administradores.
- [ ] Criar os grupos (curadores, formadores, coordenação, editores), com email de contacto.
- [ ] Dar permissões aos grupos nas pastas, nunca a pessoas soltas.
- [ ] Proibir ligações de partilha públicas a quem não deve partilhar.
- [ ] Configurar o conjunto de metadados e as listas fechadas.
- [ ] Alargar a herança de metadados aos campos próprios.
- [ ] Criar as coleções editoriais e fixá-las no topo.
- [ ] Decidir se há modo convidado e limitar o que o convidado vê.
- [ ] Ver as estatísticas uma vez por mês.

[🏠 Início](../README.md) · [↑ Índice](#índice) · [Referência →](#referência)

---

## Referência

Documentação oficial do edu-sharing, versão 9.1 (consultada em dezembro de 2026): https://docs.edu-sharing.com/en/edu-sharing-documentation/9.1/edu-sharing-overview

---

[🏠 Início](../README.md) · [↑ Índice](#índice)
