# Simulação de Ransomware e Keylogger em Python

Projeto desenvolvido como parte de um desafio de cibersegurança da plataforma DIO, com o objetivo de estudar o comportamento básico de ransomware e keylogger em um ambiente controlado.

> **Aviso ético:** estes scripts foram reproduzidos exclusivamente para fins didáticos e devem ser executados somente em um ambiente de laboratório, com arquivos fictícios e autorização expressa. Não utilize este material para coletar dados de terceiros, ocultar atividades, obter acesso indevido ou modificar arquivos fora do laboratório.

## Sobre o desafio

A atividade propõe a implementação e a documentação de simulações simples de malware com Python. O trabalho foi dividido em três partes:

1. simulação de ransomware, com arquivos de teste, criptografia, descriptografia e mensagem de “resgate”;
2. simulação de keylogger, com registro das teclas em arquivo de texto e uma variante de envio periódico por e-mail;
3. reflexão sobre antivírus, firewall, sandboxing e conscientização do usuário.

O desafio permite adaptar o escopo e complementar a parte prática com documentação. Por isso, o repositório preserva exatamente os scripts produzidos durante a aula e informa com transparência o que foi ou não implementado.

Não há prints porque o projeto foi documentado apenas com texto e código.

## O que foi implementado

### Ransomware simulado

**Importante:** O nome do arquivo a seguir foi uma maneira encontrada para evitar que o windows defender enviasse o arquivo para a quarentena.

O arquivo `Ransomiuary.py`:

- gera uma chave com `Fernet`;
- salva a chave em `chave.key`;
- procura os arquivos localizados em `test files`;
- criptografa o conteúdo desses arquivos;
- gera o arquivo `LEIA ISSO.txt` como mensagem de resgate simulada.

O arquivo `descriptografar.py` usa a mesma chave para restaurar os arquivos de teste.

### Keylogger simulado

#### Registro local

O arquivo `keylogger.py` utiliza `pynput` para ouvir eventos do teclado enquanto o programa está em execução. Caracteres comuns e algumas teclas especiais são gravados em um arquivo chamado `log.txt` que será gerado.

#### Envio periódico por e-mail

O arquivo `keylogger_email.py` apresenta uma segunda versão do experimento. Em vez de gravar as teclas em um arquivo local, ele mantém o conteúdo capturado na variável global `log` e tenta enviá-lo por e-mail.

O script usa:

- `pynput` para ouvir os eventos do teclado;
- `smtplib` para estabelecer a conexão SMTP;
- `MIMEText` para montar a mensagem de texto;
- `Timer` para agendar uma nova tentativa após 60 segundos.

Caracteres comuns são acrescentados ao log. Espaço e Enter são convertidos em seus respectivos caracteres, Backspace é representado por `[<]` e as demais teclas especiais são ignoradas.

A função `enviar_email()` está configurada para usar `smtp.gmail.com` na porta `587`, iniciar TLS com `starttls()`, autenticar a conta de origem e enviar a mensagem ao destinatário configurado. Ao terminar uma tentativa, o conteúdo de `log` é apagado e um novo `Timer` é iniciado. O primeiro envio é chamado imediatamente após a criação do listener; as tentativas seguintes são agendadas para 60 segundos depois do término da tentativa anterior.

Os endereços são placeholders e as senhas presentes no arquivo foram gerados de maneira aleatório ao passar a mão rapidamente no teclado e não refletem senhas reais.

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

### Simulação do keylogger com envio por e-mail

A análise estática do arquivo é a opção mais segura. Se for necessário observar seu funcionamento, use somente uma máquina virtual descartável, uma conta exclusiva de laboratório e texto sintético.

Entre no diretório correspondente:

```bash
cd src/keylogger-email
python3 keylogger_email.py
```

Com os placeholders publicados, o programa não consegue autenticar nem entregar mensagens reais. Ao ser iniciado, ele cria o listener, chama `enviar_email()` imediatamente e agenda novas tentativas em ciclos de 60 segundos. O script não grava um `log.txt`; o conteúdo permanece em memória até ser apagado pela rotina de envio.

## Funcionamento estudado

### Criptografia e recuperação

A simulação mostra que um programa consegue localizar arquivos, ler seus bytes, aplicar uma transformação criptográfica e sobrescrever o conteúdo original. A chave possibilita o processo inverso. O experimento também evidencia um risco central do ransomware real: sem a chave correta ou sem um backup confiável, a recuperação é quase impossível.

### Captura de teclas

O keylogger demonstra que eventos de teclado podem ser observados por um processo em execução. Como uma pessoa pode digitar conversas, dados pessoais e credenciais.

A primeira versão grava os eventos tratados em `log.txt`. A versão de e-mail mantém os caracteres em memória, monta uma mensagem de texto com `MIMEText` e tenta transmiti-la pelo SMTP do Gmail usando STARTTLS.

## Medidas de defesa

As principais medidas estudadas foram:

- manter sistema operacional e aplicações atualizados;
- usar antivírus ou EDR e investigar alertas, em vez de desativar a proteção;
- restringir tráfego e serviços com firewall;
- aplicar menor privilégio e evitar contas administrativas no uso cotidiano;
- manter backups isolados, versionados e testados;
- testar arquivos desconhecidos somente em sandbox ou máquina virtual;
- bloquear anexos e executáveis não confiáveis;
- treinar usuários para reconhecer phishing e engenharia social;
- monitorar alterações incomuns em arquivos e processos.

# Defesa e prevenção contra malwares

## Antivírus e EDR

Antivírus e soluções de EDR podem identificar arquivos conhecidos, comportamentos suspeitos e alterações em grande quantidade. Uma tentativa de criptografar muitos documentos em pouco tempo ou um processo que monitora entradas pode gerar alertas.

Algumas boas práticas para evitar essas vulnerabilidades são:

- manter o mecanismo e as assinaturas atualizados;
- não desativar a proteção para executar um arquivo desconhecido;
- investigar quarentenas e alertas;
- executar verificações periódicas;
- centralizar os eventos de segurança quando houver estrutura para isso.

## Firewall

O firewall controla conexões de entrada e saída. Ele pode impedir comunicações não autorizadas e limitar o acesso a serviços que não precisam estar expostos. Somente serviços necessários devem estar ativos e acessíveis, de preferência apenas pelas redes e identidades autorizadas, caso contrário existirá um risco maior de se expor a vulnerabilidades.

## Sandboxing e máquinas virtuais

Um sandbox ou uma máquina virtual reduz o impacto do experimento ao separar o laboratório do sistema principal. O isolamento precisa ser planejado, pois pastas compartilhadas, área de transferência, dispositivos e rede podem criar caminhos para fora do ambiente.

Especialmente para este projeto ou para qualquer teste com arquivos contendo Malware:

- use arquivos fictícios;
- crie um snapshot antes da execução;
- evite pastas compartilhadas com documentos pessoais;
- desative integrações desnecessárias;
- limite ou remova o acesso à rede quando ele não for necessário;
- restaure ou descarte o ambiente ao final;
- faça backups de arquivos sensíveis.

## Uso responsável

Este repositório deve ser usado apenas para estudo defensivo, avaliação acadêmica e experimentos autorizados. Qualquer execução fora desse contexto pode violar privacidade, políticas institucionais e legislação aplicável.
