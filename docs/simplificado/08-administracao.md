[🏠 Início](../../README.md) · [↑ Índice](../manual-simplificado.md) · [← 7. Moodle](07-moodle.md) · [9. Lista rápida do administrador →](09-lista-do-administrador.md)

# 8. Administração

**Nesta página:** [8.1 Organizações, grupos e utilizadores](#81-organizações-grupos-e-utilizadores) · [8.2 Permissões de funções (tool permissions)](#82-permissões-de-funções-tool-permissions) · [8.3 Acesso sem conta (convidados)](#83-acesso-sem-conta-convidados) · [8.4 Estatísticas](#84-estatísticas) · [8.5 Importar e exportar](#85-importar-e-exportar) · [8.6 Metadados e configuração](#86-metadados-e-configuração)

## 8.1 Organizações, grupos e utilizadores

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

## 8.2 Permissões de funções (tool permissions)

Permitem ou proíbem **funções** a organizações, grupos ou pessoas. Passam do nível global para a organização, o grupo e a pessoa, e **uma proibição em qualquer nível ganha à permissão**.

Exemplos do que se pode controlar:

- partilhar e criar ligações de partilha;
- publicar para todos e usar o diálogo de licenças;
- acesso à área de trabalho e a fontes externas (ex.: YouTube);
- acesso ao cofre;
- criar coleções editoriais e gerir as fixadas no topo;
- que repositórios aparecem na pesquisa (o local deve estar sempre permitido).

## 8.3 Acesso sem conta (convidados)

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

## 8.4 Estatísticas

Admin Tools → **Statistics** (só o administrador do sistema).

| Vista | Mostra |
| --- | --- |
| Over time | Acessos ao repositório e a partir do LMS, downloads e entradas, por dia, mês ou ano. |
| According to criterion | Interações num período, agrupadas (ex.: por organização). |
| According to object | Todos os objetos usados num período. |
| All events | Todas as interações num período. |

Cada vista tem datas de início e fim e um botão para descarregar os dados.

## 8.5 Importar e exportar

- **Importação por Excel (BulkImport):** uma linha por objeto, com os metadados; as coleções têm de existir antes.
- **Estrutura de coleções em XML:** cria de uma vez toda a árvore de coleções (Admin Tools → Importar).
- **Exportar registos:** o resultado de uma pesquisa sai em CSV (para Excel) ou JSON (para outros programas).
- **API, ETL e LTI:** para cargas grandes e para ligar outros sistemas.

## 8.6 Metadados e configuração

- Os formulários e filtros de pesquisa vêm de um ficheiro XML, o **conjunto de metadados**. O original (*mds.xml*) não se altera: as mudanças vão em *mds_override.xml*.
- As listas fechadas (ex.: UFCD) ficam na pasta *valuespaces*.
- Para aplicar mudanças: Admin Tools → Toolkit → recarregar App Info, e F5 no browser.
- **Herança de metadados:** menu da pasta → *Metadata template*. Por defeito só passam Palavras-chave e Descrição; o administrador escolhe que outros campos passam. Só recebem os dados os ficheiros guardados depois.
- **Modelos de pastas:** um XML cria de uma vez uma estrutura de pastas, com grupos e permissões.

---

[🏠 Início](../../README.md) · [↑ Índice](../manual-simplificado.md) · [← 7. Moodle](07-moodle.md) · [9. Lista rápida do administrador →](09-lista-do-administrador.md)
