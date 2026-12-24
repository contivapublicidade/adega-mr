# Adega MR

Aplicação web local para organizar a adega particular.

## Abrir

Abra `index.html` em um navegador moderno. O primeiro carregamento grava o inventário inicial no IndexedDB do navegador. As alterações continuam disponíveis nesse mesmo navegador e perfil depois de fechar a página.

## Recursos

- Painel com garrafas, rótulos, ocupação, estimativa baseada nas faixas de preço preenchidas, países, tipos e ocupação das 12 torres.
- Catálogo separado do estoque físico, permitindo mais de uma localização por rótulo.
- Aba Vinhos com um único botão “Buscar vinho”; ao abrir, a busca por nome mostra os dados e a localização completa de cada estoque.
- Cadastro e edição de informações e quantidades, exclusão com confirmação e movimentação parcial com histórico.
- Mapa das 12 torres e seus 10 andares, com capacidade de referência de 11 garrafas por andar.
- Exportação CSV e arquivo Excel compatível (`.xls`); importação CSV; backup completo e restauração JSON.
- Inventário inicial das torres 1 a 4, preservando a divisão provisória anotada para Costelieres de Dimes e Matías Riccitelli.

## Dados e limites

O armazenamento é local ao navegador. Para preservar os dados, use **Backup** e mantenha o arquivo JSON em local seguro. A restauração substitui o conteúdo local atual. A aplicação não sincroniza entre dispositivos e não possui servidor compartilhado.

O Excel exportado é uma tabela HTML compatível com Excel, salva com extensão `.xls`. A importação aceita CSV e o backup JSON gerado pelo próprio sistema; arquivos `.xlsx` não são importados diretamente. Para importar planilhas do Excel, salve-as como CSV primeiro.

Preços apresentados são faixas de referência fornecidas no pedido; quando não havia dado seguro, o campo permanece como “A confirmar”. O valor do painel soma os limites inferior e superior das faixas preenchidas, sem atribuir valor aos rótulos ainda sem preço.

## Inventário carregado

O sistema inicia com 107 linhas de localização e 437 garrafas, nas torres 1 a 4. Torres 5 a 12 aparecem vazias e podem receber novos registros.
