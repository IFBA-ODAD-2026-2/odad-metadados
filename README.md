# Projeto de Organização de Arquivos e Dados 2026.2
**Prof.**: Adilson Almirante
Equipe A - Segmento: Codificação
Componentes:
+ Felipe Eugênio;
+ James Carmo;
+ Roberto Jurity;
+ Flavia Uchoa;
+ Juliana Ribeiro;
+ Raika Amorim;
+ Bruno Santos.

## Instruções de padronização da codificação
Tornar o código perfeitamente oraganizado, legível e padronizado se faz importante em projetos que envolvem mais de uma pessoa, favorece as etapas de revisão e até mesmo a avaliação final do projeto, portanto devemos cuidar para que o código seja um dos fatores que pesem a nosso favor na avaliação, lembrando que cada um precisará apresentar segundo aquilo que efetivamente fez, com a finalidade, foi feito este documento, para orientar a construção do código.

### Variáveis
Toda variável deve ter um nome resumidamente auto-explicativo e deve-se usar o camelCase, e caso não se pretenda atualizar o valor da variável ao longo do programa é preferível o uso do identificador `const`, do contrário, deve-se usar `let` conforme o exemplo a baixo:

```JavaScript
    const varNome = "Um valor Aí"; // Lembrar de usar ;
    let varNome2 = "Um outro valor aí";
    varNome2 = "Valor Modificado";
```

### Funções
De forma semelhante às variáveis deve ter um nome resumidamente autoexplicativo de modo à não deixar margens para interpretação, deve-se usar o snake_case em seu nome e também trazer as informações da função em um comentário logo acima da declaração e também deve-se usar a forma clássica com o identificador `function`, de acordo com o exemplo abaixo:

```JavaScript
    /**
     * Esta função captura dois valores e retorna a soma entre eles
     * @param a deve ser um número real qualquer;
     * @param b deve ser um número real qualquer;
     * @returns o valor da expressão a+b
    */
    function soma(a, b) {
        return a+b;
    }
```

### Importações e exportações
Para importar e exportar código de outros arquivos, deve-se importar **somente** as funções que serão utilizadas e utilizar os módulos ESM, conforme exemplo abaixo:

**Importação**: deve ser realizada nas primeiras linhas do arquivo, logo após o comentário
```JavaScript
    const { soma, subtracao } = await import("./nome_arquivo"); //Deve se especificar as funções que se pretende usar
```

**Exportação**: deve ser realizada nas últimas linhas do arquivo
```JavaScript
    /**
     * Esta função captura dois valores e retorna a soma entre eles
     * @param a deve ser um número real qualquer;
     * @param b deve ser um número real qualquer;
     * @returns o valor da expressão a+b
    */
    function soma(a, b) {
        return a+b;
    }

    /**
     * Esta função captura dois valores e retorna a subtração entre eles
     * @param a deve ser um número real qualquer;
     * @param b deve ser um número real qualquer;
     * @returns o valor da expressão a-b
    */
    function subtracao(a, b) {
        return a-b;
    }

    export { soma, subtracao };
```

### AVISO
É **PROIBIDO** modificar o arquivo `package.json`, pois ele carrega os metadados do projeto que são utilizados pela CLI do Node.js.