# Simulando um Malware de Captura de Dados Simples em Python Keylogger

Este repositório apresenta simulações controladas de ataques cibernéticos, utilizando keyloggers simples em Python, com finalidade exclusivamente educacional e defensiva.
O objetivo é ajudar analistas de segurança a:

Compreender o comportamento, arquitetura e táticas utilizadas por malware simples.

Desenvolver habilidades para detecção, resposta e mitigação de ameaças reais.

## Alerta de Uso e Ética 

Este projeto contém exemplos educativos de keyloggers para fins de estudo e treinamento em cibersegurança.

 Uso malicioso, espionagem, invasão de privacidade ou qualquer atividade ilegal é estritamente proibido.
Todo o conteúdo aqui tem propósito exclusivamente defensivo.

O aprendizado ético e responsável é fundamental no campo da segurança da informação.

## Estrutura do Projeto

| Arquivo              | Tipo de Estudo     | Tática Principal              | Foco Defensivo                  |
| -------------------- | ------------------ | ----------------------------- | ------------------------------- |
| `keylogger_local.py` | Análise de Malware | Captura de teclas / Log local | Forense & Persistência          |
| `keylogger_email.py` | Análise de Malware | Exfiltração via SMTP / Email  | Monitoramento de Rede & Tráfego |
| `requirements.txt`   | Dependências       | —                             | —                               |


## Comportamento dos scripts

 ### keylogger_local.py

Simula um keylogger que captura pressionamentos de teclas e grava localmente em log.txt.

Características:

Captura teclas comuns via pynput.

Ignora teclas de modificação (Shift, Ctrl, Alt, Caps Lock).

Registra teclas especiais com marcações como:

[BACKSPACE], [ESC], [TAB], etc.

Indicadores defensivos:

Criação de arquivos de log suspeitos em diretórios incomuns.

Detecção de hooks de teclado por soluções EDR.

Processos Python ocultos usando pythonw.exe ou sem console

### keylogger_email.py

Simula um keylogger com exfiltração remota via email.

Características:

Armazena teclas pressionadas em uma variável local (log).

Envia os dados coletados periodicamente (timer de 120s).

Realiza exfiltração via SMTP usando smtp.gmail.com.

Credenciais estão hardcoded no código (prática insegura proposital para estudo).

 Indicadores defensivos:

Processos Python estabelecendo conexões SMTP não esperadas.

Tráfego de saída periódico e padronizado.

Credenciais expostas dentro do script (detectáveis via varredura de strings).

Uso de threads/timers para automatizar envio, detectável via monitoramento comportamental

## Indicadores de Comprometimento (IoCs)

Arquivos de log suspeitos (log.txt) criados automaticamente.

Processos Python rodando sem interface gráfica.

Conexões de saída SMTP ou tráfego criptografado incomum.

Modificação de chaves de inicialização do Windows ou tarefas agendadas.

Presença de credenciais hardcoded nos scripts.

## Objetivo Educacional

Este repositório permite

Entender o comportamento de malware simples.

Treinar técnicas de detecção e mitigação.

Desenvolver raciocínio crítico em cibersegurança ofensiva e defensiva.

Aprender a proteger sistemas corporativos ou pessoais de ameaças similares.

## Conclusão

Mesmo scripts simples em Python podem reproduzir táticas reais de malware:

Captura de teclado.

Persistência discreta.

Exfiltração de dados.

Uso de timers para padrões periódicos.

O foco do estudo é educação defensiva, preparando profissionais para identificar e mitigar ameaças reais de forma ética.
