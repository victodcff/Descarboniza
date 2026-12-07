<div align="center">

<img src="docs/img/banner.svg" alt="Descarboniza: menos carbono, mais eficiência, mais futuro" width="100%">

<br>

**Acompanhe o consumo de energia, o custo e as emissões de CO₂ das máquinas da sua empresa em um só lugar,
com uma IA que lê a placa do equipamento por você.**

<br>

[![.NET](https://img.shields.io/badge/.NET_8-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)](https://ai.google.dev/)
[![PWA](https://img.shields.io/badge/PWA-instalável-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white)](#pwa-e-celular)
[![TCC](https://img.shields.io/badge/TCC-SENAI_2026-C8102E?style=for-the-badge)](#equipe)
[![Licença MIT](https://img.shields.io/badge/Licen%C3%A7a-MIT-3F8A17?style=for-the-badge)](LICENSE)

<br>

[**Acessar o sistema**](https://descarboniza.onrender.com/) &nbsp;·&nbsp;
[Funcionalidades](#funcionalidades) &nbsp;·&nbsp;
[Galeria](#galeria) &nbsp;·&nbsp;
[Como funciona](#como-funciona) &nbsp;·&nbsp;
[Executar localmente](#executar-localmente) &nbsp;·&nbsp;
[Equipe](#equipe)

</div>

<br>

<img src="docs/img/divider.svg" alt="" width="100%">

## Sobre o projeto

Indústrias e empresas gastam muita energia e, muitas vezes, **não sabem qual máquina consome mais, quanto isso custa e quanto CO₂ vira**. As informações ficam espalhadas em placas, planilhas e contas de luz.

O **Descarboniza** reúne tudo isso em um sistema web:

- 🏭 você **cadastra as máquinas**, até tirando uma **foto da placa** de identificação;
- ⚡ informa **quanto tempo cada uma trabalha** e o sistema calcula **consumo, custo e emissões**;
- 📊 acompanha tudo em **painéis, análises e relatórios**;
- 🤖 conversa com o **Eco**, o assistente do sistema, e recebe **sugestões de retrofit** para gastar menos.

> [!NOTE]
> Projeto desenvolvido como **Trabalho de Conclusão de Curso (TCC)** do curso técnico de **Desenvolvimento de Sistemas do SENAI**, por uma equipe de estudantes.

<br>

## Funcionalidades

<table>
<tr>
<td width="33%" valign="top">

### 🏭 Máquinas
Cadastro completo com fabricante, modelo, potência, tensão e corrente. Se a placa tem mais de uma configuração elétrica, o sistema deixa você escolher a correta.

</td>
<td width="33%" valign="top">

### 📷 Cadastro por foto
Envie ou tire a foto da placa e a **IA preenche os campos**. O que ela não conseguir ler fica **destacado** para você completar. Você sempre confere antes de salvar.

</td>
<td width="33%" valign="top">

### ⚡ Consumo
Horas por dia, dias por mês e tarifa. O consumo mensal em **kWh** e o **custo em R$** são calculados automaticamente.

</td>
</tr>
<tr>
<td valign="top">

### 🌱 Emissões de CO₂
Cada consumo vira emissão em **kg de CO₂**, usando o fator médio do sistema elétrico brasileiro. O fator usado fica guardado em cada registro.

</td>
<td valign="top">

### 📈 Painel e análises
Visão geral com indicadores, ranking das máquinas que mais pesam e análise individual com **simulação de economia** (kWh, R$ e CO₂).

</td>
<td valign="top">

### 🔧 Sugestões de retrofit
A IA sugere melhorias, como inversor de frequência ou motor de maior rendimento, sempre com a ressalva de que o resultado depende de cada caso.

</td>
</tr>
<tr>
<td valign="top">

### 💬 Eco, o assistente
Chat que responde com **os dados da sua conta** e explica conceitos de eficiência energética. Só conversa sobre energia, máquinas e o uso do sistema.

</td>
<td valign="top">

### 🧾 Relatórios
Tabela consolidada para **exportar em CSV** ou **gerar em PDF**, pronta para levar a uma reunião.

</td>
<td valign="top">

### 🛡️ Conta e privacidade
Cadastro, login, recuperação de senha por e-mail, foto de perfil e, conforme a **LGPD**, opções para **baixar** ou **excluir** os seus dados.

</td>
</tr>
</table>

Além disso: **tema claro e escuro**, **layout responsivo** e **PWA** instalável no celular.

<br>

## Galeria

### Painel e tema escuro

<table>
<tr>
<td width="50%"><img src="docs/img/prints/dashboard.png" alt="Dashboard no tema claro"><br><sub><b>Dashboard</b>: consumo, custo e CO₂ do mês em um só lugar.</sub></td>
<td width="50%"><img src="docs/img/prints/dashboard-escuro.png" alt="Dashboard no tema escuro"><br><sub><b>Tema escuro</b>: o mesmo painel, mais confortável à noite.</sub></td>
</tr>
</table>

### Cadastro de máquinas com IA

<table>
<tr>
<td width="50%"><img src="docs/img/prints/maquinas.png" alt="Lista de máquinas"><br><sub><b>Máquinas</b>: todos os equipamentos cadastrados.</sub></td>
<td width="50%"><img src="docs/img/prints/ia-foto.png" alt="Cadastro de máquina por foto da placa"><br><sub><b>Foto da placa</b>: a IA sugere os dados e você confere.</sub></td>
</tr>
</table>

### Consumo e emissões

<table>
<tr>
<td width="50%"><img src="docs/img/prints/consumo.png" alt="Tela de consumo"><br><sub><b>Consumo</b>: kWh e custo calculados automaticamente.</sub></td>
<td width="50%"><img src="docs/img/prints/emissoes.png" alt="Tela de emissões de CO₂"><br><sub><b>Emissões</b>: quanto CO₂ cada máquina gera por mês.</sub></td>
</tr>
</table>

### Análises e Eco

<table>
<tr>
<td width="68%" valign="top"><img src="docs/img/prints/analise.png" alt="Análises: ranking das máquinas por consumo, custo e emissão"><br><sub><b>Análises</b>: qual máquina pesa mais no consumo, no custo e nas emissões.</sub></td>
<td width="32%" valign="top"><img src="docs/img/prints/eco.png" alt="Chat com o Eco, o assistente do sistema"><br><sub><b>Eco</b>: pergunte sobre o seu consumo em linguagem natural.</sub></td>
</tr>
</table>

### Relatórios e acesso

<table>
<tr>
<td width="33%"><img src="docs/img/prints/relatorios.png" alt="Tela de relatórios"><br><sub><b>Relatórios</b>: CSV e PDF.</sub></td>
<td width="33%"><img src="docs/img/prints/home.png" alt="Página inicial"><br><sub><b>Página inicial</b>.</sub></td>
<td width="33%"><img src="docs/img/prints/login.png" alt="Tela de login"><br><sub><b>Login</b>.</sub></td>
</tr>
</table>

### PWA e celular

<div align="center">
<table>
<tr>
<td align="center"><img src="docs/img/prints/mobile-dashboard.jpg" alt="Dashboard no celular" width="230"><br><sub><b>Dashboard</b></sub></td>
<td align="center"><img src="docs/img/prints/mobile-maquinas.jpg" alt="Máquinas no celular" width="230"><br><sub><b>Máquinas</b></sub></td>
<td align="center"><img src="docs/img/prints/mobile-eco.jpg" alt="Eco no celular" width="230"><br><sub><b>Eco</b></sub></td>
</tr>
</table>
</div>

<br>

## Como funciona

### Cálculo de consumo e emissão

Tudo parte da energia que a máquina usa em um mês:

$$
E_{\text{mês}}\ (\text{kWh}) = P\ (\text{kW}) \times h_{\text{dia}} \times d_{\text{mês}}
$$

$$
\text{Emissão}\ (\text{kg CO}_2) = E_{\text{mês}} \times 0{,}0461
$$

$$
\text{Custo}\ (\text{reais}) = E_{\text{mês}} \times \text{tarifa}\ (\text{reais por kWh})
$$

| Símbolo | O que é | Unidade | De onde vem |
|:---:|---|:---:|---|
| **P** | Potência da máquina | kW | Placa da máquina (se vier em cv, hp ou W, o sistema converte) |
| **h<sub>dia</sub>** | Horas de uso por dia | h | Informado no cadastro do consumo |
| **d<sub>mês</sub>** | Dias de uso por mês | dias | Informado no cadastro do consumo |
| **E<sub>mês</sub>** | Energia consumida no mês | kWh | Calculada pelo sistema |
| **0,0461** | Fator de emissão | kg CO₂ por kWh | Média anual do SIN em 2025, divulgada pelo MCTI |

> [!NOTE]
> **0,0461 tCO₂/MWh é o mesmo que 0,0461 kg CO₂/kWh** (ou 46,1 kg CO₂/MWh). É o fator médio anual consolidado do Sistema Interligado Nacional (SIN) para 2025.

> [!IMPORTANT]
> O resultado é uma **estimativa**: depende das horas e dos dias informados e da potência da placa, que a máquina nem sempre usa por inteiro. O fator de emissão também varia ao longo do tempo. Por isso cada registro guarda o fator utilizado. A medição real com sensores (Arduino) é o próximo passo do projeto.

### Inteligência artificial

O Descarboniza usa o **Google Gemini** em um serviço próprio, escrito em **Python com FastAPI**, separado do site.

```mermaid
sequenceDiagram
    autonumber
    actor U as 👤 Usuário
    participant S as 🌐 Site (ASP.NET)
    participant IA as 🧠 Serviço de IA (FastAPI)
    participant G as ✨ Gemini

    U->>S: Envia a foto da placa
    S->>S: Valida tipo e tamanho da imagem
    S->>IA: Imagem + chave de API
    IA->>G: Imagem + instruções de leitura
    G-->>IA: Fabricante, modelo, kW, V e A
    IA->>IA: Converte unidades (cv, hp, W → kW) e valida
    IA-->>S: Campos lidos + o que não foi identificado
    S-->>U: Formulário preenchido para conferir
    U->>S: Corrige o que for preciso e salva
```

**Quem faz o quê**

| Tarefa | Quem faz |
|---|---|
| Ler a foto da placa | IA (Gemini) |
| Converter unidades e validar valores | **Código do sistema** (conta exata, sem depender da IA) |
| Confirmar os dados antes de salvar | **Pessoa usuária** |
| Calcular consumo, custo e emissão | **Código do sistema** |
| Sugerir retrofit e conversar no chat | IA, com as regras e os dados da conta enviados pelo sistema |

**Cuidados com a IA**

- a foto **não é armazenada**: só os dados que a pessoa confirmou vão para o banco;
- se a imagem não for uma placa, o sistema avisa e pede outra foto ou o preenchimento manual;
- o chat usa **somente os dados da conta** e tem regras para não sair do assunto, mas a IA **pode errar**, e o sistema avisa isso na tela;
- se o modelo principal estiver sobrecarregado, o serviço tenta um modelo reserva.

<br>

## Arquitetura

```mermaid
flowchart LR
    U(["👤 Usuário<br/>navegador / PWA"]) -->|HTTPS| W

    subgraph R["☁️ Render"]
        W["🌐 Site<br/>ASP.NET Core 8 MVC"]
        I["🧠 Serviço de IA<br/>Python · FastAPI"]
    end

    W -->|"EF Core"| DB[("🐘 PostgreSQL<br/>Neon")]
    W -->|"chave de API"| I
    I -->|"API"| G{{"✨ Google Gemini"}}
    W -->|"API"| B["✉️ Brevo<br/>e-mails de senha"]
```

**Modelo de dados**

```mermaid
erDiagram
    USUARIO ||--o{ MAQUINA : possui
    MAQUINA ||--o| CONSUMO : tem
    MAQUINA ||--o| EMISSAO_CARBONO : gera

    MAQUINA {
        int IdMaquina
        string Fabricante
        string Modelo
        double Potencia
        double Tensao
        double Corrente
    }
    CONSUMO {
        double HorasUsoDia
        double DiasUsoMes
        double TarifaKwh
        double ConsumoKwhMes
    }
    EMISSAO_CARBONO {
        double ConsumoKwh
        double FatorEmissao
        double EmissaoKgCo2
    }
```

<br>

## Tecnologias

<div align="center">

<img src="https://skillicons.dev/icons?i=cs,dotnet,html,css,js,bootstrap,postgres,py,fastapi,docker,git,github,visualstudio,vscode,arduino&perline=8" alt="Tecnologias usadas: C#, .NET, HTML, CSS, JavaScript, Bootstrap, PostgreSQL, Python, FastAPI, Docker, Git, GitHub, Visual Studio, VS Code e Arduino">

<br><br>

[![Render](https://img.shields.io/badge/Render-hospedagem-0F766E?style=for-the-badge&logo=render&logoColor=white&labelColor=1F2937)](https://render.com/)
[![Neon](https://img.shields.io/badge/Neon-PostgreSQL_na_nuvem-047857?style=for-the-badge&logo=neon&logoColor=white&labelColor=1F2937)](https://neon.tech/)
[![Brevo](https://img.shields.io/badge/Brevo-e--mails-0B6E4F?style=for-the-badge&logo=brevo&logoColor=white&labelColor=1F2937)](https://www.brevo.com/)
[![UptimeRobot](https://img.shields.io/badge/UptimeRobot-monitoramento-15803D?style=for-the-badge&logo=uptimerobot&logoColor=white&labelColor=1F2937)](https://uptimerobot.com/)

</div>

| Camada | Tecnologia | Para quê |
|---|---|---|
| **Site** | ASP.NET Core 8 MVC · Razor · C# | Telas, regras de negócio e cálculos |
| **Acesso** | ASP.NET Identity | Login, senhas com hash e área de conta |
| **Dados** | Entity Framework Core · PostgreSQL (Neon) | Máquinas, consumos e emissões |
| **Interface** | HTML · CSS · JavaScript · Bootstrap | Layout responsivo, tema claro/escuro e PWA |
| **IA** | Python · FastAPI · Google Gemini | Leitura da placa, retrofit e chat |
| **E-mail** | Brevo | Recuperação de senha |
| **Hospedagem** | Render (Docker) · UptimeRobot | Publicação e monitoramento |

<br>

## PWA e celular

O site pode ser **instalado como aplicativo** no celular e no computador. Ele usa *service worker* para guardar os arquivos estáticos e mostra uma página offline amigável quando não há internet.

No Android (Chrome): abra o site → menu ⋮ → **Instalar aplicativo**.

<br>

## Segurança e privacidade

**O que já está implementado**

- 🔑 login com **ASP.NET Identity**, senhas guardadas com **hash**;
- 🧱 proteção **antiforgery** (CSRF) nos formulários e telas protegidas por login;
- 👤 cada pessoa **só acessa os dados da própria conta**;
- 🔐 comunicação entre o site e o serviço de IA protegida por **chave de API**, com segredos em **variáveis de ambiente**, fora do código;
- 📷 fotos de placas **não são armazenadas**; há limite de tamanho e verificação do tipo de imagem;
- 🧾 página de **Privacidade** e, conforme a LGPD (Lei 13.709/2018), opções para **baixar** e **excluir** os dados pessoais.

**Em evolução:** bloqueio de login após várias tentativas, limite de requisições, cabeçalhos de segurança HTTP, HSTS e confirmação de e-mail no cadastro.

<br>

## Executar localmente

<details>
<summary><b>Pré-requisitos</b></summary>

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- PostgreSQL local ou um banco na nuvem (como o [Neon](https://neon.tech/))
- [Python 3.11+](https://www.python.org/) e uma chave do [Google AI Studio](https://aistudio.google.com/) (para a IA)
- Git

</details>

<details>
<summary><b>1. Site (ASP.NET Core)</b></summary>

```bash
git clone https://github.com/victodcff/Descarboniza.git
cd Descarboniza/Descarboniza
```

Guarde as configurações com **User Secrets** (elas ficam fora do repositório):

```bash
dotnet user-secrets set "ConnectionStrings:DescarbonizaContextConnection" "Host=localhost;Database=descarboniza;Username=postgres;Password=SUA_SENHA"
```

Crie as tabelas e rode:

```bash
dotnet tool install --global dotnet-ef
dotnet ef database update
dotnet run
```

Abra o endereço que aparecer no terminal. Para testar a recuperação de senha, configure também `Brevo:ApiKey`, `Brevo:RemetenteEmail`, `Brevo:RemetenteNome` e `App:UrlPublica`.

</details>

<details>
<summary><b>2. Serviço de IA (FastAPI + Gemini)</b></summary>

No repositório do serviço de IA ([`DescarbonizaIA-API`](https://github.com/victodcff/DescarbonizaIA-API)):

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install fastapi "uvicorn[standard]" python-multipart google-genai pillow python-dotenv
```

Crie um arquivo `.env` com a sua chave (**nunca** envie esse arquivo ao GitHub):

```env
GEMINI_API_KEY=sua-chave-aqui
IA_SERVICE_TOKEN=um-token-qualquer
```

```bash
uvicorn main:app --port 8000
```

No site, deixe `IaService:BaseUrl` vazio (ele usa `http://127.0.0.1:8000/`) e, se definiu o token acima, informe o mesmo valor:

```bash
dotnet user-secrets set "IaService:Token" "um-token-qualquer"
```

</details>

<details>
<summary><b>Variáveis de ambiente (hospedagem)</b></summary>

| Serviço | Variável | O que é |
|---|---|---|
| Site | `ConnectionStrings__DescarbonizaContextConnection` | Conexão com o PostgreSQL |
| Site | `IaService__BaseUrl` | Endereço público do serviço de IA |
| Site | `IaService__Token` | Mesma chave usada pelo serviço de IA |
| Site | `Brevo__ApiKey` · `Brevo__RemetenteEmail` · `Brevo__RemetenteNome` | Envio de e-mails |
| Site | `App__UrlPublica` | Endereço público do site (links dos e-mails) |
| IA | `GEMINI_API_KEY` | Chave da API do Gemini |
| IA | `IA_SERVICE_TOKEN` | Chave exigida do site (cabeçalho `X-Api-Key`) |
| IA | `GEMINI_MODEL` · `GEMINI_MODEL_FALLBACK` | Modelo principal e reserva (opcionais) |

O site é publicado no Render com o `Dockerfile` da raiz do repositório.

</details>

<br>

## Estrutura do projeto

```text
Descarboniza/
├── Dockerfile                  # publicação do site no Render
├── Descarboniza.sln
├── docs/img/                   # banner e imagens deste README
└── Descarboniza/               # projeto ASP.NET Core
    ├── Areas/Identity/         # login, cadastro, conta e LGPD
    ├── Controllers/            # Máquina, Consumo, Emissão, Dashboard, Relatórios, Chat
    ├── Services/               # cálculo de emissão, análise, IA, e-mail
    ├── ViewModels/             # dados enviados às telas
    ├── Views/                  # telas Razor
    ├── Migrations/             # histórico do banco (EF Core)
    └── wwwroot/                # CSS, JS, imagens, manifesto PWA e service worker
```

<br>

## Equipe

<div align="center">

<img src="docs/img/senai.png" alt="SENAI" height="52">

<br><br>

**Projeto de TCC · Técnico em Desenvolvimento de Sistemas · SENAI**

<br>

<table>
<tr>
<td align="center" width="20%"><a href="https://github.com/guilherme-ogreofcodes"><img src="https://github.com/guilherme-ogreofcodes.png?size=160" width="96" alt="Guilherme Pereira"><br><b>Guilherme Pereira</b><br><sub>@guilherme-ogreofcodes</sub></a></td>
<td align="center" width="20%"><a href="https://github.com/S1LVZ"><img src="https://github.com/S1LVZ.png?size=160" width="96" alt="João Victor"><br><b>João Victor</b><br><sub>@S1LVZ</sub></a></td>
<td align="center" width="20%"><a href="https://github.com/JulliaGabriella"><img src="https://github.com/JulliaGabriella.png?size=160" width="96" alt="Júlia Gabriela"><br><b>Júlia Gabriela</b><br><sub>@JulliaGabriella</sub></a></td>
<td align="center" width="20%"><a href="https://github.com/GingerProgrammer"><img src="https://github.com/GingerProgrammer.png?size=160" width="96" alt="Mariana Fernandes"><br><b>Mariana Fernandes</b><br><sub>@GingerProgrammer</sub></a></td>
<td align="center" width="20%"><a href="https://github.com/victodcff"><img src="https://github.com/victodcff.png?size=160" width="96" alt="Rodrigo Victor"><br><b>Rodrigo Victor</b><br><sub>@victodcff</sub></a></td>
</tr>
</table>

<br>

<a href="https://github.com/wallaceolive"><img src="https://github.com/wallaceolive.png?size=160" width="96" alt="Wallace Oliveira"></a>

**Instrutor:** [Wallace Oliveira](https://github.com/wallaceolive) · [@wallaceolive](https://github.com/wallaceolive)

</div>

<br>

## Licença e aviso

Este é um **projeto acadêmico**, distribuído sob a **licença MIT**: você pode usar, copiar e adaptar o código, mantendo o aviso de autoria. Veja o arquivo [LICENSE](LICENSE).

O nome e a marca **SENAI** pertencem aos seus titulares e são citados aqui apenas para identificar a instituição de ensino em que o trabalho foi desenvolvido. O projeto **não é um produto oficial** do SENAI.

<br>

<div align="center">

<img src="docs/img/divider.svg" alt="" width="100%">

**Menos carbono. Mais eficiência. Mais futuro.**

</div>
