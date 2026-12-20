# simulacao_ransomware_e_keylogger

# Malware com Python — Laboratório de Estudo

## 1. Conceitos iniciais

Comecei revisando o que é malware (*malicious software*) e os principais tipos:

- **Vírus**: se anexa a um arquivo legítimo para se espalhar.
- **Worm**: programa autônomo que se propaga sozinho pela rede.
- **Spyware**: se instala para vigiar a atividade do usuário.
- **Trojan**: se disfarça de programa legítimo enquanto executa ações maliciosas por trás.
- **Keylogger**: registra as teclas digitadas pelo usuário.
- **Ransomware**: criptografa arquivos da vítima e exige resgate para devolver o acesso.

## 2. Preparação do ambiente

- Utilizei o VSCode como editor/terminal para rodar os comandos Python.
- Criei uma estrutura de pastas isolada para os testes, com arquivos fictícios que simulavam dados pessoais, para servir de "vítima" controlada durante os experimentos.

## 3. Simulação de ransomware

A ideia geral desta etapa foi entender, na prática, como um ransomware opera:

1. Geração de uma chave de criptografia, salva localmente.
2. Rotina para varrer uma pasta específica e localizar todos os arquivos que deveriam ser "sequestrados" (excluindo o próprio script e a chave).
3. Rotina para criptografar cada um desses arquivos usando a chave gerada.
4. Criação de uma mensagem de resgate em formato de texto, simulando a nota que normalmente aparece nesse tipo de ataque (pedindo pagamento em criptomoeda em troca da chave de descriptografia).
5. Execução do fluxo completo: gerar/carregar chave → localizar arquivos → criptografar → exibir mensagem de resgate.
6. Confirmação de que os arquivos da pasta de teste ficaram inacessíveis (criptografados).
7. Em seguida, construí o processo inverso: um script separado que carregava a mesma chave e revertia a criptografia, restaurando os arquivos ao estado original — fechando o ciclo "ataque e reversão" dentro do ambiente de teste.

## 4. Simulação de keylogger

Nesta etapa, o objetivo foi entender como um keylogger básico captura entrada do teclado:

1. Criei uma pasta separada para esse experimento e instalei a biblioteca de captura de teclado.
2. Defini regras de comportamento: quais teclas deveriam ser ignoradas (teclas modificadoras como Shift, Ctrl etc.), e como teclas especiais (espaço, Enter, Tab, Backspace, Esc) deveriam ser registradas de forma legível no log.
3. Implementei a lógica de escuta contínua do teclado, salvando as teclas pressionadas em um arquivo de log local.
4. Testei a execução do script e validei que o log estava sendo gerado corretamente.
5. Renomeei a extensão do arquivo para torná-lo "invisível" (sem janela de terminal visível) ao ser executado — um comportamento típico de ofuscação usado por malwares reais.

## 5. Exfiltração via e-mail (ainda na simulação)

Para fechar o ciclo do keylogger, simulei como esse tipo de malware poderia enviar os dados capturados para fora da máquina da vítima:

1. Criei uma conta de e-mail **exclusiva para testes**, com autenticação de dois fatores ativada.
2. Instalei as bibliotecas necessárias para envio de e-mail via protocolo SMTP a partir do Python.
3. Configurei uma rotina que, periodicamente, pegava o conteúdo acumulado do log e enviava por e-mail para um endereço de destino (também de teste), limpando o buffer após o envio.
4. Integrei essa rotina de envio ao listener de teclado, de forma que a captura e o envio ocorressem em paralelo.

## 6. Encerramento: como se proteger

Por fim, o laboratório trouxe uma seção dedicada a defesa, reforçando que o objetivo do exercício era entender o ataque para saber como se proteger dele:

- Uso de **antivírus** atualizado.
- Uso de **firewall** ativo.
- **Monitoramento de comportamento de aplicativos** (detectar processos suspeitos, conexões de rede não esperadas, arquivos sendo criptografados em massa, etc.).
