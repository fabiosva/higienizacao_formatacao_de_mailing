Este script foi criado para automatizar a higienização e formatação de uma lista de telefones extraída de um arquivo CSV (Fevereiropensionista.csv). O foco principal é validar os números e prepará-los para sistemas de envios ou bancos de dados, adicionando o DDI do Brasil.

1. Limpeza e Filtragem
O script lê o CSV original e, para cada linha, remove qualquer caractere que não seja numérico (como parênteses, espaços e traços). Isso garante que a validação seja feita apenas sobre os dígitos reais.

2. Regras de Validação
O código separa o que é útil do que é "lixo" com base no tamanho do número:

Válidos: Números com 10 ou 11 dígitos (padrão brasileiro para fixo e celular com DDD). Para esses, o script concatena o prefixo 55 na frente.

Inválidos: Qualquer coisa fora desse intervalo é contabilizada e armazenada em uma lista de erros para conferência posterior.

3. Tratamento de Nomes (Opcional)
Existe um codigo comentado, onde ele valida se a coluna nome, o primeiro nome do contato tem menos de 3 caracteres (susposto erro) e gera uma lista com essas linhas suspeitas para analise posterior. *Telefone sempre na coluna A e nome na coluna B*

5. Geração do Arquivo de Saída
Ao final do processamento, o script gera um relatório no console e salva os resultados em um novo arquivo chamado planilha_atualizada.csv.

Ele verifica se o arquivo já existe para não repetir o cabeçalho.

Usa o modo de escrita append ("a"), permitindo adicionar novos dados sem apagar o que já estava lá.

Como usar:
Certifique-se de que o arquivo Fevereiropensionista.csv está na mesma pasta do script.

O separador configurado é o ponto e vírgula (;).

Ao rodar, ele vai gerar o planilha_atualizada.csv pronto para uso.
