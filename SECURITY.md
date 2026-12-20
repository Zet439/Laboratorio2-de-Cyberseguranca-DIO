# Política de segurança e uso responsável

## Escopo

Este repositório contém scripts didáticos que alteram arquivos de teste e registram eventos de teclado. Eles devem ser usados somente em laboratório isolado, com autorização e dados fictícios.

## Uso não permitido

Não utilize os scripts para:

- acessar ou modificar dispositivos sem autorização;
- capturar credenciais ou dados de terceiros;
- ocultar atividades ou manter persistência;
- enviar informações coletadas para serviços remotos;
- executar testes em ambientes de produção;
- causar indisponibilidade, perda de dados ou constrangimento.

## Antes de executar

1. Use uma máquina virtual ou equipamento dedicado ao laboratório.
2. Mantenha documentos pessoais fora do ambiente.
3. Crie snapshot ou backup antes do teste.
4. Confirme o diretório atual antes de executar o ransomware simulado.
5. Feche aplicações com informações sensíveis antes de iniciar o keylogger.
6. Obtenha consentimento de todas as pessoas que possam usar o teclado.
7. Interrompa o keylogger com `Ctrl+C` ao terminar.
8. Não publique `log.txt` nem `chave.key`.

## Dados sensíveis

O arquivo `log.txt` e a chave gerada são ignorados pelo Git. Se algum dado real for capturado acidentalmente, interrompa o programa, não compartilhe o arquivo e descarte-o de forma adequada.

## Relato de problemas

Se você identificar um risco no material, abra uma issue descrevendo o problema sem incluir credenciais, logs de teclado ou outros dados pessoais.
