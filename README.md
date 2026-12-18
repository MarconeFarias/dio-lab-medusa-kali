# dio-lab-medusa-kali
Laboratório prático da DIO com Kali Linux, Metasploitable 2 e medidas de mitigação

# Laboratório Prático DIO | Testes de Autenticação e Mitigação em Ambiente Controlado

> ⚠️ **Aviso Ético:** Todos os testes documentados neste repositório foram realizados exclusivamente em ambiente virtual isolado (rede *Host-Only*), com fins 100% educacionais.

## 1. Objetivo
Teste de projeto prático utilizando Kali Linux e a ferramenta Medusa em um ambiente vulnerável como exemplo o Metasploitable 2. 
Além de exercitar medidas de prevenção e simulações de ataques de força bruta.

## 2. Configuração do Ambiente
- **Virtualizador:** Oracle VirtualBox
- **Máquina de testes:** Kali Linux
- **Ambiente vulnerável:** Metasploitable 2 (IP `192.168.56.101`)
- **Rede:** Placa exclusiva de hospedeiro (*Host-Only*)

![Configuração de rede no Metasploitable 2](images/ifconfig.png)

## 3. Reconhecimento de Serviços (Nmap)
Para identificar os serviços ativos no ambiente de laboratório, executei o mapeamento de portas e versões:

```bash
nmap -sV 192.168.56.101
```

Entre os serviços encontrados, destaque para:
- Porta `21/tcp` (FTP)
- Porta `80/tcp` (HTTP)
- Portas `139/tcp` e `445/tcp` (SMB)

![Resultado do reconhecimento com Nmap](images/nmap.png)

## 4. Teste Prático no Serviço FTP
Criei uma pasta de trabalho no Kali Linux e duas listas simples (`usuarios.txt` e `senhas.txt`) com poucos itens de teste para validar o comportamento da autenticação no serviço FTP do laboratório.

**Comando utilizado:**
```bash
medusa  -h 192.168.56.101 -U usuarios.txt  -P senhas.txt -M ftp
```

**Resultado observado:**
Foram feitas tentativas de associação das senhas e usuários para que a medusa fizesse uma varredura e tentativas de acessos com essas senhas e usuarios criados na qual a 5ª tentativa (msfadmin / msfadmin) foi identificada como ACCOUNT FOUND ... [SUCCESS]!

![Resultado do teste no serviço FTP](images/teste-ftp.png)

## 5. Medidas de Prevenção e Mitigação
Com base no experimento, as principais recomendações para proteger servidores reais contra ataques de força bruta são:

- **Senhas fortes e longas:** Utilizar senhas com 12 ou mais caracteres, misturando letras maiúsculas e minúsculas, números e símbolos, o que aumenta drasticamente o número de combinações possíveis e torna inviável para o atacante descobri-las por tentativa e erro em um tempo útil.
- **Não reutilizar senhas:** Se um atacante descobrir a senha de um serviço antigo ou menos protegido, ele não conseguirá usá-la para invadir o servidor FTP (ou outros sistemas), evitando que um único vazamento comprometa várias contas.
- **Autenticação em dois fatores (2FA / MFA):** Mesmo que a senha acabe sendo descoberta em um ataque de força bruta, o invasor não conseguirá entrar sem o segundo fator de verificação (como um código temporário no celular ou chave física).
- **Limite de tentativas / bloqueio automático (ex.: Fail2Ban):** Impede o ataque porque detecta várias falhas de login seguidas em pouco tempo e bloqueia automaticamente o endereço IP de origem, travando o teste massivo de senhas.
- **Remover credenciais padrão e usar protocolos seguros:** Desativar ou trocar usuários e senhas padrão (como admin/admin), substituir o FTP tradicional — que trafega dados e senhas em texto puro — por alternativas criptografadas como SFTP ou FTPS, e manter fechadas todas as portas de rede que não estiverem sendo usadas.

## 6. Aprendizados
Nesse laboratório, aprendi na prática como montar um ambiente isolado no VirtualBox (rede Host-Only) e usar o terminal do Linux com ferramentas como o Nmap e o Medusa para mapear serviços e testar senhas. Deu para ver bem como usuários e senhas fracas ou padrão facilitam um ataque de força bruta. O principal aprendizado foi entender que não basta só saber testar, mas sim proteger o sistema usando senhas fortes, bloqueando tentativas seguidas (como com o Fail2Ban) e trocando o FTP por protocolos mais seguros como SFTP ou FTPS.
