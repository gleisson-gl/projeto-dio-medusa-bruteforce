# Simulando um Ataque de Brute Force com Medusa e Kali Linux

## Sobre o projeto

Este projeto foi desenvolvido como parte dos estudos de Cibersegurança da DIO.

O objetivo foi simular um ataque de força bruta (Brute Force) em um servidor FTP local, utilizando o Kali Linux e a ferramenta Medusa.

Todos os testes foram realizados em um ambiente local e controlado.

## Ambiente utilizado

- Sistema: Kali Linux NetHunter Rootless
- Dispositivo: Android
- Arquitetura: ARM64
- Ferramenta: Medusa 2.3
- Serviço testado: FTP
- Endereço: 127.0.0.1
- Porta: 2121
- Usuário de laboratório: ftp-lab

## Etapas realizadas

1. Preparação do ambiente Kali Linux.
2. Configuração de um servidor FTP local com pyftpdlib.
3. Criação de uma lista de senhas para laboratório.
4. Verificação da conectividade com o serviço FTP.
5. Execução de testes automatizados com Medusa.
6. Identificação de uma credencial válida.
7. Confirmação manual da autenticação FTP.

## Resultado

O Medusa identificou uma credencial válida após verificar quatro senhas da lista de laboratório.

O resultado foi confirmado por meio de uma autenticação manual bem-sucedida no servidor FTP.

## Evidências

### Servidor FTP e autenticação
![Servidor FTP](evidencias/01-servidor-ftp.jpg)

### Execução do Medusa
![Execução do Medusa](evidencias/02-medusa.jpg)

## Relatório

[Consultar relatório completo](evidencias/relatorio.txt)

## Aprendizados

- Funcionamento de ataques de força bruta.
- Utilização da ferramenta Medusa.
- Configuração de um servidor FTP local.
- Importância de senhas fortes e imprevisíveis.
- Realização de testes em ambientes controlados.

---

Projeto desenvolvido para fins educacionais.
