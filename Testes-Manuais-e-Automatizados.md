Welcome to the Testes-Manuais-e-Automatizados- wiki!


```javascript
describe('Teste End-to-End', () => {
    it('Teste 1: Visita Página', () => {
        // abre o site
        cy.visit('http://localhost:5000/')
    })
    it('Teste 2: Verifica item na página', () => {
        // Verifica se existe o livro desejado
        cy.get('[data-id=3]').should('contain.text', 'Design Patterns')
    })    
    it('Teste 3: Calcula Frete', () => {    
        // Calcula o frete
        cy.get('[data-id=3]').within(() => {
           cy.get('input').type('10000-000')
           cy.contains('Calcular Frete').click().then
           cy.wait(2000)
        })
        cy.get('.swal-text').contains('O frete é: R$')

        // Fecha o pop-up com o preço do frete
        cy.get('.swal-button').click()
    })
  })
```

Primeiro, o teste busca pela terceira coluna e procura pelo campo de `input`. Em seguida, ele insere o CEP `10000-000` e pressiona o botão `Calcular Frete`.  

Prosseguindo, espera-se 2 segundos na função `wait()`, para garantir que a janela com o valor do frete vai carregar corretamente.

Então, nessa janela, selecionamos o `swal-text` e usamos uma asserção para garantir que a mensagem é aquela que esperamos. 

Por fim, clicamos no botão para fechar o pop-up.

Se ainda não o fez, rode o teste acima e assista também o vídeo com o passo a passo da sua execução que está na pasta `cypress\cypress\videos`.

## Tarefa #2: Testando a Compra de um Livro

Agora é sua vez de incrementar o teste anterior! 

Basicamente, você deve acrescentar código no teste para simular a compra de um livro, conforme explicado a seguir:

* Use a função `cy.contains` para selecionar o botão Comprar e para clicar nele (função `click`)
* Espere que o pop-up seja exibido com a confirmação da compra (função `wait`)
* Verifique se nesse pop-up temos a messagem: `Sua compra foi realizada com sucesso`
* Feche o pop-up, clicando em seu botão

## Tarefa #3: Salve suas mudanças

Realize um **COMMIT e PUSH** para salvar suas mudanças no teste. 

O commit pode usar qualquer mensagem e basta incluir o arquivo `spec2.js` 

<!---
**IMPORTANTE** O Cypress instala centenas de arquivos na sua pasta, mas basta fazer o commit do arquivo indicado, ou seja, de um único arquivo.
