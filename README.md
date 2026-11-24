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
5- Verificação de vulnerabilidades Conhecidas

### Medusa
## Arquivos Adicionais
