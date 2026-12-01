# Primeiro Desafio

## Objetivos (retirados da chamada da atividade)

Implementar, documentar e compartilhar um projeto prático utilizando Kali Linux e a ferramenta Medusa, em conjunto com ambientes vulneráveis (por exemplo, Metasploitable 2 e DVWA), para simular cenários de ataque de força bruta e exercitar medidas de prevenção.

* Compreender ataques de força bruta em diferentes serviços (FTP, Web, SMB);
* Utilizar o Kali Linux e o Medusa para auditoria de segurança em ambiente controlado;
* Documentar processos técnicos de forma clara e estruturada;
* Reconhecer vulnerabilidades comuns e propor medidas de mitigação;
* Utilizar o GitHub como portfólio técnico para compartilhar documentação e evidências.

# Execução da Atividade

## Etapas Realizadas

### Nmap

**1- Descoberta de Host**
 
 - <u>Comando</u>: `sudo nmap -sn -n <IP>`
 - <u>Print</u>: [Descoberta de Host](images/descoberta-de-host.png)
 - <u>Explicação</u>: a flag `-sn` é usada para que o `nmap` verifique se o servidor está ativo, retornando a mensagem "Host is up" em caso positivo.
A flag `-n` é usada para impedir a resolução de DNS.

**2- Descoberta de Portas Abertas e Inferência de Firewall**

 - <u>Comando</u>: `sudo nmap -vv -sS --reason <IP>`
 - <u>Print</u>: [Portas Abertas 1](images/identificando-portas-abertas-1.png) / [Portas Abertas 2](images/identificando-portas-abertas-2.png) 
 - <u>Explicação</u>: a flag `-vv` é usado para verbosidade, ou seja, gerar um nível maior de informação em tempo real; a flag `--reason` adiciona a coluna `REASON`, que traz as razões pelas quais o `nmap` classificou a porta de uma determinada maneira; quanto à flag `-sS`, ela verifica se há alguma porta aberta no IP alvo, informando se há algum firewall filtrando as portas. 
 
**3- Identificação de Serviços e Versões**

 - <u>Comando 1</u>: `sudo nmap -O <IP>`
 - <u>Comando 2</u>: `sudo nmap -sV -sC <IP>`
 - <u>Comando 3</u>: `sudo nmap -A <IP>`
 - <u>Print</u>: [Identificação de SO](images/identificacao-do-SO-alvo.png) / [Identificação de Serviços 1](images/identificacao-servicos-1.png) / [Identificação de Serviços 2](images/identificacao-servicos-2.png) / [Identificação de Serviços 3](images/identificacao-servicos-3.png)
 - <u>Explicação</u>: a flag `-O` é usada para identificar o Sistema Operacional do IP alvo. Quanto à flag `-sV`, ela é usada para para identificar programa - e sua versão - rodado na porta; a flag `sC` é usada para executar scripts padrões a fim de coletar dados de configuração do programa que roda nas portas; a flag `-A` funciona unindo as funções de `-sC`, `-sV` e `-O`.
 
**4- Enumeração de Configuração e Autenticação** <br>
 - Após as etapas anteriores, que, dentre outras informações, retornaram as portas abertas, algumas dessas portas foram divididas em grupos por semelhança de função ou de fragilidade.
 - As subetapas são: 4.1- Serviços Legados de Acesso Remoto e Shells Diretos; 4.2- Compartilhamento de Arquivos e Redes; 4.3- Serviços de Autenticação Padrão; 4.4- Bancos de Dados Expostos na Rede; 4.5- Aplicação Web e Middleware; 4.6- Serviços Auxiliares e Específicos.
 
**4.1- Serviços Legados de Acesso Remoto e Shells Diretos** <br>
 - Esta subetapa trata de analisar portas que tendem a conceder acesso direto ou que se baseiam em host sem criptografia.
 - Por se tratar de possíveis portas abertas para serviços com acesso direto e/ou legados, as portas aqui tratadas são: 23, 512, 513, 514, 1524.
 
 - <u>Comando</u>: **sudo nmap -sS -sV -sC -n -p 23,512,513,514,1524 <IP>**
 - <u>Print</u>: [Serviços Legados e Shells Diretos](images/servicos-legados-e-shells-diretos.png) 
 - <u>Explicação</u>: o comando `sudo nmap -sS -sV -sC -n -p <portas> <IP>`varreu e aplicou scripts padrão de enumeração, através da flag -sC, além de retornar informações já citadas anteriormente, através das flags `sS`e `-sV`. As portas discriminadas após a flag `-p` são conhecidas por rodar serviços legados de acesso remoto que expõem fragilidades como: tráfego de credenciais sem criptografia, autenticação baseada apenas em confiança de host, vulnerabilidade a ataques de brute force e exposição direta de shell administrativo sem autenticação.

**4.2- Compartilhamento de Arquivos e Redes** <br>
 - Nesta subetapa, serão enumerados os serviços de compartilhamento de arquivos e chamadas remotas (como NFS e Samba) nas portas já identificadas. O objetivo é verificar pastas da rede expostas sem autenticação, além de listas de usuários do S.O.
 
 - <u>Comando</u>: **sudo nmap -sS -sV -n -p 111,139,445,2049 --script="smb-enum-shares,smb-enum-users,nfs-showmount,rpcinfo" <IP>**
 - <u>Print</u>: [Compartilhamento de Arquivos e Redes 1](images/compartilhamento-de-arquivos-e-redes-1.png) / [Compartilhamento de Arquivos e Redes 2](images/compartilhamento-de-arquivos-e-redes-2.png) 
 - <u>Explicação</u>: cada um dos cripts usados (`--script=SCRIPTS`) interage com serviços rodando em portas específicas (`-p <PORTS>`).
    * Com o script `rpcinfo`, consulta-se o serviço `rpcbind` na porta 11 para descobrir em quais portas estão rodando os serviços RPC.
    * Após a descoberta dessas portas, o script `nfs-showmount` simula o comando `showmount -e` do Linux, objetivando o retorno da tabela do arquivo `/etc/exports`. No caso do Metasploitable2, a principal vulnerabilidade encontrada foi a exportação total do diretório raiz (`/`) para qualquer endereço IP (`*`).
    * Com o script `smb-enum-shares`, visamos listar todas as pastas compartilhadas na rede via SMB/Samba e verificar as permissões de leitura e escrita (`READ/WRITE`) para usuários anônimos.
    * Por fim, com o script `smb-enum-users`, busca-se extrair a lista de contas reais cadastradas no sistema operacional alvo.

**4.3- Serviços de Autenticação Padrão** <br>
 - Etapa dedicada à enumeração de serviços de autenticação padrão disponíveis no IP alvo.
 
 - <u>Comando</u>: **sudo nmap -sS -sV -n -p 21,22,2121,5900 --script="ftp-anon,ssh-auth-methods,vnc-info" <IP>**
 - <u>Print</u>: [Serviços de Autenticação Padrão](images/servicos-de-autenticacao-padrao.png)
 - <u>Explicação</u>: portas dedicadas à autenticação podem trazer vulnerabilidades se não forem bem configuradas. Uma vez identificadas as portas em etapas anteriores, foram usados scripts para a etapa de enumeração. Os scripts são:
    * `ftp-anon`: testa o servidor `FTP`, que, por padrão, roda na porta `21` e, alternativamente, na porta `2121`, para conexões com conta pública padrão anônima e endereço de e-mail genérico. Se o servidor responder com sucesso, o script confirma o acesso anônimo e tenta listar os arquivos visíveis na pasta raiz.
    * `ssh-auth-methods`: tenta identificar, na porta `22`, onde roda `SSH` por padrão, os mecanismos de login aceitos. O script envia uma requisição de autenticação com um método `none` para um usuário de teste e o servidor retorna com uma mensagem de falha, listando os métodos suportados (`publickey`, `password`, `keyboard-interactive`).
    * `vnc-info`: inspeciona a porta `5900`, responsável por rodar o serviço `VNC` (baseado no protocolo `RFB`), permitindo descobrir se o VNC está aberto sem senha ou se usa autenticação simples por senha.
    
**4.4- Bancos de Dados Expostos na Rede** <br>
 - Etapa dedicada à enumeração de bancos dedados expostos na rede.
 
 - <u>Comando</u>: **sudo nmap -sS -sV -n -p 3306,5432 --script="mysql-empty-password,mysql-info,pgsql-brute" --script-args="unpwdb.timelimit=10s" <IP>**
 - <u>Print</u>: [Bancos de Dados Expostos na Rede ](images/bancos-de-dados-expostos-na-rede.png)
 - <u>Explicação</u>: quando Bancos de Dados não estão configurados corretamente, eles ficam expostos em portas como `3306`, para o MySQL, e `5432`, para o PostgreSQL. 
    * Uma vez confirmada a exposição, podemos tentar a conexão usando o script `mysql-info`, na porta `3306`, a fim de conseguir informações como: versão, protocolo, se o servidor exige e/ou suporta conexão SSL/TLS etc.
    * Com o script `mysql-empty-password`, verifica-se a possibilidade de conexão remota sem senha via usuário root ou usuário anônimo.
    * No caso do MySQL, a principal vulnerabilidade foi a conta root ter senha vazia, ou seja, não ter senha, tornando o acesso administrativo irrestrito a todos os bancos de dados.
    
    * A flag `--script-args="unpwdb.timelimit=10s"` limita a 10s o tempo máximo que um script de força bruta leve para testar as combinações de usuário e senha. No caso PostgreSQL, o script usado para testar combinações básicas de usuário e senha é o `pgsql-brute`. O principal resultado dessa etapa foi a descoberta da versão legada do banco de dados.
    
**4.5- Aplicação Web e Middleware** <br>
 - Etapa dedicada à enumeração de serviços web e de middleware como HTTP, na porta`80`, e Tomcat, na porta `8009`.
 
 - <u>Comando</u>: **sudo nmap -sS -sV -n -p 80,8009 --script="http-enum,http-title,http-methods,ajp-methods" <IP>**
 - <u>Print</u>: [Aplicação Web e Middleware](images/aplicacao-web-e-middleware.png)
 - <u>Explicação</u>: os scripts usados significam:
    * `http-title` é usado para capturar o título da página;
    * `http-methods` verifica quais verbos HTTP são aceitos pelo servidor;
    * `http-enum` realiza requisições baseadas em dicionário de caminhos conhecidos a fim de descobrir pastas, arquivos de configuração e aplicações instaladas.
    * `ajp-methods` verifica como o servidor de aplicação `Java` responde a requisições de métodos.
    
    * Na enumeração desta etapa, as principais vulnerabilidades encontradas foram a exposição de arquivos de diagnóstico (`/phpinfo.php`), interface administrativa `/phpMyAdmin/`, listagem de diretórios habilitada (`/doc/`, `/icons/`), versão exposta nos cabeçalhos (`ServerTokens`) e a porta `8009` acessível pela rede.
 
**4.6- Serviços Auxiliares e Específicos** <br>
 - Etapa dedicada à enumeração de serviços auxiliares restantes para coletar versões exatas, nomes de host internos e regras básicas de acesso..
 
 - <u>Comando</u>: **sudo nmap -sS -sV -n -p 25,53,1099,3639,6000,6667,6697 --script="smtp-enum-users,x11-access,irc-info" <IP>**
 - <u>Print</u>: [Serviços Auxiliares e Específicos](images/servicos-auxiliares-e-especificos.png)
 - <u>Explicação</u>: nesta subetapa, os scripts usados foram:
    * `smtp-enum-users` foi usado contra a porta `25`, consultando o servidor de e-mail para identificar usuários válidos do sistema.
    * `x11-access` verifica o servidor gráfico X11, na porta `6000`, com intuito de descobrir se é possível conexões remotas sem controle de acesso.
    * `irc-info` coleta nome do servidor, versão do daemon e usuários conectados no servidor de chat IRC. As portas enumeradas foram `6667` e `6697`.
    * Nas demais portas, a flag `-sV` foi suficiente para retornar informações do DNS, do registro Java RMI e do compilador distribuído `distccd v1`.
    
    * No uso contra o Metasploitable2, o script `smtp-enum-users` não conseguiu listar usuários, devido à configuração do servidor, que conseguiu bloquear a enumeração.
    * Em suma, o principal resultado foi a identificação das versões `Postfix smtpd`, bloqueando enumeração de usuários via `RCPT`, `ISC BIND 9.4.2`, `GNU Classpath grmiregistry` (`Java RMI` exposto), `X11` com acesso negado e `UnrealIRCd 3.2.8.1`. Este último revelou hostnames internos do servidor.

### Breve Análise
 - Até a subetapa 4.6, foram mapeadas exposições de configuração (como NFS aberto para qualquer IP, compartilhamento SMB anônimo e MySQL com senha em branco) e identificadas versões exatas dos serviços ativos.
 - Na próxima etapa, `Verificação de vulnerabilidades Conhecidas`, as versões serão submetidas a testes de assinaturas de vulnerabilidades conhecidas.

**5- Verificação de Vulnerabilidades Conhecidas** <br>
 - Etapa com a finalidade de testar assinaturas de vulnerabilidades das versões identificadas nas etapas anteriores.
 
 - <u>Comando</u>: **sudo nmap -sS -sV -n -p 21,80,139,445,3632,6667,8009 --script="vuln" <IP>**
 - <u>Print</u>: [Verificação de Vulnerabilidades Conhecidas](images/verificacao-de-vulnerabilidades-conhecidas.png)
 (Apenas foi colocado um print como amostra do uso do comando - focando no ambiente de aprendizagem, a que se destina esse trabalho -, devido à extensão do resultado obtido pelo comando nmap.)
 
 - <u>Explicação</u>: `vuln` engloba uma categoria do `Nmap Scripting Engine (NSE)`, isso significa que, ao usá-lo em conjunto a flag `-sV`, o `Nmap`seleciona e executa automaticamente todos os scripts individuais de vulnerabilidade compatíveis com cada serviço identificado (`ftp-vsftpd-backdoor` na porta 21, `distcc-cve2004-2687` na porta 3632 e `irc-unrealircd-backdoor` na porta 6667).
     * Na porta `21 (vsftpd 2.3.4)`, retorna uma vulnerabilidade (`CVE-2011-2523`). O script `ftp-vsftpd-backdoor` confirmou a presença de um backdoor no binário do servidor FTP. Ao enviar uma sequência específica no nome de usuário (`:)`), o serviço abre um shell administrativo remoto (`uid=0(root)`), comprometendo integralmente o sistema sem necessidade de credenciais.
     * Na porta `3632 (distccd v1)`, é encontrada a vulnerabilidade `CVE-2004-2687`. O script `distcc-cve2004-2687` comprovou que o serviço de compilação distribuída está exposto na rede sem autenticação ou restrição de IP, permitindo a execução arbitrária de comandos remotos sob o contexto do usuário daemon (`uid=1`).
     * Na porta `6667 (UnrealIRCd 3.2.8.1)`, foi encontrado Trojan/Backdoor (`CVE-2010-2075`). O script `irc-unrealircd-backdoor` detectou a assinatura da versão adulterada (trojaned version) do daemon IRC, que executa comandos arbitrários enviados pela rede.
     * Na porta `80 (Apache httpd 2.2.8)`, a vulnerabilidade é a negação de serviços e configurações inseguras. 
       - `http-slowloris-check (CVE-2007-6750)` indica suscetibilidade provável (LIKELY VULNERABLE) a ataques de negação de serviço por exaustão de conexões HTTP parciais.
       - `http-trace` retorna que o método TRACE está habilitado, o que facilita ataques de Cross-Site Tracing (XST) para captura de cabeçalhos sensíveis.
     * Os scripts padrão do Nmap `(ms10-054, ms10-061)` testam falhas específicas do Windows Server. A vulnerabilidade crítica do `Samba 3.0.20-Debian (CVE-2007-2447 — execução remota via Username Map Script)` não possui checagem não-intrusiva ativa nesse conjunto padrão, sendo identificada justamente pela correlação exata de versão realizada na Etapa 4.2. 

### Fragilidades e Soluções
A partir da conclusão das etapas de descoberta, enumeração (Etapa 4) e verificação de falhas conhecidas (Etapa 5), observou-se que as vulnerabilidades são compostas tanto por falhas de configuração e exposição de serviços quanto por softwares legados contendo vulnerabilidades críticas. A tabela abaixo sintetiza as fragilidades identificadas por nível de risco e as respectivas ações corretivas:
<br>

| Criticidade | Porta / Serviço | Fragilidade Identificada | Solução / Mitigação Recomendada |
| :--- | :--- | :--- | :--- |
| **Crítica** | `21/tcp` (`vsftpd 2.3.4`) | Presença de *backdoor* remoto com privilégio `root` (**CVE-2011-2523**) e acesso anônimo (`ftp-anon`) habilitado em protocolo sem criptografia. | Substituir imediatamente por versão oficial atualizada, desabilitar o acesso anônimo (`anonymous_enable=NO`) e migrar transferências de arquivos para **SFTP**. |
| **Crítica** | `1524/tcp` (`ingreslock`) e `23/512/513/514` | Exposição direta de shell administrativo sem autenticação (`1524`) e serviços legados de acesso remoto em texto claro (`Telnet`, `rlogin`, `rsh`, `rexec`). | Desativar e remover completamente todos os serviços legados (`inetd`/`xinetd`), encerrar o processo da porta `1524` e utilizar exclusivamente **SSH** para administração remota. |
| **Crítica** | `111/2049` (`NFS`) | Exportação irrestrita de todo o diretório raiz (`/`) para qualquer endereço IP da rede (`*`). | Restringir o arquivo `/etc/exports` apenas a subdiretórios estritamente necessários, limitar o acesso a endereços IP específicos e ativar a diretiva `root_squash`. |
| **Crítica** | `3632/tcp` (`distccd v1`) | Execução arbitrária de comandos remotos sem autenticação no serviço de compilação distribuída (**CVE-2004-2687**). | Desativar o serviço `distccd` caso não seja indispensável; se necessário, restringir sua escuta a interfaces internas e aplicar listas de controle de acesso (`--allow`). |
| **Crítica** | `6667/6697` (`UnrealIRCd 3.2.8.1`) | Binário adulterado (*trojaned version*) contendo *backdoor* para execução remota de comandos (**CVE-2010-2075**). | Desativar o serviço IRC caso não faça parte do escopo operacional do servidor ou reinstalar a partir de fonte íntegra e atualizada com verificação de hash. |
| **Crítica** | `3306/tcp` (`MySQL 5.0.51a`) | Conta administrativa `root` acessível remotamente pela rede com **senha em branco** e sem exigência de SSL/TLS. | Vincular o banco apenas à interface local (`bind-address = 127.0.0.1`), definir senha forte para o usuário `root`, remover contas anônimas e exigir conexões criptografadas. |
| **Alta** | `139/445` (`Samba 3.0.20-Debian`) | Compartilhamentos expostos com permissão de leitura/escrita anônima, enumeração de usuários habilitada e versão vulnerável a execução remota (**CVE-2007-2447**). | Atualizar o Samba para versão suportada, bloquear sessões anônimas (`restrict anonymous = 2`), exigir autenticação nos compartilhamentos e filtrar portas SMB no firewall. |
| **Alta** | `8009/tcp` (`Apache JServ / AJP13`) | Conector binário AJP exposto diretamente na rede externa sem autenticação nativa. | Restringir o conector AJP apenas ao endereço local (`127.0.0.1`), bloquear a porta `8009` no firewall externo e configurar autenticação por segredo (`secret`) com o proxy reverso. |
| **Média** | `80/tcp` (`Apache 2.2.8`) | Exposição de `/phpinfo.php` e `/phpMyAdmin/`, listagem de diretórios (`/doc/`, `/icons/`), método `TRACE` ativo (risco de XST) e suscetibilidade a *Slowloris* (**CVE-2007-6750**). | Atualizar o servidor web, remover arquivos de diagnóstico (`phpinfo.php`), restringir `/phpMyAdmin/` por IP/VPN, desabilitar listagem (`Options -Indexes`), desativar `TraceEnable Off` e configurar *timeouts* de requisição. |
| **Média** | `22/tcp` (`OpenSSH 4.7p1`) e `5900/tcp` (`VNC 3.3`) | SSH permitindo autenticação por senha e serviço VNC/RFB exposto na rede sem criptografia nativa. | Desativar `PasswordAuthentication` no SSH (permitindo apenas chaves assimétricas `publickey`), atualizar o OpenSSH e encapsular o tráfego VNC exclusivamente dentro de túnel SSH ou VPN. |
| **Baixa** | `53/tcp` (`BIND 9.4.2`), `5432/tcp` (`PostgreSQL 8.3`) e `1099/tcp` (`Java RMI`) | Softwares desatualizados e serviço de registro Java RMI acessível externamente. | Atualizar os serviços para versões suportadas, vincular o PostgreSQL a `127.0.0.1` e desativar ou isolar o `grmiregistry` (`1099`) da rede externa. |

## Medusa x Patator
 * Apesar de ambos terem a capacidade de realizar auditorias automatizadas de credenciais em serviços de rede, o **Patator** permite personalizar a variação de parâmetros e filtrar respostas por código `HTTP`, tamanho da resposta e palavras-chave no retorno. Com essa ferramenta, para alternar entre `brute force` e `password spraying`, basta alterar a ordem dos parâmetros.<br>
 Ainda sobre o **Patator**, cabe dizer que foi escrito em Python, com arquitetura modular e flexível, embora apresente maior consumo de recursos e menor velocidade de execução bruta em comparação ao **Medusa**.
 * O **Medusa** suporta, assim como o **Patator**, tanto `brute force` quanto `password spraying`, além de ser uma ferramenta clássica para testes automatizados de credenciais contra serviços ativos na rede. Sua principal característica é o alto paralelismo baseado em *threads* por meio de módulos compilados em C, o que reduz a sobrecarga de processamento e o torna mais rápido.
 * Baseado na diferença entre eles, as portas foram separadas para atendender às características de cada um das ferramentas (Medusa e Patator).

### Medusa
 * Para as portas conhecidas por expor serviços de autenticação mais clássicos, como SSH, Telnet, FTP e SMB/Samba, foi escolhido o **Medusa**, devido ao seu desempenho. 
 
 * **Comando Geral**:
 - <u>Comando</u>: **sudo medusa -h <IP> -U <users-wordlist.txt> -P <password-wordlist.txt> -M <mod> -t 4**
 - <u>Explicação</u>: as flags usadas nessa etapa foram:
    * `-h`: para declaração de IP ou hostnames alvos.
    * `-U`: para uso de wordlist referente ao campo `usernames`.
    * `-P`: para uso de wordlist referente ao campo `password`.
    * `-M`: declaração do módulo a ser executado.
    * `-t`: indica o número de logins a serem testas simultaneamente.
    * Ao encontrar o username e a password corretos, Medusa retorna a mensagem `ACCOUNT FOUND`, com as informações contidas em `User`e em `Password`.

 * **Porta 21 - FTP**: 
 - <u>Comando</u>: **sudo medusa -h 192.168.100.170 -n 21 -U ~/custom-wordlists/users-wordlist.txt -P ~/custom-wordlists/password-wordlist.txt -M ftp -t 4**
 - <u>Print</u>: [Medusa FTP](images/medusa-ftp-sucesso.png)
 - <u>Explicação<u/>: foi usado o módulo `ftp` nesta seção.
    
 * **Porta 22 - SSH**: 
 - <u>Comando</u>: **sudo medusa -h 192.168.100.170 -U ~/custom-wordlists/users-wordlist.txt -P ~/custom-wordlists/password-wordlist.txt -M ssh -t 4**
 - <u>Print</u>: [Medusa - Wordlist Externa](images/medusa-wordlist-externa.png) / [Medusa - Custom Wordlist](images/medusa-wordlist-custom.png)
 - <u>Explicação</u>: as flags usadas nessa etapa foram:
    * `-M`: declaração do módulo de `ssh` selecionado.
 
 * **Porta 23 - Telnet**: 
 - <u>Comando</u>: **sudo medusa -h 192.168.100.170 -n 23 -U ~/custom-wordlists/users-wordlist.txt -P ~/custom-wordlists/password-wordlist.txt -M telnet -t 4**
 - <u>Print</u>: [Medusa - Erro](images/erro-medusa-telnet.png) / [Hydra - Erro 1](images/hydra-telnet-erro-1.png)
 - <u>Explicação</u>: ao usar Medusa para brute force na porta `23 - Telnet`, uma mensagem de erro foi identificada (`ERROR: [telnet.mod] Failed to identify logon prompt.`). O módulo `telnet.mod` foi incapaz de identificar o prompt de login, logo não foi possível testar username e password no campo correto. Inclusive, ao usar **Hydra** contra a porta 23, por padrão é enviado um Warning (`[WARNING] telnet is by its nature unreliable to analyze, if possible better choose FTP, SSH, etc.`).
    * Com **Medusa**, a explicação encontrada foi que o banner e a arte ASCII costumam quebrar o seu funcionamento. Por ser uma ferramenta de `brute force`, ela depende de leitura previsível de prompts e respostas de rede para automatizar tentativas de login, retornando erros caso um texto inesperado seja encontrado antes ou durante a autenticação.
    * Foi tentado o uso da ferramenta **Hydra**, mas o Metasploitable2 reproduz um ambiente legado e um servidor `Telnet` tão antigo que reproduz a realidade de um serviço frágil sob concorrência ([Erro](images/hydra-telnet-erro-1.png)). <br>
    Foi tentado baixar o paralelismo, mas mesmo assim o sistema não aguentou. [Erro com Paralelismo Baixo](images/hydra-paralelismo-baixo.png)
    * A mesma tentativa foi feita com **Ncrack** (`sudo ncrack -U ~/custom-wordlists/users-wordlist.txt -P ~/custom-wordlists/password-wordlist.txt -p 23 192.168.100.170 -T1 -d3`) e o retorno foi `nscok READ timeout!`, comprovando que ferramentas de brute force baseadas em reconhecimento de padrão de texto não são as para este caso.
    
    * Como solução, a ferramenta encontrada capaz de lidar com variações de banners e unir as etapas de brute force com o imediato acesso ao serviço testado foi a Metasploit. Apesar de seu funcionamento ser mais verboso (seu uso se assemelha aos banco de dados acessados via terminal) que Nmap, Medusa e demais ferramentas testadas anteriormente, o Metasploit conseguiu realizar o brute force contra a porta 23.
    * O módulo usado (`scanner/telnet/telnet_login`) já vem com uma porta padrão configurada, que é justamente a 23, onde serviços Telnet costumavam rodar.
    * Alguns prints do uso do Metasploit e explicação dos comandos:
      
      - [Acesso](images/metasploit-acesso.png) / [Código Completo](images/metasploit-execucao.png)
      
      - **msfconsole**: iniciar o Metasploit. 
      - **use auxiliary/scanner/telnet/telnet_login** é utilizado o **use** com o nome do módulo escolhido.
      - **set RHOSTS <IP>**: uma vez escolhido o módulo, é necessário especificar o IP. Para isso, usa-se o comando `set` com `RHOSTS` (Remote Hosts) e o IP alvo.
      - **set USER_FILE <Arquivo>/ set PASS_FILE <Arquivo>**: ainda seguindo a lógica o uso de `set` para definir configurações, dessa vez são definidas as wordlists com usuários (`set USER_FILE`) e senhas (`set PASS_FILE`).
      - **run**: uma vez que todas as configurações estejam feitas, basta usar o comando run para que o Metasploit execute as ações.
      
 * **Portas 139 e 445 - SMB/Samba**: 
 - <u>Comando 1</u>: **smbclient -L //192.168.100.170/ -N**
 - <u>Comando 2</u>: **enum4linux -a 192.168.100.170**
 - <u>Comando 3</u>: **sudo medusa -h 192.168.100.170 -n 23 -U ~/custom-wordlists/users-wordlist.txt -P ~/custom-wordlists/password-wordlist.txt -M smbnt -t 4**
 - <u>Print</u>: [Smbclient](images/smb-smbclient-resultado.png) / [Enum4linux 1](images/smb-enum4linux-1.png) / [Enum4linux 1](images/smb-enum4linux-2.png) / [Enum4linux 3](images/smb-enum4linux-3.png) / [Enum4linux 4](images/smb-enum4linux-4.png) / [Enum4linux 5](images/smb-enum4linux-5.png) / [Medusa SMB - Null Session](images/smb-medusa-null-session.png) / [Medusa SMB - Wordlists 1](images/smb-medusa-wordlists-1.png) / [Medusa SMB - Wordlists 2](images/smb-medusa-wordlists-2.png) / [Medusa SMB - Wordlists 3](images/smb-medusa-wordlists-3.png)
 - <u>Explicação</u>: 
    * No **Comando 1**, as flags significam: `-L` lista os recursos compartilhados disponíveis no servidor; `-N` é para tentar uma conexão sem senha, a fim de testar a vulnerabilidade `null session`.
    * O **Comando 2** usa apenas a flag `-a`, que roda todos os testes de enumeração disponíveis de uma vez.
    * O **Comando 3** foi usado para descobrir usuário e senha.
    
    * Ao rodar `enum4linux`, foi possível extrair informações como nomes de usuários, o que permitiu a criação de uma wordlist mais precisa para usar com Medusa. <br>
    No campo password ([Enum4linux 5](images/smb-enum4linux-5.png)), ao pressionar Enter, foi possível o acesso a informações como **políticas de senha** (o sistema aceita qualquer senha, inclusive vazia, e não existe limite de tentativas erradas) e identificação de RID (identificador de contas).
    
    * Foram testadas duas realidades no Medusa: a primeira com usuário e senha vazios e, a segunda, com wordlists. <br>
      Com campos de login vazios (null session), foi possível a autenticação, mas não o acesso a recursos administrativos (`ADMIN$`). ([Medusa - Null Session](images/smb-medusa-null-session.png)). <br>
      Ao testar com wordlists, foi possível tanto a autenticação quanto o acesso a recursos com acesso administrativo pela conta `ADMIN$` (**ADMIN$ - Access Allowed**) [Medusa SMB - Wordlists 3](images/smb-medusa-wordlists-1.png). Nenhuma outra conta do sistema, incluindo root, postgres e mysql, foi comprometida com as senhas testadas.
      
### Patator
 * Para lidar com serviços (MySQL, PostgreSQL e VNC) que exigem mais controle sobre parâmetros de conexão e handshake, foi escolhido o **Patator**.
 * As portas analisadas foram `3306 (MySQL)`, `PostgreSQL (5432)` e `VNC (5900)`.
 * Houve dificuldades para usar o Patator, haja vista que para lidar com um ambiente legado (Metasploitable2), era necessário usar versão mais antiga do Python. Na versão recente (`3.14`), estes [erros](images/patator-erro.png) ocorriam.
 * Para contornar os erros, foi necessário instalar a versão 13 do Python, através do `pyenv`, para que fosse possível usar a ferramenta. 

 * **Comando Geral**:
 - <u>Comando</u>: **sudo patator <MOD> host=<IP> port=<PORT> user=FILE0 password=FILE1 0=<users-wordlist.txt> 1=<password-wordlist.txt>**
 - <u>Explicação</u>: as flags usadas nessa etapa foram:
    * `<MOD>` é a declaração do módulo usado.
    * `host` recebe o endereço do IP.
    * `port` se refere à porta analisada.
    * `user` e `password` recebem, respectivamente, a lista ou declaração única de usuário e de senha.
    * `FILEn` termo usado para reconhecer a declaração de lista posicionalmente. Este termo será substituído pelo valor declarado, ao final, em `0`, `1`, `2` etc.

 * **Porta 3306 - MySQL**: 
 - <u>Comando 1</u>: **patator mysql_login host=192.168.100.170 port=3306 user=root password=''**
 - <u>Comando 2</u> **patator mysql_login host=192.168.100.170 port=3306 user=FILE0 password=FILE1 0=real-users.txt 1=password-wordlist.txt -x ignore:code=1**
 - <u>Print</u>: [Patator MySQL - Senha Vazia](images/patator-mysql-senha-vazia.png)
 - <u>Explicação<u/>: **-x ignore:code=1** serve para ocultar da saída do terminal todas as tentativas de login que falharam.
    * Foram feitos dois testes contra a porta 3306 para identificar sua vulnerabilidade: um teste com campo vazio de senha e usuário root e um teste com wordlists sem campos vazios. O primeiro teste confirmou a possibilidade de conexão com o MySQL, via usuário root, com password vazia.

 * **Porta 5432 - PostgreSQL**: 
 - <u>Comando 1</u> **patator pgsql_login host=192.168.100.170 port=5432 user=postgres password=' ' -x ignore:code=1**
 - <u>Comando 2</u>: **patator pgsql_login host=192.168.100.170 port=5432 user=postgres password=' '**
 - <u>Comando 3</u>: **psql -h 192.168.100.170 -U postgres**
 - <u>Print</u>: [Patator Postgre - Senha Vazia](images/patator-postgre-senha-vazia.png) / [Patator - Senha Encontrada](images/patator-postgres-senha-encontrada.png)
 - <u>Explicação<u/>: as primeiras tentativas de conexão foram com a ausência de senha e espaço vazio. 
    * No primeiro comando, não foi possível identificar o retorno, pois a flag **-x ignore:code=1** afetada o ocultava retornado. Ao removê-la (no segundo uso), foi possível entender que o PostgreSQL tentava efetuar o login mesmo sendo um espaço vazio fornecido como senha. 
    * O terceiro código foi para comprovar que o PostgreSQL, mesmo em aplicações legadas, por padrão, não aceita senha vazia. Apesar de ser uma questão óbvia atualmente, em aplicações legadas era possível o acesso sem senha, vide MySQL.
    * Antes de testar a wordlist, foi testada a repetição **postgres** em `user` e em `password`, o que retornou `Ok`pelo Patator. [Patator - Senha Encontrada](images/patator-postgres-senha-encontrada.png)
    
    * Em suma, a proteção está apenas em nível de software, mas a política de senha é fraca.
    
 * **Porta 5900 - VNC / Protocolo RFB**: 
 - <u>Comando</u>: **patator vnc_login host=192.168.100.170 port=5900 password=FILE0 0=~/custom-wordlists/password-wordlist.txt**
 - <u>Print</u>: [Patator - Senha](images/patator-vnc-senha.png)
 - <u>Explicação<u/>: o protocolo usado pelo `VNC` (`RFB`) é conhecido por não usar o conceito de usuário, o que tornou mais rápido o teste.
    * Foi testada a mesma wordlist usada nos demais testes, em que foi identificada a senha `password` como a correta. Sendo assim, a fragilidade desse serviço reside na política fraca de senha.
    
## Arquivos Adicionais e Links Úteis
 - https://github.com/danielmiessler/SecLists / sudo apt update && sudo apt install seclists
 
