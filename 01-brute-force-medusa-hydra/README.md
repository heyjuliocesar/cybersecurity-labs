# Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

Projeto prático desenvolvido no laboratório da DIO, utilizando **Kali Linux** e **Metasploitable2** em ambiente virtualizado e isolado (VirtualBox, rede *host-only*), para simular três cenários distintos de ataque de força bruta/senha e documentar o processo de diagnóstico, correção e mitigação.

> ⚠️ Ambiente 100% controlado e isolado, usado exclusivamente para fins educacionais de cibersegurança ofensiva/defensiva.

## Ambiente

| Máquina | Função | IP |
|---|---|---|
| Kali Linux | Máquina atacante | `192.168.56.102` |
| Metasploitable2 | Alvo vulnerável | `192.168.56.101` |

Rede: **host-only**, isolando o laboratório do restante da rede e da internet.

## Wordlists utilizadas

- `wordlists/user.txt` — usuários comuns/padrão do Metasploitable2
- `wordlists/pass.txt` — senhas fracas comuns
- `wordlists/smb_users.txt` — usuários reais extraídos via enumeração SMB (ver Cenário 3)

Listas propositalmente pequenas (4×4), priorizando demonstrar o conceito e o comportamento da ferramenta em vez de rodar um dicionário gigante.

---

## Cenário 1 — Força bruta em FTP

**Comando:**
```bash
medusa -h 192.168.56.101 -U wordlists/user.txt -P wordlists/pass.txt -M ftp
```

**Flags:**
- `-h` → host alvo
- `-U` / `-P` → arquivos de usuários / senhas
- `-M ftp` → módulo do protocolo FTP

**Resultado:** única credencial válida encontrada: `msfadmin / msfadmin`.

O módulo FTP identifica nativamente sucesso/falha (resposta padronizada do protocolo), então não exige nenhuma configuração extra — diferente do ataque web abaixo.

![Ataque de força bruta em FTP](images/01-ftp-ataque.png)

---

## Cenário 2 — Formulário de login web (DVWA)

### Primeira tentativa (falhou) — diagnóstico

Comando inicial (baseado em tutorial comum para o módulo `http` do Medusa):
```bash
medusa -h 192.168.56.101 -U wordlists/user.txt -P wordlists/pass.txt -M http \
  -m PAGE:'/dvwa/login.php' \
  -m FORM:'username=^USER^&password=^PASS^&Login=Login' \
  -m 'FAIL=Login failed' -t 4
```

**Resultado:** TODAS as combinações retornavam `[SUCCESS]` — falso positivo evidente, acompanhado do aviso:
```
WARNING: Invalid method: PAGE.
WARNING: Invalid method: FORM.
WARNING: Invalid method: FAIL=Login failed.
```

### Causa raiz

![Saída de medusa -M http -q mostrando os parâmetros reais aceitos](images/05-medusa-modulo-http-query.png)

Consultando o próprio módulo (`medusa -M http -q`), descobrimos que a versão instalada (`Medusa v2.3_rc1`, módulo `http.mod` v2.1 "fizzgig") **não implementa os parâmetros `PAGE`/`FORM`/`FAIL`** — ela foi feita apenas para autenticação HTTP Basic/Digest/NTLM, não para formulários HTML com usuário/senha. Os parâmetros reais aceitos são: `USER-AGENT`, `DIR`, `METHOD`, `AUTH`, `DOMAIN`, `CUSTOM-HEADER`.

**Lição:** nunca assumir que a sintaxe de um tutorial se aplica à versão instalada — sempre validar com a documentação da própria ferramenta (`-q`, `--help`, `man`).

### Solução — Hydra

```bash
hydra -L wordlists/user.txt -P wordlists/pass.txt 192.168.56.101 http-form-post \
  '/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:F=Login failed' -t 4
```

A mensagem de falha real do DVWA (`Login failed`) foi confirmada previamente inspecionando a resposta HTTP via DevTools do navegador (aba Network → Response), em uma tentativa de login deliberadamente incorreta.

![Resposta do DVWA confirmando o texto "Login failed"](images/02-dvwa-login-failed-response.png)

**Resultado:** `admin / password` — única credencial válida, coincidindo com o hint do próprio DVWA ("default username is 'admin' with password 'password'").

![Hydra encontrando a credencial admin/password](images/06-hydra-sucesso.png)

### Observações de reconhecimento (via DevTools)
- Headers de resposta revelaram versões desatualizadas: `Apache/2.2.8 (Ubuntu)`, `PHP/5.2.4-2ubuntu5.10` — information disclosure.
- Conexão em `HTTP` puro (sem TLS): credenciais trafegam em texto plano, visíveis a qualquer um capturando tráfego na rede (não confundir com o DevTools, que mostra apenas o próprio tráfego do navegador local).

![Headers de resposta revelando versões do servidor](images/03-dvwa-headers-versao-servidor.png)

![Hint de credencial padrão exposto na própria página do DVWA](images/04-dvwa-hint-credencial.png)

---

## Cenário 3 — Enumeração SMB + Password Spraying

### Enumeração de usuários (sessão nula)

```bash
enum4linux -U 192.168.56.101
```

O servidor Samba aceita **sessão nula** (`username=''`, `password=''`), permitindo listar todas as contas do sistema sem nenhuma credencial — falha clássica de configuração que entrega de graça a etapa mais difícil de um ataque real: a identificação de usuários válidos.

![Enumeração de usuários via enum4linux usando sessão nula](images/07-enum4linux-usuarios.png)

Extração da lista limpa:
```bash
enum4linux -U 192.168.56.101 | grep "user:\[" | awk -F"[][]" '{print $2}' > wordlists/smb_users.txt
```

### Password Spraying

Diferente do brute force tradicional (poucos usuários × muitas senhas), o **password spraying** testa **uma senha** contra **muitos usuários**, evitando bloqueio de conta e reduzindo o rastro de tentativas falhas por conta:

```bash
medusa -h 192.168.56.101 -U wordlists/smb_users.txt -p 'msfadmin' -M smbnt -t 1
```

- `-p` (minúsculo) → uma única senha, testada contra toda a lista de usuários
- `-t 1` → thread única, deliberadamente lento, para simular um spray discreto

**Resultado:** `msfadmin / msfadmin` confirmado entre 35 contas testadas (`[ADMIN$ - Access Allowed]`).

![Password spraying via SMB encontrando msfadmin entre 35 contas](images/08-smb-password-spray-sucesso.png)

---

## Comparativo de detectabilidade

| Ataque | Padrão gerado | Facilidade de detecção |
|---|---|---|
| FTP brute force | Muitas falhas na mesma conta, rápido | Alta — típico gatilho de lockout/alerta |
| DVWA brute force | Muitas falhas na mesma conta, rápido | Alta — mesmo padrão do FTP |
| SMB password spray | Uma falha por conta, muitas contas | Baixa contra lockout por conta; detectável apenas por análise comportamental/correlação entre contas |

A enumeração via sessão nula, por não gerar tentativas de autenticação falha, tende a passar despercebida em ambientes sem monitoramento específico de conexões anônimas.

## Recomendações de mitigação

- **Bloqueio de conta / fail2ban** após N tentativas falhas de login.
- **HTTPS obrigatório** em qualquer formulário de autenticação — nunca transmitir credenciais em texto plano.
- **Desabilitar sessão nula / anonymous logon** (`RestrictAnonymous` no Windows, configuração equivalente no Samba).
- **Rate limiting** na camada de rede/aplicação.
- **Trocar credenciais padrão** (ex: `msfadmin`, `admin/password`) — nunca manter defaults em produção.
- **Monitoramento/SIEM** com detecção de padrões de password spraying (mesma senha, múltiplas contas, janela curta de tempo), não apenas lockout por conta individual.
- **Atualizar versões de software expostas** (Apache/PHP desatualizados vazando em headers facilitam a busca por exploits conhecidos).

## Ferramentas utilizadas

- Kali Linux 2025.x
- Medusa v2.3_rc1
- Hydra v9.5
- enum4linux v0.9.1
- DVWA (Damn Vulnerable Web Application)
- Metasploitable2
