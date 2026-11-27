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

1- Descoberta de Host
 
 - Comando: `sudo nmap -sn -n <IP>`
 - Print: [Descoberta de Host](images/descoberta-de-host.png)
 - Explicação: a flag `-sn` é usada para que o `nmap` verifique se o servidor está ativo, retornando a mensagem "Host is up" em caso positivo.
A flag `-n` é usada para impedir a resolução de DNS.

2- Descoberta de Portas Abertas e Inferência de Firewall

 - Comando: `sudo nmap -vv -sS --reason <IP>`
 - Print: [Portas Abertas 1](images/identificando-portas-abertas-1.png) / [Portas Abertas 2](images/identificando-portas-abertas-2.png) 
 - Explicação: a flag `-vv` é usado para verbosidade, ou seja, gerar um nível maior de informação em tempo real; a flag `--reason` adiciona a coluna `REASON`, que traz as razões pelas quais o `nmap` classificou a porta de uma determinada maneira; quanto à flag `-sS`, ela verifica se há alguma porta aberta no IP alvo, informando se há algum firewall filtrando as portas. 
 
3- Identificação de Serviços e Versões

 - Comando 1: `sudo nmap -0 <IP>`
 - Comando 2: `sudo nmap -sV -sC <IP>`
 - Comando 3: `sudo nmap -A <IP>`
 - Print: [Identificação de SO](images/identificacao-do-SO-alvo.png) / [Identificação de Serviços 1](images/identificacao-servicos-1.png) / [Identificação de Serviços 2](images/identificacao-servicos-2.png) / [Identificação de Serviços 3](images/identificacao-servicos-3.png)
 - Explicação: a flag `-O` é usada para identificar o Sistema Operacional do IP alvo. Quanto à flag `-sV`, ela é usada para para identificar programa - e sua versão - rodado na porta; a flag `sC` é usada para executar scripts padrões afim de coletar dados de configuração do programa que roda nas portas; a flag `-A` funciona unindo as funções de `-sC`, `-sV` e `-O`.
 
4- Enumeração de Configuração e Autenticação
 - Após as etapas anteriores, que, dentre outras informações, retornaram as portas abertas, algumas dessas portas foram divididas em grupos por semelhança de função ou de fragilidade.
 - As subetapas são: 4.1 - Serviços Legados de Acesso Remoto e Shells Diretos; 4.2 - Compartilhamento de Arquivos e Redes; 4.3 - Serviços de Autenticação Padrão; 4.4 - Bancos de Dados Expostos na Rede; 4.5 - Aplicação Web e Middleware; 4.6 - Serviços Auxiliares e Específicos.
 
4.1- Serviços Legados de Acesso Remoto e Shells Diretos
 - Esta subetapa trata de analisar portas que tendem a conceder acesso direto ou que se baseiam em host sem criptografia.
 - Por se tratar de possíveis portas abertas para serviços com acesso direto e/ou legados, as portas aqui tratadas são: 23, 512, 513, 514, 1524.
 
 - Comando: `sudo nmap -sS -sV -sC -n -p 23,512,513,514,1524 <IP>`
 - Print: [Serviços Legados e Shells Diretos](images/servicos-legados-e-shells-diretos.png) 
 - Explicação: o comando `sudo nmap -sS -sV -sC -n -p <portas> <IP>`varreu e aplicou scripts padrão de enumeração, através da flag -sC, além de retornar informações já citadas anteriormente, através das flags `sS`e `-sV`. As portas discriminadas após a flag `-p` são conhecidas por rodar serviços legados de acesso remoto que expõem fragilidades como: tráfego de credenciais sem criptografia, autenticação baseada apenas em confiança de host, vulnerabilidade a ataques de brute force e exposição direta de shell administrativo sem autenticação.

4.2 - Compartilhamento de Arquivos e Redes 
 - Nesta subetapa, serão enumerados os serviços de compartilhamento de arquivos e chamadas remotas (como NFS e Samba) nas portas já identificadas. O objetivo é verificar pastas da rede expostas sem autenticação, além de listas de usuários do S.O.
 
 - Comando: `sudo nmap -sS -sV -n -p 111,139,445,2049 --script="smb-enum-shares,smb-enum-users,nfs-showmount,rpcinfo" <IP>`
 - Print: [Compartilhamento de Arquivos e Redes 1](images/compartilhamento-de-arquivos-e-redes-1.png) / [Compartilhamento de Arquivos e Redes 2](images/compartilhamento-de-arquivos-e-redes-2.png) 
 - Explicação: cada um dos cripts usados (`--script=SCRIPTS`) interage com serviços rodando em portas específicas (`-p <PORTS>`).
    * Com o script `rpcinfo`, consulta-se o serviço `rpcbind` na porta 11 para descobrir em quais portas estão rodando os serviços RPC.
    * Após a descoberta dessas portas, o script `nfs-showmount` simula o comando `showmount -e` do Linux, objetivando o retorno da tabela do arquivo `/etc/exports`. No caso do Metasploitable2, a principal vulnerabilidade encontrada foi a exportação total do diretório raiz (`/`) para qualquer endereço IP (`*`).
    * Com o script `smb-enum-user`, visamos listar todas as pastas compartilhadas na rede via SMB/Samba e verificar as permissões de leitura e escrita (`READ/WRITE`) para usuários anônimos.
    * Por fim, com o script `smb-enum-users`, busca-se extrair a lista de contas reais cadastradas no sistema operacional alvo.

4.3 - Serviços de Autenticação Padrão 
 - Etapa dedicada à inspeção de serviços de autenticação padrão disponíveis no IP alvo.
 
 - Comando: `sudo nmap -sS -sV -n -p 21,22,2121,5900 --script="ftp-anon,ssh-auth-methods,vnc-info" <IP>`
 - Print: [Serviços de Autenticação Padrão](images/servicos-de-autenticacao-padrao.png)
 - Explicação: portas dedicadas à autenticação podem trazer vulnerabilidades se não forem bem configuradas. Uma vez identificadas as portas em etapas anteriores, foram usados scripts para a etapa de enumeração. Os scripts são:
    * `ftp-anon`: testa o servidor `FTP`, que, por padrão, roda na porta `21` e, alternativamente, na porta `2121`, para conexões com conta pública padrão anônima e endereço de e-mail genérico. Se o servidor responder com sucesso, o script confirma o acesso anônimo e tenta listar os arquivos visíveis na pasta raiz.
    * `ssh-auth-methods`: tenta identificar, na porta `22`, onde roda `SSH` por padrão, os mecanismos de login aceitos. O script envia uma requisição de autenticação com um método `none` para um usuário de teste e o servidor retorna com uma mensagem de falha, listando os métodos suportados (`publickey`, `password`, `keyboard-interactive`).
    * `vnc-info`: inspeciona a porta `5900`, responsável por rodar o serviço `VNC` (baseado no protocolo `RFB`), permitindo descobrir se o VNC está aberto sem senha ou se usa autenticação simples por senha.
    
4.4 - Bancos de Dados Expostos na Rede 
 - Etapa dedicada à inspeção de serviços de autenticação padrão disponíveis no IP alvo.
 
 - Comando: `sudo nmap -sS -sV -n -p 3306,5432 --script="mysql-empty-password,mysql-info,pgsql-brute" --script-args="unpwdb.timelimit=10s" <IP>`
 - Print: [Bancos de Dados Expostos na Rede ](images/bancos-de-dados-expostos-na-rede.png)
 - Explicação: quando Bancos de Dados não estão configurados corretamente, eles ficam expostos em portas como `3306`, para o MySQL, e `5432`, para o PostgreSQL. 
    * Uma vez confirmada a exposição, podemos tentar a conexão usando o script `mysql-info`, na porta `3306`, afim de conseguir informações como: versão, protocolo, se o servidor exige e/ou suporta conexão SSL/TLS etc.
    * Com o script `mysql-empty-password`, verifica-se a possibilidade de conexão remota sem senha via usuário root ou usuário anônimo.
    * No caso do MySQL, a principal vulnerabilidade foi a conta root ter senha vazia, ou seja, não ter senha, tornando o acesso administrativo irrestrito a todos os bancos de dados.
    
    * A flag `--script-args="unpwdb.timelimit=10s"` limita a 10s o tempo máximo que um script de força bruta leve para testar as combinações de usuário e senha. No caso PostgreSQL, o script usado para testar combinações básicas de usuário e senha é o `pgsql-brute`. O principal resultado dessa etapa foi a descoberta da versão legada do banco de dados.
    
4.5 - Aplicação Web e Middleware 
4.6 - Serviços Auxiliares e Específicos
5- Verificação de vulnerabilidades Conhecidas

### Medusa
## Arquivos Adicionais
