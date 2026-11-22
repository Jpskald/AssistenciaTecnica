# 🔧 Sistema de Gestão para Assistência Técnica

Projeto feito para a disciplina de Engenharia de Software 1
Sistema web completo desenvolvido em **Python / Django** para o gerenciamento ponta a ponta de uma **Assistência Técnica**, contemplando controle de Ordens de Serviço (OS), triagem e laudo técnico com imagens, controle automático de estoque de peças, vendas de balcão, aprovação online de orçamentos pelo cliente, disparo automático de notificações por e-mail, emissão de Termo de Garantia em PDF e **PWA (Progressive Web App)** para a equipe interna.

---

## ✨ Principais Funcionalidades

### 📱 1. Portal do Cliente (`/`)
* **Login Simplificado por OS:** O cliente acessa usando o **Número da Ordem de Serviço** (ex: `OS-2026-001`) como usuário e uma **senha exclusiva de 6 caracteres** gerada automaticamente na abertura da OS.
* **Rastreamento de Status em Tempo Real:** Consulta do status atualizado do reparo (`ChecarStatusOS`), dados do aparelho e relato do defeito.
* **Laudo Fotográfico e Orçamento:** Visualização do valor total do orçamento e da foto anexada pelo técnico diretamente no navegador.
* **Aprovação ou Recusa Online (`ConfirmarOrcamento`):** Quando a OS atinge o status `ORÇAMENTO PRONTO`, o cliente pode **Aceitar** (encaminhando para reparo) ou **Recusar** (cancelando a OS automaticamente com registro da data de fechamento).

### 🎧 2. Painel do Atendente (`/atendente/`)
* **Cadastro de Clientes e Aparelhos:** Registro completo de dados cadastrais (`CadastrarCliente`) e vínculo de equipamentos (`CadastrarAparelho`).
* **Abertura de Ordem de Serviço (`AbrirOS`):**
  * Geração automática do código sequencial anual da OS no formato `OS-AAAA-NNN` (`gerarNumeroOS`).
  * Geração automática da senha alfanumérica de 6 dígitos (`GerarSenhaCliente`) e criação imediata da credencial de acesso do cliente.
* **Venda de Balcão (`RegistrarVenda`):** Venda direta de peças com cálculo automático do valor total e **baixa automática no estoque**.
* **Fechamento Financeiro e Garantia (`FecharOSpagamento`):** Registro de pagamentos à vista ou parcelados, atualização do status da OS e emissão do termo de garantia.

### 🛠️ 3. Painel do Técnico (`/tecnico/`)
* **Registro de Uso de Peças (`RegistrarUsoPeca`):** Seleção de peças utilizadas no reparo com desconto automático da quantidade em `Qtde_estoque`.
* **Elaboração de Orçamentos (`CadastrarOrcamento`):**
  * Composição de peças (`itemPeca`) e mão de obra (`itemServico`) com cálculo automático do valor total (`calcularpreco`).
  * Upload de **foto/laudo do aparelho** armazenado diretamente no banco de dados (`BinaryField` com renderização em Base64).
* **Atualização de Status com Notificação Automática (`AtualizarStatus`):**
  * Ao alterar o status da OS para **`ORÇAMENTO PRONTO`**, o sistema dispara automaticamente um **e-mail de notificação** para o cliente via `django.core.mail.send_mail`.

### 📊 4. Painel do Gerente (`/gerente/`)
* **CRUD Completo de Peças e Serviços:**
  * Adição, edição e exclusão de peças do estoque (`AdicionarProduto`, `EditarProduto`, `ExcluirProduto`).
  * Adição, edição e exclusão de serviços/mão de obra (`AdicionarServico`, `EditarServico`, `ExcluirServico`).
* **Gestão de Equipe (RH):**
  * Contratação e criação de credenciais de login para novos Técnicos e Atendentes (`AdicionarTecnico`, `AdicionarAtendente`).
  * Desligamento de colaboradores do banco de dados (`DesligarTecnico`, `DesligarAtendente`).

### 📲 5. PWA (Progressive Web App) para Funcionários
* Manifesto ([app/static/manifest.json]) e Service Worker ([app/static/sw.js]) configurados com `start_url` em `/login-usuarios/`.
* Permite instalar o painel interno como aplicativo nativo no computador ou smartphone para Atendentes, Técnicos e Gerentes.

---

## 🏗️ Modelagem e Arquitetura Orientada a Objetos

O núcleo de regras de negócio está modelado em [app/models.py] seguindo fielmente o Diagrama de Classes UML do projeto:

* **Hierarquia de Produtos (`produto`):**
  * Classe base `produto` (`Nome`, `Preco`) com herança para `peca` (`Marca`, `Qtde_estoque`, `Num_serie`) e `servico` (`Descricao`).
* **Hierarquia de Usuários (`Usuario`):**
  * Classe base `Usuario` (`user`, `Nome`, `Cargo`) vinculada ao `django.contrib.auth.models.User`, com herança para `Atendente`, `tecnico` e `Gerente`.
* **Fluxo da Ordem de Serviço (`OrdemServico`, `Orcamento`, `Pagamento`, `Garantia`):**
  * `OrdemServico` gerencia os estados desde `AGUARDANDO TRIAGEM` até `ENTREGUE` ou `CANCELADO`.
  * `Pagamento` suporta controle de parcelas (`Parcelas`, `Parcelas_pagas`), status financeiro (`PENDENTE`, `PARCIAL`, `PAGO`, `ATRASADO`, `CANCELADO`) e geração automática de `Garantia` válida por **90 dias** (`datetime.timedelta(days=90)`), exportando também o documento `.pdf` para impressão via **ReportLab**.

---

## 🚀 Tecnologias Utilizadas

* **Linguagem:** Python 3.14
* **Framework Web:** Django 6.1
* **Banco de Dados:** SQLite3 (`db.sqlite3`)
* **Geração de PDFs:** ReportLab (`reportlab.pdfgen.canvas`)
* **Processamento de Imagens:** Pillow (PIL)
* **Front-end:** HTML5, CSS3 responsivo (Grid/Flexbox) e PWA (Web App Manifest + Service Worker)

---

## 📂 Estrutura do Projeto

```text
AssistenciaTecnica/
├── app/
│   ├── migrations/              # Migrações do banco de dados
│   ├── static/
│   │   ├── icons/               # Ícones 192x192 e 512x512 do PWA
│   │   ├── manifest.json        # Manifesto do PWA (Painel de Funcionários)
│   │   └── sw.js                # Service Worker do PWA
│   ├── templates/
│   │   ├── login.html           # Portal de login exclusivo para Clientes (OS + Senha)
│   │   ├── login_usuarios.html  # Portal de login exclusivo para Funcionários
│   │   ├── painel_cliente.html  # Área do Cliente (status, foto e aprovação de orçamento)
│   │   ├── painel_atendente.html# Área do Atendente (clientes, aparelhos, OS, vendas, pagamentos)
│   │   ├── painel_tecnico.html  # Área do Técnico (uso de peças, orçamento com foto, status)
│   │   └── painel_gerente.html  # Área do Gerente (CRUD de peças/serviços e gestão de equipe)
│   ├── admin.py                 # Registro dos models no Django Admin
│   ├── models.py                # Classes de domínio, heranças e métodos de negócio
│   └── views.py                 # Controladores de autenticação, painéis e PWA
├── config/
│   ├── settings.py              # Configurações do projeto, templates e servidor de e-mail
│   └── urls.py                  # Mapeamento de rotas da aplicação
├── manage.py
└── README.md
```

---

## ⚙️ Como Executar o Projeto Localmente

### 1. Criar e ativar o ambiente virtual (`.venv`)
No terminal PowerShell, dentro da pasta raiz do projeto:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 2. Instalar as dependências
```powershell
pip install django reportlab pillow
```

### 3. Executar as migrações do banco de dados
```powershell
python manage.py makemigrations
python manage.py migrate
```

### 4. Iniciar o servidor de desenvolvimento
```powershell
python manage.py runserver
```

Acesse no navegador:
* **Portal do Cliente:** `http://localhost:8000/`
* **Login de Funcionários (PWA):** `http://localhost:8000/login-usuarios/`
* **Django Admin:** `http://localhost:8000/admin/`

---

## 🔑 Credenciais para Teste

### Funcionários (`/login-usuarios/`)
| Perfil | Usuário | Senha | Rota de Destino |
| :--- | :--- | :--- | :--- |
| **Gerente** | `gerente` | `123456` | `/gerente/` |
| **Atendente** | `atendente` | `123456` | `/atendente/` |
| **Técnico** | `tecnico` | `123456` | `/tecnico/` |
| **Administrador** | `admin` | `123456` | `/admin/` |

### Clientes (`/`)
| Cliente | Aparelho | Usuário (Nº da OS) | Senha | Status Inicial |
| :--- | :--- | :--- | :--- | :--- |
| **João da Silva** | Samsung Galaxy S23 | `OS-2026-001` | `X3AJP1` | `ORÇAMENTO PRONTO` (com laudo fotográfico) |
| **Maria Fernanda Costa** | Notebook Dell Inspiron 15 | `OS-2026-002` | `5BTE0V` | `AGUARDANDO TRIAGEM` |
