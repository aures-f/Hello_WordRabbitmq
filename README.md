# Hello_WordRabbitmq

Este repositório faz parte de uma **atividade acadêmica** da disciplina **Sistemas Distribuídos** (UFC).  
O objetivo é implementar o exemplo clássico **"Hello Word"** usando **RabbitMQ** e **Python**, demonstrando como funciona a troca de mensagens entre produtor e consumidor.

---

## Objetivo

- Enviar uma mensagem simples **"Hello Word"** para uma fila.  
- Consumir essa mensagem em outro processo, exibindo no terminal.  
- Compreender na prática o funcionamento básico do RabbitMQ.

---

## Estrutura do Projeto


- **`producer.py`** → conecta ao RabbitMQ e envia a mensagem "Hello Word".  
- **`consumer.py`** → conecta à mesma fila e exibe a mensagem recebida.  

---

## Requisitos

- Python 3.x  
- RabbitMQ instalado e em execução  
- Biblioteca [`pika`](https://pypi.org/project/pika/)  

---

## Como executar

1. Clone este repositório:
   git clone https://github.com/aures-f/Hello_WordRabbitmq.git
   cd Hello_WordRabbitmq
2. (Opcional) Crie e ative um ambiente virtual:
   python -m venv venv
   venv\Scripts\activate        # Windows
   source venv/bin/activate     # Linux / macOS
3. Instale a dependência:
pip install pika
4. Certifique-se de que o RabbitMQ está rodando.
5. Em um terminal, inicie o consumidor:
python consumer.py
6. Em outro terminal, execute o produtor:
python producer.py

## Exemplo de Saída
Produtor (producer.py):
 [x] Sent 'Hello Word'

Consumidor (consumer.py):
 [x] Received 'Hello Word'

## Referência
Este projeto segue o tutorial Hello World do RabbitMQ, adaptado para a disciplina:
🔗 RabbitMQ Tutorials - Hello World (Python)
