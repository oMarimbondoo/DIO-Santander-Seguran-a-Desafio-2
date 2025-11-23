AVISO SOBRE OS CÓDIGOS:
- Os códigos presentes nos diretórios 'keylogger' e 'malware' devem APENAS ser rodados em um ambiente controlado;
- Os códigos contém scripts maliciosos que IRÃO afetar sua máquina caso não sejam controlados devidamente;
- NÃO UTILIZE os códigos para uso ILEGAL. Eles foram feitos apenas e puramente para fins educacionais.

Reflexão sobre Defesa:
- Antes de experimentar os códigos, reforço mais uma vez sobre utilizar um ambiente controlado (como máquinas virtuais) para roda-los;
- NÃO rode os códigos na sua máquina pessoal caso você não saiba controlar os códigos;
- Caso você tenha receio de ransomwares e keyloggers, recomendo sempre manter o Firewall e o Defender ativado. Apenas desative-os caso você saiba como lidar com scripts maliciosos como esses.

Pasta Malware:
- r.py
    - Sinalizado pelo Windows Defender como 'Trojan:Python/FileCoder.AD!MTB';
    - Ransomware básico que irá criptografar os arquivos dentro do diretório 'test_files' após ser rodado;
    - Após rodar o .py, ele criará dois arquivos. Um escrito 'LEIA ISSO.txt' que diz sobre os arquivos serem encriptados. Outro arquivo escrito 'chave.key' com a chave da descriptografia.
        - Detalhe: Para os dois arquivos estarem presentes no diretório, será necessário rodar o .py.
- d-r.py
    - Arquivo .py que irá descriptografar os arquivos dentro do diretório 'test_files' após ser rodado;
    - Caso o 'r.py' já tenha sido rodado, rode o 'd-r.py' para descriptografar os arquivos.
        - Detalhe: para rodar o .py, o .py anterior deve ser rodado primeiro.

Pasta Keylogger:
- k.pyw
    - Nomeado como '.pyw' para rodar em segundo plano;
    - Armazena qualquer coisa que um usuário digitou em seu computador em um arquivo 'log.txt' presente no mesmo diretório assim que for rodado.
- k-email.py
    - Ao invés de armazenar em um arquivo 'log.txt', ele envia o que um usuário digitou em seu computador para um e-mail a cada 60 segundos (1 minuto). Um exemplo está disponível no diretório 'images'.