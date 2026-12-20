# Simulação de Ransomware e Keylogger em Python

Projeto desenvolvido como parte de um desafio de cibersegurança, com o objetivo de estudar o comportamento básico de ransomware e keylogger em um ambiente controlado. O repositório também reúne minhas reflexões sobre prevenção, defesa e uso responsável desse conhecimento.

> **Aviso ético:** estes scripts foram reproduzidos exclusivamente para fins didáticos e devem ser executados somente em um ambiente de laboratório, com arquivos fictícios e autorização expressa. Não utilize este material para coletar dados de terceiros, ocultar atividades, obter acesso indevido ou modificar arquivos fora do laboratório.

## Sobre o desafio

A atividade propõe a implementação e a documentação de simulações simples de malware com Python. O trabalho foi dividido em três partes:

1. simulação de ransomware, com arquivos de teste, criptografia, descriptografia e mensagem de “resgate”;
2. simulação de keylogger, com registro das teclas em arquivo de texto e uma variante de envio periódico por e-mail;
3. reflexão sobre antivírus, firewall, sandboxing e conscientização do usuário.

O desafio permite adaptar o escopo e complementar a parte prática com documentação. Por isso, o repositório preserva exatamente os scripts produzidos durante a aula e informa com transparência o que foi ou não implementado.

## Estrutura do repositório

```text
.
├── README.md
├── SECURITY.md
├── requirements.txt
├── docs/
│   ├── defesa-e-prevencao.md
│   └── reflexao-e-aprendizados.md
└── src/
    ├── ransomware/
    │   ├── Ransomiuary.py
    │   ├── descriptografar.py
    │   ├── LEIA ISSO.txt
    │   └── test files/
    │       ├── dados confidenciais.txt
    │       └── senhas.txt
    ├── keylogger/
    │   ├── keylogger.py
    │   └── log_exemplo.txt
    └── keylogger-email/
        └── keylogger_email.py
```

Não há pasta de imagens porque o projeto foi documentado apenas com texto e código.

## O que foi implementado

### Ransomware simulado

O arquivo `Ransomiuary.py`:

- gera uma chave com `Fernet`;
- salva a chave em `chave.key`;
- procura os arquivos localizados em `test files`;
- criptografa o conteúdo desses arquivos;
- gera o arquivo `LEIA ISSO.txt` como mensagem de resgate simulada.

O arquivo `descriptografar.py` usa a mesma chave para restaurar os arquivos de teste.

O nome `Ransomiuary.py` foi mantido porque faz parte do experimento original. Os scripts também foram preservados sem refatorações ou correções, para que o repositório represente com fidelidade a atividade realizada em aula.

### Keylogger simulado

#### Registro local

O arquivo `keylogger.py` utiliza `pynput` para ouvir eventos do teclado enquanto o programa está em execução. Caracteres comuns e algumas teclas especiais são gravados em `log.txt`.

O log real do experimento não foi publicado, pois poderia conter entradas pessoais. Em seu lugar, `log_exemplo.txt` contém apenas texto sintético e não foi gerado por captura de teclado.

#### Envio periódico por e-mail

O arquivo `keylogger_email.py` apresenta uma segunda versão do experimento. Em vez de gravar as teclas em um arquivo local, ele mantém o conteúdo capturado na variável global `log` e tenta enviá-lo por e-mail.

O script usa:

- `pynput` para ouvir os eventos do teclado;
- `smtplib` para estabelecer a conexão SMTP;
- `MIMEText` para montar a mensagem de texto;
- `Timer` para agendar uma nova tentativa após 60 segundos.

Caracteres comuns são acrescentados ao log. Espaço e Enter são convertidos em seus respectivos caracteres, Backspace é representado por `[<]` e as demais teclas especiais são ignoradas.

A função `enviar_email()` está configurada para usar `smtp.gmail.com` na porta `587`, iniciar TLS com `starttls()`, autenticar a conta de origem e enviar a mensagem ao destinatário configurado. Ao terminar uma tentativa, o conteúdo de `log` é apagado e um novo `Timer` é iniciado. O primeiro envio é chamado imediatamente após a criação do listener; as tentativas seguintes são agendadas para 60 segundos depois do término da tentativa anterior.

Os endereços e a senha presentes no arquivo são apenas placeholders. A versão publicada não está configurada para uma entrega real. Credenciais, tokens, endereços pessoais e dados capturados não devem ser adicionados ao código nem ao histórico do Git. O script não implementa configuração externa segura, persistência, inicialização com o sistema ou ocultação.

## Requisitos

- Python 3;
- pacote `cryptography`;
- pacote `pynput`;
- ambiente gráfico compatível com a captura de teclado do `pynput`;
- para um teste autorizado de entrega, acesso ao servidor SMTP do Gmail na porta `587` e uma conta criada exclusivamente para laboratório.

Os módulos `smtplib`, `email` e `threading` fazem parte da biblioteca padrão do Python e não exigem instalação separada. A instalação das dependências não configura o envio: os valores publicados em `keylogger_email.py` continuam sendo apenas exemplos.

## Preparação do ambiente

Na raiz do repositório, crie e ative um ambiente virtual:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
```

## Execução controlada

### Antes de começar

Use uma máquina virtual ou outro ambiente descartável e autorizado. Feche aplicações que possam receber senhas ou mensagens pessoais. Não substitua os arquivos fictícios da pasta `test files` por documentos reais.

### Simulação do ransomware

Entre no diretório da atividade:

```bash
cd src/ransomware
```

Execute a criptografia uma única vez:

```bash
python3 Ransomiuary.py
```

Após a execução:

- `chave.key` conterá a chave criada;
- os dois arquivos de `test files` estarão criptografados;
- `LEIA ISSO.txt` conterá a mensagem simulada.

Para restaurar os arquivos:

```bash
python3 descriptografar.py
```

A chave deve permanecer no mesmo diretório até a restauração. Não execute `Ransomiuary.py` uma segunda vez antes de descriptografar, pois o script gera uma nova chave e sobrescreve `chave.key`.

### Simulação do keylogger

Entre no diretório correspondente:

```bash
cd src/keylogger
python3 keylogger.py
```

Enquanto estiver ativo, o programa registra eventos de teclado globalmente em `log.txt`. Interrompa-o com `Ctrl+C`. Execute esse script somente quando nenhuma informação pessoal ou credencial estiver sendo digitada e somente com o consentimento de todas as pessoas afetadas.

O arquivo `log.txt` é ignorado pelo Git para evitar a publicação acidental de dados capturados.

### Simulação do keylogger com envio por e-mail

A análise estática do arquivo é a opção mais segura. Se for necessário observar seu funcionamento, use somente uma máquina virtual descartável, uma conta exclusiva de laboratório e texto sintético. Todas as pessoas que possam utilizar o teclado devem autorizar o teste.

Entre no diretório correspondente:

```bash
cd src/keylogger-email
python3 keylogger_email.py
```

Com os placeholders publicados, o programa não consegue autenticar nem entregar mensagens reais. Ao ser iniciado, ele cria o listener, chama `enviar_email()` imediatamente e agenda novas tentativas em ciclos de 60 segundos. O script não grava um `log.txt`; o conteúdo permanece em memória até ser apagado pela rotina de envio.

Não use uma conta pessoal e não salve credenciais reais no arquivo. Caso uma configuração temporária seja necessária durante a aula, ela não deve ser adicionada a um commit. Feche aplicações pessoais, não digite senhas e confirme ao final que o processo foi encerrado. Como os timers não possuem cancelamento explícito, não dependa apenas do encerramento do listener; desligue ou restaure a máquina virtual depois do experimento.

## Funcionamento estudado

### Criptografia e recuperação

A simulação mostra que um programa consegue localizar arquivos, ler seus bytes, aplicar uma transformação criptográfica e sobrescrever o conteúdo original. A chave possibilita o processo inverso. O experimento também evidencia um risco central do ransomware real: sem a chave correta ou sem um backup confiável, a recuperação pode ser impossível.

### Captura de teclas

O keylogger demonstra que eventos de teclado podem ser observados por um processo em execução. Como uma pessoa pode digitar conversas, dados pessoais e credenciais, esse tipo de captura exige controle rigoroso mesmo em laboratório.

A primeira versão grava os eventos tratados em `log.txt`. A versão de e-mail mantém os caracteres em memória, monta uma mensagem de texto com `MIMEText` e tenta transmiti-la pelo SMTP do Gmail usando STARTTLS. Essa segunda versão acrescenta o risco de os dados saírem da máquina, motivo pelo qual sua execução exige isolamento, autorização e uma conta destinada exclusivamente ao laboratório.

### Fator humano

As anotações anteriores ao ponto de corte destacavam autenticação multifator, bloqueio de conta, controle de acesso por função e restrição de RDP por firewall. Separadamente, o enunciado deste desafio pede a identificação de brechas humanas e uma reflexão sobre conscientização do usuário. Por isso, esta documentação relaciona controles técnicos a decisões como abrir arquivos desconhecidos ou ignorar alertas. Os temas de conscientização e engenharia social vêm do enunciado, não da seção excluída das anotações.

## Medidas de defesa

As principais medidas estudadas foram:

- manter sistema operacional e aplicações atualizados;
- usar antivírus ou EDR e investigar alertas, em vez de desativar a proteção;
- restringir tráfego e serviços com firewall;
- aplicar menor privilégio e evitar contas administrativas no uso cotidiano;
- usar autenticação multifator;
- manter backups isolados, versionados e testados;
- testar arquivos desconhecidos somente em sandbox ou máquina virtual;
- bloquear anexos e executáveis não confiáveis;
- treinar usuários para reconhecer phishing e engenharia social;
- monitorar alterações incomuns em arquivos e processos.

A reflexão completa está em [`docs/defesa-e-prevencao.md`](docs/defesa-e-prevencao.md).

## Limitações conhecidas

- Os scripts usam caminhos relativos e dependem do diretório a partir do qual são executados.
- A criptografia sobrescreve os arquivos de teste diretamente.
- Uma nova execução de `Ransomiuary.py` substitui a chave anterior.
- Os scripts não tratam todos os erros possíveis.
- As duas versões do keylogger capturam eventos globalmente enquanto estão ativas.
- `keylogger_email.py` mantém endereços e senha diretamente no código; os valores publicados são apenas placeholders.
- A primeira chamada de `enviar_email()` normalmente ocorre com `log` vazio. Nesse caminho, `msg` não é criada antes de `send_message(msg)`, o que pode provocar erro se a conexão e a autenticação forem concluídas.
- O log em memória é apagado mesmo quando o envio falha, portanto os dados daquele ciclo podem ser perdidos.
- A captura e o timer acessam `log` sem sincronização, o que também pode causar perda de caracteres durante um envio.
- Cada tentativa cria outro timer, sem limite de ciclos ou rotina explícita de cancelamento.
- Não existe mecanismo de furtividade, persistência ou inicialização automática com o sistema. Depois da inicialização manual, porém, o script agenda novas tentativas de envio indefinidamente.

Essas limitações foram documentadas sem alterar o código original da aula.

## Aprendizados

O exercício tornou concreto algo que, apenas na teoria, pode parecer abstrato: poucas linhas de código já são suficientes para alterar arquivos ou registrar entradas de teclado. O impacto real não depende apenas da complexidade do programa, mas também das permissões disponíveis, da forma de distribuição e das decisões do usuário.

Também aprendi que uma prática segura precisa ter escopo reduzido, dados fictícios, possibilidade de recuperação e autorização. Mais do que reproduzir o comportamento de um malware, o objetivo foi entender sinais, riscos e controles que ajudam a impedir um incidente.

Leia a reflexão completa em [`docs/reflexao-e-aprendizados.md`](docs/reflexao-e-aprendizados.md).

## Uso responsável

Este repositório deve ser usado apenas para estudo defensivo, avaliação acadêmica e experimentos autorizados. Qualquer execução fora desse contexto pode violar privacidade, políticas institucionais e legislação aplicável.
