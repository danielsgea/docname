# Docname — Gerador de Nomes de Arquivos da SEINFRA

Aplicação web estática para padronizar a criação de nomes de arquivos da Secretaria Municipal de Infraestrutura e Serviços Urbanos de São José de Piranhas (SEINFRA). O gerador monta o nome em tempo real, apresenta validações e permite copiar, agrupar e exportar os nomes produzidos.

> A aplicação auxilia no preenchimento da norma de nomenclatura implementada no código. Ela não cria, renomeia nem envia documentos e não substitui a conferência das regras administrativas aplicáveis.

## Funcionalidades

- Catálogo de tipos de documentos organizado por área e categoria.
- Seleção dinâmica do padrão de nomenclatura, com campos exibidos conforme o tipo.
- Geração ao vivo e cópia individual dos nomes.
- Validação de campos obrigatórios e do limite de 80 caracteres.
- Lista temporária de nomes para a sessão atual, com remoção individual e cópia em lote.
- Exportação da lista para CSV.
- Tema claro/escuro, com preferência salva no armazenamento local do navegador.
- Interface responsiva para telas grandes e dispositivos móveis.

## Tecnologias e arquitetura

O projeto não usa framework, servidor de aplicação, API, banco de dados ou dependências de terceiros. É composto por HTML, CSS e JavaScript nativos e pode ser hospedado como conteúdo estático.

| Arquivo | Responsabilidade |
| --- | --- |
| `index.html` | Estrutura da interface, controles, tema e inclusão dos arquivos CSS e JavaScript. |
| `gerador-nomes-arquivos.css` | Estilos, temas claro/escuro, estados visuais e responsividade. |
| `gerador-nomes-arquivos.js` | Catálogo de tipos, motor de regras, validações, geração, cópia, lista e exportação CSV. |
| `favicon.svg` | Ícone da aplicação. |
| `logomarca.jpeg` | Logomarca exibida no cabeçalho. |
| `.github/workflows/static.yml` | Publicação automática no GitHub Pages. |

O JavaScript inicializa após o evento `DOMContentLoaded`, preenche os seletores a partir de catálogos declarados no próprio arquivo e atualiza o resultado conforme os campos mudam.

## Padrões implementados

Os campos entre colchetes são condicionais; a interface mostra os campos aplicáveis ao tipo escolhido.

| Padrão | Estrutura | Uso |
| --- | --- | --- |
| P1 | `ÁREA-TIPO-AAAA-NNN-RESP-assunto` | Documento numerado pela Secretaria. |
| P2 | `ÁREA-TIPO-AAAA-NNN-REC-remetente-assunto` | Documento recebido de fora; o número é o do remetente. |
| P3 | `ÁREA-TIPO-AAAA-RESP-assunto` | Documento sem número oficial. |
| P4 | `NRM-TIPO-AAAA-NNNN-assunto` | Ato normativo, como lei, decreto ou portaria. |
| P5 | `CTL-ÓRGÃO-AAAA-NNN-[REC\|RSP]-assunto` | Demanda de órgão de controle ou resposta da Secretaria. |
| P6 | `OBR-AAAA-[NNNN]-TIPO-[SEQ]-[DDMMAAAA]-assunto[-Rnn]` | Documento de obra. |
| P7 | `PRJ-AAAA-[NNNN]-FASE-TIPO-DISC-assunto-Rnn` | Documento de projeto de engenharia. |
| P8 | `MOD-TIPO-assunto-Vnn` | Modelo em branco para reutilização. |

`AAAA` representa o ano, `NNN` um número de até três dígitos, `NNNN` um número de até quatro dígitos, `RESP` a sigla de quem elaborou, `SEQ` o sequencial aplicável à obra e `Rnn`/`Vnn` revisão/versão com dois dígitos. Os números são preenchidos com zeros à esquerda quando necessário.

### Regras e validações principais

- Tipos P1–P5 usam o ano do documento. Tipos configurados para data completa usam uma data no formato `DDMMAAAA`; o campo recebe a data local atual quando fica visível e ainda está vazio.
- O ano do código da obra/projeto é sugerido com o ano atual.
- P1 e P2 aceitam número oficial de até 3 dígitos; P4 aceita até 4; P5 aceita até 3.
- Em P6 e P7, o código de obra/projeto é opcional e aceita de 1 a 4 dígitos; quando informado, é formatado com quatro posições.
- O sequencial de obra, quando aplicável, aceita até 2 dígitos e é completado para duas posições. Alguns tipos de obra incluem data completa; outros omitem o sequencial numérico.
- P7 exige revisão. P6 exige revisão para cronograma físico-financeiro e também permite revisão quando habilitada para outros tipos compatíveis.
- Em P8, a opção de modelo substitui o padrão do tipo e requer versão de dois dígitos.
- O nome gerado tem limite de 80 caracteres, sem contar extensão. Até 65 caracteres é marcado como válido; acima disso, até 80, é sinalizado como próximo do limite.
- O assunto é convertido para minúsculas, sem acentos, espaços e pontuação são normalizados para hífens e artigos/preposições cadastrados são removidos. Deve conter de 2 a 5 palavras significativas.
- O assunto não pode conter termos bloqueados pela implementação (por exemplo, `final`, `novo`, `copia`, `corrigido` ou `aprovado`) nem CPF.
- Siglas de responsável são calculadas a partir do nome; também é possível informar uma sigla manual de 2 ou 3 letras.
- Os campos obrigatórios variam conforme o padrão. O botão de cópia e a inclusão na lista ficam indisponíveis enquanto houver erro ou o nome exceder 80 caracteres.

O catálogo de tipos, áreas, órgãos de controle, fases e disciplinas fica no início de `gerador-nomes-arquivos.js`. Para alterar uma regra ou adicionar um tipo, atualize os metadados do catálogo e confira se a lógica do padrão correspondente já contempla o comportamento desejado.

## Executar localmente

### Abrir diretamente

Abra `index.html` em um navegador moderno. Como a aplicação não consulta serviços externos, não é necessário instalar dependências ou compilar o projeto.

### Servir por HTTP (recomendado para testar APIs do navegador)

Na raiz do repositório, execute:

```powershell
python -m http.server 8000
```

Depois, acesse <http://localhost:8000>. Para encerrar o servidor, use `Ctrl+C` no terminal em que ele está rodando.

## Uso

1. Escolha o tipo de documento.
2. Preencha os campos exibidos; quando necessário, informe responsável, assunto, número, remetente, data, dados da obra/projeto, revisão ou versão.
3. Confira o padrão, o nome gerado e os avisos de validação.
4. Copie o nome individualmente ou adicione-o à lista da sessão.
5. Na lista, copie todos os nomes, remova itens individualmente ou exporte um CSV.

O botão **Limpar** redefine o formulário. **Esvaziar** remove a lista após confirmação.

## Dados e privacidade

- A geração ocorre no navegador. O projeto não envia os campos para um servidor.
- A lista de nomes existe apenas em memória durante a sessão e não é persistida.
- A única preferência persistida pela aplicação é o tema (`seinfra_theme`) em `localStorage`.
- O CSV é criado localmente no navegador, com cabeçalho `Nome do Arquivo` e codificação UTF-8 com BOM.
- Evite inserir dados pessoais no assunto; a aplicação faz uma validação de CPF, mas isso não substitui a revisão do nome antes de usá-lo.

## Testes e verificações

Não há suíte de testes automatizada, configuração de lint ou processo de build no repositório. Como verificação básica da sintaxe do JavaScript, com Node.js instalado, execute:

```powershell
node --check .\gerador-nomes-arquivos.js
```

Também é possível validar os fluxos diretamente no navegador: geração de nomes, exibição condicional dos campos, cópia, lista e download CSV.

## Publicação

O workflow `.github/workflows/static.yml` publica o conteúdo da raiz no GitHub Pages:

- automaticamente em cada `push` para a branch `main`;
- manualmente pelo evento `workflow_dispatch` na aba **Actions** do GitHub.

Para habilitar a publicação, configure o GitHub Pages para usar **GitHub Actions** nas configurações do repositório. O workflow usa as actions oficiais `actions/checkout`, `actions/configure-pages`, `actions/upload-pages-artifact` e `actions/deploy-pages`.
