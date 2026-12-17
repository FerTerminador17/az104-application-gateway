# 🌐 Laboratório AZ-104 | Módulo 06 — Lab B: Azure Application Gateway (WAF v2), DNS personalizado e Listener HTTPS

![Azure](https://img.shields.io/badge/Microsoft%20Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![AZ-104](https://img.shields.io/badge/AZ--104-M%C3%B3dulo%2006%20Lab%20B-blue?style=for-the-badge)
![Application Gateway](https://img.shields.io/badge/Application%20Gateway-WAF%20v2-107C10?style=for-the-badge)
![HTTPS](https://img.shields.io/badge/HTTPS-TLS%201.2-5E5E5E?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-success?style=for-the-badge)
![Author](https://img.shields.io/badge/GitHub-FerTerminador17-181717?style=for-the-badge&logo=github)

> ## 📌 Para quem é este documento
> Este laboratório foi documentado para que **qualquer pessoa possa acompanhar do começo ao fim, estudar e aprender** — quem está se preparando para o **AZ-104**, ou eu mesmo no futuro, caso queira lembrar *o que fiz, por que fiz e como fiz*.
>
> Cada conceito é explicado **antes** de ser usado. Cada etapa mostra **a tela real** (as 17 imagens da pasta `images/`), os **comandos** e o **resultado esperado**. Não é necessário conhecer o assunto previamente.

| | |
|---|---|
| **Autor** | Erlan Fernando — [@FerTerminador17](https://github.com/FerTerminador17) |
| **Executado em** | Dezembro/2026 |
| **Certificação** | Microsoft Certified: Azure Administrator Associate (**AZ-104**) — Módulo 06, Lab B |
| **Laboratórios cobertos** | **LAB 04** — Deploy do Application Gateway (HTTP) e **LAB 05** — Listener HTTPS |
| **Resource Group** | `rg-az104-mod06` (East US, tag `Empresa : Slytech`) e `rg-az104-resources` (zona DNS) |
| **Ferramentas** | Portal do Azure, navegador, Windows PowerShell |

> **Nota de organização:** o roteamento **Multi-Site (LAB 06)** foi separado e será documentado em outro laboratório/repositório.

---

## 📚 Sumário

1. [Como usar este documento](#1-como-usar-este-documento)
2. [Objetivo e cenário](#2-objetivo-e-cenário)
3. [Conceitos explicados do zero](#3-conceitos-explicados-do-zero)
4. [Arquitetura da solução](#4-arquitetura-da-solução)
5. [Inventário completo do ambiente](#5-inventário-completo-do-ambiente)
6. [Pré-requisitos](#6-pré-requisitos)
7. [Passo a passo detalhado com evidências](#7-passo-a-passo-detalhado-com-evidências)
8. [Resultados dos testes](#8-resultados-dos-testes)
9. [Comandos PowerShell utilizados](#9-comandos-powershell-utilizados)
10. [Erros comuns e como resolver](#10-erros-comuns-e-como-resolver)
11. [Lições aprendidas (foco no AZ-104)](#11-lições-aprendidas-foco-no-az-104)
12. [Próximos passos](#12-próximos-passos)
13. [Glossário](#13-glossário)
14. [Estrutura do repositório](#14-estrutura-do-repositório)

---

## 1. Como usar este documento

| Se você… | Leia… |
|----------|-------|
| **Nunca ouviu falar de Application Gateway** | Seções **2, 3 e 4**, depois acompanhe a seção 7 olhando as imagens. |
| **Quer refazer o laboratório** | Seções **5, 6 e 7** e os comandos da **9**. |
| **Está estudando para o AZ-104** | Seção **11**. |
| **Algo deu errado** | Seção **10**. |

**Convenções:** `texto assim` = nome de recurso, comando ou valor exato. 📸 = print real do laboratório. 💡 = dica. ⚠️ = atenção (custo, segurança ou erro frequente).

---

## 2. Objetivo e cenário

Este laboratório continua o anterior (Lab A, com o Load Balancer) e usa as **mesmas duas VMs web** (`vm-web01` e `vm-web02`, com IIS). Agora, em vez de balancear em Camada 4, a empresa fictícia **Slytech** quer um balanceador **inteligente (Camada 7)**, com **firewall de aplicação (WAF)** e acesso por **HTTPS** usando o seu próprio domínio.

**O que o laboratório prova:**

1. **LAB 04:** o **Application Gateway** (`appgw-web`) é implantado em uma **sub-rede dedicada** (`sub-appgw01`), com backend pool de duas VMs, e o teste de saúde (*health*) mostra as duas **Healthy**.
2. O acesso HTTP pelo **IP público** (`52.188.77.43`) chega às duas VMs.
3. **LAB 05:** o domínio **`slytech.dev`** é apontado para o gateway por um **registro A** no **Azure DNS**.
4. Um **certificado TLS** (`slytech-web`) é carregado e um **listener HTTPS** (`lst-web-443`, porta 443) é criado.
5. O acesso por `https://slytech.dev` funciona, com cadeado, e o tráfego é **distribuído entre as duas VMs**.

---

## 3. Conceitos explicados do zero

### 3.1 O que é o Application Gateway
É um balanceador de carga de **Camada 7** (aplicação: HTTP/HTTPS). Diferente do Load Balancer (Camada 4), ele **entende o conteúdo da requisição**: URL, cabeçalhos, nome do site, cookies. Isso permite, por exemplo, roteamento por domínio ou caminho, **terminação de TLS** e **WAF**.

| | Load Balancer | Application Gateway |
|---|---|---|
| Camada | 4 (TCP/UDP) | **7 (HTTP/HTTPS)** |
| Decide por | IP e porta | URL, host, cabeçalhos, cookies |
| TLS/SSL | Não termina | **Termina TLS** no gateway |
| WAF | Não | **Sim** (tier WAF v2) |
| Sub-rede | Não exige dedicada | **Exige sub-rede dedicada** |

### 3.2 Componentes e como se encaixam

```text
Cliente --> [Frontend IP] --> [Listener] --> [Rule] --> [Backend settings] --> [Backend pool] --> VMs
               (IP público)   (porta/protocolo)  (liga tudo)   (porta/protocolo       (alvos)
                                                                 do backend)
```

| Componente | Função | Neste laboratório |
|-----------|--------|-------------------|
| **Frontend IP** | IP por onde o tráfego chega | `pip-appgw01` (`52.188.77.43`) |
| **Listener** | "Escuta" uma porta e protocolo | `ls-web-80` (HTTP) e `lst-web-443` (HTTPS) |
| **Routing rule** | Liga um listener a um backend | `rule-web-80` (prioridade 300) e `rule-web-443` (310) |
| **Backend settings** | Como falar com o backend (porta, protocolo, afinidade) | `sts-http`, porta 80, HTTP |
| **Backend pool** | As VMs que atendem | `bpool-srv-web` |
| **Health probe** | Teste de saúde das VMs | **Probe padrão** (nenhum personalizado) |

### 3.3 Terminação de TLS
O **certificado fica no gateway**. O cliente fala **HTTPS** com o gateway; o gateway descriptografa e fala **HTTP (porta 80)** com as VMs. Vantagem: as VMs não precisam gerenciar certificado. (Para criptografia até as VMs, existe o *end-to-end TLS*, que não foi usado aqui.)

### 3.4 Health probe padrão
Sem um probe personalizado, o gateway usa um **probe padrão**: faz uma requisição HTTP à raiz (`/`) de cada VM, na porta e protocolo das *backend settings*, e considera saudável a resposta com código **200 a 399**. É o que aparece como *"Success. Received 200 status code"*.

### 3.5 WAF (Web Application Firewall)
Protege contra ataques comuns (injeção de SQL, XSS etc.) usando regras gerenciadas. Dois modos:
- **Detection:** só **registra** o que seria bloqueado.
- **Prevention:** **bloqueia** as requisições suspeitas.

### 3.6 Sub-rede dedicada
O Application Gateway v2 precisa de **uma sub-rede só dele**. Aqui: `sub-appgw01` (`10.1.3.0/24`), separada das sub-redes das VMs (`sub-web01` e `sub-web02`).

### 3.7 Azure DNS, registro A e domínio
- **Zona DNS:** contêiner dos registros do domínio (`slytech.dev`).
- **Registro A:** liga um nome a um endereço IPv4. O registro `@` (domínio raiz) aponta para `52.188.77.43`.
- **Registros TXT `_acme-challenge`:** usados na **validação de domínio** para emitir certificados via protocolo ACME.
- Para a internet resolver o domínio no Azure DNS, os **servidores de nomes** da zona (`ns1-07.azure-dns.com` etc.) precisam estar configurados no **registrador** do domínio.

### 3.8 Política de SSL
Define a versão mínima do TLS e as cifras aceitas. A política padrão `AppGwSslPolicy20220101` exige **TLS 1.2 ou superior**.

---

## 4. Arquitetura da solução

```text
          Internet
             |
   https://slytech.dev (443)   http://52.188.77.43 (80)
             |
     DNS: slytech.dev (A) --> 52.188.77.43
             |
   +---------v------------------------------------------+
   |  appgw-web  (WAF v2, East US, zonas 1,2,3)         |
   |  sub-appgw01  10.1.3.0/24                          |
   |  pip-appgw01  52.188.77.43                         |
   |                                                    |
   |  ls-web-80  --rule-web-80--\                       |
   |                             >-- sts-http (80/HTTP) |
   |  lst-web-443 --rule-web-443-/   --> bpool-srv-web  |
   |  (certificado slytech-web, TLS 1.2)                |
   |  WAF-Pol (modo Detection)                          |
   +------------------+---------------+-----------------+
                      |               |
              +-------v----+   +------v-----+
              | vm-web01   |   | vm-web02   |
              | 10.1.1.4   |   | 10.1.2.4   |
              | sub-web01  |   | sub-web02  |
              +------------+   +------------+
                    vnet-web  (nsg-prd01 nas sub-redes web)
```

```mermaid
flowchart TB
    U["Usuário"] -->|"https://slytech.dev"| DNS["Azure DNS<br/>slytech.dev (A)"]
    DNS --> PIP["pip-appgw01<br/>52.188.77.43"]
    PIP --> AGW["appgw-web (WAF v2)<br/>lst-web-443 · ls-web-80"]
    AGW -. "WAF-Pol (Detection)" .- AGW
    AGW -->|"HTTP 80 (sts-http)"| BP["bpool-srv-web"]
    BP --> V1["vm-web01 · 10.1.1.4"]
    BP --> V2["vm-web02 · 10.1.2.4"]
```

📸 **Topologia do Application Gateway no Resource Visualizer** (`appgw-web`, ligado ao IP público `pip-appgw01` e à política `WAF-Pol`):

![Topologia no Resource Visualizer](images/00-topologia-appgw-resource-visualizer.png)

---

## 5. Inventário completo do ambiente

| Recurso | Nome | Tipo | Detalhes |
|---------|------|------|----------|
| Resource Group | `rg-az104-mod06` | Resource Group | East US, tag `Empresa : Slytech` |
| Virtual Network | `vnet-web` | VNet | `sub-web01` `10.1.1.0/24`, `sub-web02` `10.1.2.0/24`, `sub-appgw01` `10.1.3.0/24` |
| NSG | `nsg-prd01` | Network Security Group | Associado a `sub-web01` e `sub-web02` |
| Application Gateway | `appgw-web` | WAF V2 | East US (zonas 1, 2, 3), sub-rede `sub-appgw01` |
| IP público | `pip-appgw01` | Public IP | `52.188.77.43` |
| Política WAF | `WAF-Pol` | WAF policy | Habilitada, modo **Detection**, 1 associação |
| Backend pool | `bpool-srv-web` | Pool | Round Robin: `vm-web01` (`10.1.1.4`, NIC `vm-web01576`) e `vm-web02` (`10.1.2.4`, NIC `vm-web02536`) |
| Backend settings | `sts-http` | Configuração | Porta 80, HTTP, affinity por cookie **desabilitada**, sem probe personalizado |
| Listener | `ls-web-80` | HTTP | Porta 80, regra `rule-web-80` |
| Listener | `lst-web-443` | HTTPS | Porta 443, regra `rule-web-443` |
| Regras de roteamento | `rule-web-80` / `rule-web-443` | Basic | Prioridades 300 e 310 |
| Política de SSL | `AppGwSslPolicy20220101` | Padrão | Versão mínima `TLSv1_2` |
| Certificado | `slytech-web` | Uploaded | CN `slytech.dev`, ativo até 16/03/2027 |
| Zona DNS | `slytech.dev` | Azure DNS | RG `rg-az104-resources`, Global, 5 recordsets, tag `Empresa : Slytech` |

---

## 6. Pré-requisitos

- Conta Azure com permissão **Owner** ou **Contributor**.
- O ambiente do **Lab A**: `vnet-web`, `nsg-prd01` e as VMs `vm-web01` e `vm-web02` com **IIS** respondendo uma página que mostra o nome do servidor.
- Um **domínio** próprio (aqui, `slytech.dev`) e um **certificado TLS** (arquivo `.pfx`) válido para ele.
- Cota para o Application Gateway v2 e IP público **Standard**.
- ⚠️ O **Application Gateway WAF v2 é caro**. Planeje o laboratório para apagar tudo logo após.

---

## 7. Passo a passo detalhado com evidências

### LAB 04 — Deploy do Application Gateway

#### Bloco 1 — Rede: a sub-rede dedicada

Na `vnet-web`, foi criada a sub-rede **`sub-appgw01` (`10.1.3.0/24`)**, exclusiva do gateway. As sub-redes das VMs (`sub-web01` e `sub-web02`, com 250 IPs livres cada) continuam com o `nsg-prd01`. A do gateway **não tem NSG** e nenhum outro recurso.

📸 **Evidência:**

![Sub-redes da vnet-web](images/01-vnet-web-subnets.png)

💡 O Azure reserva 5 IPs em cada sub-rede, por isso uma `/24` mostra 250 IPs disponíveis.

#### Bloco 2 — Criar o Application Gateway

**Portal:** `Application gateways` → **Create**:

| Campo | Valor |
|-------|-------|
| Nome | `appgw-web` |
| Região | East US |
| Tier | **WAF V2** |
| Zonas | 1, 2, 3 |
| Política WAF | `WAF-Pol` |
| VNet / sub-rede | `vnet-web` / `sub-appgw01` |
| Frontend | IP público novo `pip-appgw01` |
| Backend pool | `bpool-srv-web` com `vm-web01` e `vm-web02` |
| Backend settings | `sts-http` (HTTP, 80) |
| Listener e regra | `ls-web-80` e `rule-web-80` |

📸 **Evidência — visão geral do gateway** (tier WAF V2, East US zonas 1,2,3, `vnet-web/sub-appgw01`, IP `52.188.77.43`):

![Visão geral do appgw-web](images/02-appgw-web-overview.png)

#### Bloco 3 — Backend pool

O pool `bpool-srv-web` usa o algoritmo **Round Robin** e tem como alvos as NICs `vm-web01576` e `vm-web02536`. Ele está associado às regras `rule-web-80` e `rule-web-443`.

📸 **Evidência:**

![Edição do backend pool](images/03b-appgw-backend-pool-bpool-srv-web.png)

#### Bloco 4 — Saúde do backend

**Portal:** `appgw-web` → **Backend health**. As duas VMs aparecem **Healthy** (`10.1.1.4` e `10.1.2.4`), porta 80 (`sts-http`), protocolo HTTP e a mensagem *"Success. Received 200 status code"*.

📸 **Evidência:**

![Backend health](images/03-appgw-backend-pool-health.png)

💡 Se uma VM aparecer **Unhealthy**, veja a seção 10.

#### Bloco 5 — Teste HTTP pelo IP público

Ao acessar `http://52.188.77.43` em atualizações sucessivas, o gateway responde com `vm-web01` ou `vm-web02`.

📸 **Evidência — resposta de `vm-web01`:**

![Teste HTTP, vm-web01](images/04a-teste-http-ip-vm-web01.png)

📸 **Evidência — resposta de `vm-web02`:**

![Teste HTTP, vm-web02](images/04b-teste-http-ip-vm-web02.png)

O navegador marca "Inseguro" porque a conexão é **HTTP** sem criptografia, o que é esperado nesta etapa.

---

### LAB 05 — Listener HTTPS e DNS

#### Bloco 6 — Zona DNS e registro A

A zona **`slytech.dev`** está no Azure DNS, em outro Resource Group (`rg-az104-resources`), com escopo **Global**. A visão geral mostra 5 recordsets e os 4 servidores de nomes.

📸 **Evidência — visão geral da zona:**

![Zona DNS slytech.dev](images/05-dns-apontamento-slytech-dev.png)

Os registros da zona:

| Nome | Tipo | TTL | Valor |
|------|------|-----|-------|
| `@` | **A** | 3600 | **`52.188.77.43`** (IP do gateway) |
| `@` | NS | 172800 | `ns1-07.azure-dns.com.` e outros 3 servidores |
| `@` | SOA | 3600 | Registro de autoridade da zona |
| `_acme-challenge` | TXT | 3600 | Validação de domínio (ACME) |
| `_acme-challenge.www` | TXT | 3600 | Validação de domínio (ACME) para `www` |

📸 **Evidência — recordsets:**

![Recordsets da zona](images/05b-dns-recordsets-registro-a.png)

💡 O registro **A do `@`** é o que faz `slytech.dev` apontar para o gateway. Os TXT `_acme-challenge` só servem para comprovar a posse do domínio na emissão do certificado.

#### Bloco 7 — Certificado e listener HTTPS

1. **Listeners** → **Add listener**: nome `lst-web-443`, frontend **Public**, protocolo **HTTPS**, porta **443**.
2. Carregue o certificado (`.pfx`) com o nome `slytech-web`.
3. Crie a regra **`rule-web-443`** ligando o listener ao `bpool-srv-web` e às *backend settings* `sts-http`.

📸 **Evidência — listeners e política de SSL** (`lst-web-443` HTTPS 443 e `ls-web-80` HTTP 80; política `AppGwSslPolicy20220101`, **TLSv1_2**, com as cifras permitidas):

![Listeners e política de SSL](images/06-appgw-listener-https.png)

📸 **Evidência — certificado do listener** (`slytech-web`, tipo *Uploaded*, CN `slytech.dev`, ativo até 16/03/2027, 1 listener associado):

![Certificado TLS do listener](images/06b-appgw-listener-tls-certificate.png)

#### Bloco 8 — Regras, backend settings, probe e WAF

**Regras de roteamento** — as duas do tipo *Basic*:

| Regra | Listener | Prioridade |
|-------|----------|------------|
| `rule-web-80` | `ls-web-80` | 300 |
| `rule-web-443` | `lst-web-443` | 310 |

📸 **Evidência:**

![Regras de roteamento](images/08a-appgw-rules.png)

**Backend settings** — `sts-http`, porta 80, protocolo HTTP, **cookie-based affinity desabilitado** (cada requisição pode ir para uma VM diferente) e sem probe personalizado.

📸 **Evidência:**

![Backend settings](images/08b-appgw-backend-settings.png)

**Health probes** — a lista aparece **vazia** (*No results*), ou seja, o gateway usa o **probe padrão**.

📸 **Evidência:**

![Health probes](images/08c-appgw-health-probe.png)

**Política WAF `WAF-Pol`** — estado **Enabled**, modo **Detection**, 1 associação (o `appgw-web`). O botão "Switch to prevention mode" mostra que dá para passar ao modo que bloqueia.

📸 **Evidência:**

![Política WAF](images/08d-waf-policy.png)

---

### Testes finais

#### Bloco 9 — Acesso por HTTPS

Ao abrir **`https://slytech.dev`** o navegador mostra o **cadeado** e a página de uma das VMs.

📸 **Evidência:**

![Teste HTTPS no navegador](images/07-teste-https-slytech-dev.png)

#### Bloco 10 — Prova do balanceamento via HTTPS

Um navegador pode mostrar sempre a mesma VM. Para provar a distribuição, o teste foi feito no PowerShell, **abrindo uma conexão nova a cada requisição**:

```powershell
1..20 | ForEach-Object {
    (Invoke-WebRequest -Uri "https://slytech.dev" -UseBasicParsing -DisableKeepAlive).Content.Trim()
    Start-Sleep -Milliseconds 500
}
```

**Resultado:** das 20 respostas, **10 vieram de `vm-web01` e 10 de `vm-web02`**, em ordem irregular. Isso confirma o balanceamento entre as duas VMs, e como o comando usou `https://` sem erro, o **certificado foi aceito** como confiável.

📸 **Evidência:**

![Balanceamento via HTTPS](images/07b-teste-https-balanceamento.png)

💡 Os caracteres `ï»¿` antes do `<h1>` são o **BOM do UTF-8** da página, não um erro.

---

### Bloco 11 — Limpeza (FinOps)

- Apague o Resource Group `rg-az104-mod06`: ele remove o gateway, o IP, a política WAF, as VMs e a rede.
- ⚠️ A **zona DNS** está em **outro RG** (`rg-az104-resources`) e **não** é removida junto. Se não for mais usada, apague-a à parte.
- ⚠️ O **Application Gateway WAF v2 cobra por hora**, mesmo sem tráfego.

```powershell
Remove-AzResourceGroup -Name "rg-az104-mod06" -Force
```

---

## 8. Resultados dos testes

| Teste | Esperado | Obtido | Evidência |
|-------|----------|--------|-----------|
| Sub-rede dedicada | `10.1.3.0/24` | ✅ | `01` |
| Gateway WAF v2 | Zonas 1, 2, 3 | ✅ | `02` |
| Backend health | 2 de 2 Healthy | ✅ | `03` |
| Alvos do pool | 2 NICs | ✅ | `03b` |
| HTTP pelo IP | Responde | ✅ | `04a`, `04b` |
| Registro A | `@` → `52.188.77.43` | ✅ | `05`, `05b` |
| Listener HTTPS 443 | TLS 1.2 mínimo | ✅ | `06` |
| Certificado | CN `slytech.dev`, ativo | ✅ | `06b` |
| Regras 80 e 443 | Prioridades 300 e 310 | ✅ | `08a` |
| Backend settings | Porta 80 HTTP | ✅ | `08b` |
| WAF | Enabled, Detection | ✅ | `08d` |
| HTTPS no navegador | Cadeado | ✅ | `07` |
| Balanceamento HTTPS | Duas VMs | ✅ 10 / 10 | `07b` |

---

## 9. Comandos PowerShell utilizados

```powershell
# Teste de balanceamento (no computador local)
1..20 | ForEach-Object {
    (Invoke-WebRequest -Uri "https://slytech.dev" -UseBasicParsing -DisableKeepAlive).Content.Trim()
    Start-Sleep -Milliseconds 500
}

# Resumo (quantas respostas por VM)
$r = 1..30 | ForEach-Object {
    (Invoke-WebRequest -Uri "https://slytech.dev" -UseBasicParsing -DisableKeepAlive).Content.Trim()
    Start-Sleep -Milliseconds 700
}
$r | Group-Object | Select-Object Count, Name

# Resolução de DNS e teste da porta 443
Resolve-DnsName slytech.dev -Type A
Test-NetConnection slytech.dev -Port 443

# Limpeza
Remove-AzResourceGroup -Name "rg-az104-mod06" -Force
```

---

## 10. Erros comuns e como resolver

| Sintoma | Causa provável | Solução |
|---------|----------------|---------|
| Backend **Unhealthy** | IIS parado, ou NSG bloqueando o gateway | Confira o `W3SVC` e as regras do `nsg-prd01` para a sub-rede do gateway |
| `502 Bad Gateway` | Backend indisponível ou porta errada | Veja *Backend health* e as *Backend settings* |
| Domínio não resolve | Servidores de nomes não configurados no registrador | Aponte os 4 NS da zona no registrador do domínio |
| Domínio resolve para IP errado | Registro A com valor incorreto | Corrija o `@` para o IP do gateway |
| Navegador alerta de certificado | CN diferente do domínio, ou certificado não confiável | Use certificado válido para o domínio acessado |
| Só uma VM responde | Affinity por cookie ativada, ou conexão reaproveitada | Desative a affinity e use `-DisableKeepAlive` no teste |
| Erro ao criar o gateway | Sub-rede não dedicada | Use uma sub-rede exclusiva |
| Requisição legítima bloqueada | WAF em modo Prevention | Ajuste ou exclua regras gerenciadas, ou volte a Detection |
| Cobrança alta | Gateway WAF v2 deixado ligado | Apague o RG ao final |

---

## 11. Lições aprendidas (foco no AZ-104)

1. **Application Gateway é Camada 7**; Load Balancer é Camada 4.
2. **Exige sub-rede dedicada.**
3. **Fluxo:** frontend → listener → rule → backend settings → backend pool.
4. **Terminação de TLS:** o certificado fica no gateway, e o tráfego até as VMs pode seguir em HTTP.
5. **Sem probe personalizado, vale o probe padrão** (resposta 200 a 399 na raiz).
6. **WAF tem dois modos:** Detection (registra) e Prevention (bloqueia).
7. **Registro A no domínio raiz (`@`)** aponta o domínio para o IP do gateway.
8. **A zona DNS é recurso global** e pode estar em outro RG; apagar o RG do laboratório não a remove.
9. **TLS 1.2** é o mínimo da política de SSL padrão `AppGwSslPolicy20220101`.
10. **Cookie-based affinity** fixa o cliente na mesma VM; desabilitada, a distribuição é por requisição.
11. **Para provar balanceamento**, use várias requisições com conexão nova, e não só o navegador.
12. **FinOps:** o gateway WAF v2 é um dos recursos mais caros do módulo; apague ao final.

---

## 12. Próximos passos

- [ ] **Multi-site (LAB 06):** vários domínios no mesmo gateway, com listeners por *host name*.
- [ ] **Roteamento por caminho** (`/images`, `/video`) para pools diferentes.
- [ ] **Redirecionar HTTP → HTTPS** na regra `rule-web-80`.
- [ ] **Modo Prevention** no WAF e teste de uma requisição maliciosa.
- [ ] **Certificado no Key Vault** em vez de upload manual.
- [ ] **End-to-end TLS** até as VMs.
- [ ] **Autoescala** do gateway e **Infraestrutura como Código** (Bicep ou Terraform).

---

## 13. Glossário

| Termo | Significado |
|-------|-------------|
| **Application Gateway** | Balanceador de Camada 7 com recursos de aplicação web. |
| **WAF** | Firewall de aplicação web. |
| **Listener** | Escuta uma porta e protocolo no frontend. |
| **Routing rule** | Liga um listener ao backend. |
| **Backend pool** | Alvos que atendem as requisições. |
| **Backend settings** | Porta, protocolo e afinidade usados para falar com o backend. |
| **Health probe** | Teste de saúde das VMs. |
| **Terminação de TLS** | O gateway descriptografa o HTTPS. |
| **Round Robin** | Algoritmo que reveza os alvos. |
| **Cookie-based affinity** | Fixa o cliente em um backend por cookie. |
| **Zona DNS** | Contêiner de registros de um domínio. |
| **Registro A / NS / TXT** | Nome → IPv4 / servidores de nomes / texto livre. |
| **ACME** | Protocolo de emissão automática de certificados. |
| **BOM** | Marcador de codificação UTF-8 no início de um arquivo. |
| **FinOps** | Controle e otimização de custos na nuvem. |

---

## 14. Estrutura do repositório

```text
az104-application-gateway/
├── README.md
└── images/
    ├── 00-topologia-appgw-resource-visualizer.png
    ├── 01-vnet-web-subnets.png
    ├── 02-appgw-web-overview.png
    ├── 03-appgw-backend-pool-health.png
    ├── 03b-appgw-backend-pool-bpool-srv-web.png
    ├── 04a-teste-http-ip-vm-web01.png
    ├── 04b-teste-http-ip-vm-web02.png
    ├── 05-dns-apontamento-slytech-dev.png
    ├── 05b-dns-recordsets-registro-a.png
    ├── 06-appgw-listener-https.png
    ├── 06b-appgw-listener-tls-certificate.png
    ├── 07-teste-https-slytech-dev.png
    ├── 07b-teste-https-balanceamento.png
    ├── 08a-appgw-rules.png
    ├── 08b-appgw-backend-settings.png
    ├── 08c-appgw-health-probe.png
    └── 08d-waf-policy.png
```

---

*Documentação elaborada por **Erlan Fernando ([@FerTerminador17](https://github.com/FerTerminador17))** durante os estudos para a certificação **Microsoft Certified: Azure Administrator Associate (AZ-104)**. Laboratório executado em dezembro/2026.*
