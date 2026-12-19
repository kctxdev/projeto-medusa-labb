# Auditoria controlada com Kali Linux, Medusa e Metasploitable 2

## Objetivo

Documentar uma prática de auditoria em laboratório local, usando Kali Linux e Metasploitable 2 em VMs VirtualBox conectadas por rede Host-only. O foco foi observar serviços expostos e avaliar autenticação em FTP, DVWA e SMB, registrando os resultados que foram realmente observados.

## Escopo e segurança

- Todos os testes descritos foram direcionados ao Metasploitable 2 do laboratório.
- A rede usada foi Host-only; mantenha a VM vulnerável isolada de redes públicas.
- As credenciais aceitas foram omitidas deste repositório. Não publique senhas, mesmo que sejam padrão de uma VM de treinamento.
- O resultado do teste automatizado no formulário DVWA foi inconclusivo e não deve ser descrito como sucesso.

## Ambiente

| Máquina | Função | Endereço observado |
|---|---|---|
| Kali Linux | estação de auditoria | `192.168.56.101` |
| Metasploitable 2 | alvo de laboratório | `192.168.56.102` |

## Resultados observados

### Conectividade e reconhecimento

O comando `ping -c 4 192.168.56.102` recebeu quatro respostas, sem perda de pacotes. O reconhecimento com Nmap encontrou:

| Porta | Serviço identificado |
|---|---|
| 21/tcp | FTP — vsftpd 2.3.4 |
| 80/tcp | HTTP — Apache httpd 2.2.8 ((Ubuntu) DAV/2) |
| 139/tcp e 445/tcp | SMB/NetBIOS — Samba smbd 3.X–4.X, WORKGROUP |

### FTP

Uma conexão manual ao FTP aceitou login anônimo com senha vazia. Também foi observada uma credencial de laboratório aceita pelo teste limitado do Medusa. Os valores de usuário e senha foram omitidos deliberadamente deste relatório público.

**Conclusão do teste:** houve autenticação aceita no FTP. O acesso anônimo também foi confirmado. Não foi feita análise completa dos arquivos ou permissões disponíveis no serviço.

### DVWA

A página de login do DVWA foi aberta e o usuário conseguiu entrar manualmente com a conta padrão da aplicação. Os valores da credencial foram omitidos.

A tentativa automatizada com o módulo `web-form` do Medusa retornou o código HTTP `302` e uma mensagem de erro do módulo. Portanto, o resultado automatizado é **inconclusivo**: não confirma que o Medusa identificou uma senha válida nem que o teste concluiu normalmente.

### SMB

O arquivo `smb-users.txt` inicialmente estava vazio; depois foi preenchido com o usuário testado. A execução do Medusa retornou `ACCOUNT FOUND` e `SUCCESS`, indicando que o serviço SMB aceitou a credencial de laboratório e permitiu acesso ao compartilhamento administrativo `ADMIN$`. A senha foi omitida.

Este resultado corresponde ao único usuário e à senha testados; não representa enumeração completa de contas nem uma avaliação abrangente do SMB.

## Comandos registrados

Consulte [`comandos.md`](comandos.md) para os comandos e a interpretação dos resultados. Senhas foram removidas ou substituídas por marcadores para evitar publicar credenciais aceitas.

## Recomendações de mitigação

- Desativar login anônimo no FTP quando não for necessário; preferir SFTP e restringir cada conta ao diretório necessário.
- Remover contas padrão e trocar credenciais fracas ou reutilizadas por senhas fortes e únicas.
- Limitar tentativas de autenticação com atraso progressivo ou bloqueio temporário e monitorar logs.
- Restringir SMB a hosts e redes autorizados, revisar permissões de compartilhamento e desativar serviços e protocolos antigos quando possível.
- Em aplicações web, usar proteção contra tentativas repetidas, autenticação robusta, proteção CSRF e monitoramento de eventos.
- Manter sistemas e serviços atualizados e expor apenas os serviços necessários.

## Conclusão

No laboratório foram confirmadas a conectividade entre as VMs, as portas FTP/HTTP/SMB observadas pelo Nmap, o acesso anônimo ao FTP e autenticações aceitas em testes limitados de FTP e SMB. O login manual no DVWA também foi aceito. A tentativa automatizada do Medusa no formulário DVWA permaneceu inconclusiva por causa da resposta HTTP `302` reportada pelo módulo.

Os resultados descrevem apenas as verificações realizadas neste ambiente de treinamento. As capturas podem ser adicionadas em `images/` depois de ocultar credenciais e outros dados sensíveis; nenhuma captura foi incluída neste pacote.
