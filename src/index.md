O algoritmo de Rabin-Karp para busca em textos [C] ❤︎ ✿ ★ Paula e Kailyn ★ ✿ ❤︎
===============================================================================

Do Ctrl+F ao problema
---------------------

Abra um PDF de 300 páginas, aperte [[Ctrl]] + [[F]] e digite uma palavra. Em uma fração de segundo, o programa mostra todos os lugares onde ela aparece. Parece trivial, mas alguém precisou decidir *como* procurar, e essa decisão pesa quando o texto tem milhões de caracteres: um livro, o código de um projeto inteiro, um genoma.

Vamos dar nomes às coisas. A **entrada** é:

* um **texto** $T$ com $n$ caracteres;

* um **padrão** $P$ com $m$ caracteres, sendo $m \leq n$.

A **saída** é a lista de todas as posições de $T$ onde começa uma cópia exata de $P$.

Para dar para fazer na mão, vamos usar um exemplo pequeno ao longo de todo o handout. As posições são contadas a partir de 0, como nos vetores de C.

| posição | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---------|---|---|---|---|---|---|---|---|---|---|----|
| $T$     | C | A | D | A | E | D | B | H | D | A | E  |

Aqui $n = 11$ e o padrão é `md DAE`, com $m = 3$. Olhando com calma, dá para ver que ele aparece nas posições 2 e 8.

A solução ingênua: força bruta
------------------------------

Antes de inventar qualquer coisa esperta, vale conhecer a solução mais simples. Só dá para dizer que uma ideia nova é melhor se soubermos exatamente quanto custa a ideia que ela quer superar.

O nome dela é **força bruta** (ou busca ingênua). Imagine uma **janela** de tamanho $m$ posicionada sobre o texto, começando na posição 0. Em cada posição, compare a janela com o padrão, letra por letra, da esquerda para a direita, e **pare no primeiro par de letras diferentes**. Se chegar ao fim sem diferença, anote a posição. Depois, deslize a janela uma posição para a direita e repita, até a janela encostar no final do texto.

Use as setas abaixo para acompanhar a execução no nosso exemplo. O `md i` marca onde a janela começa, o `md j` marca a letra do padrão que está sendo comparada e o sinal entre as duas linhas mostra o resultado da comparação. Em vermelho ficam as letras que já casaram.

:forca-bruta

Ao todo, foram 14 comparações de letras: uma em cada janela das posições 0, 1, 3, 4, 6 e 7, duas na posição 5 e três em cada ocorrência (posições 2 e 8). Descrito em alto nível, o algoritmo é assim:

``` txt
para cada posição i em que a janela cabe no texto (de 0 até n - m):
    começa a comparar pela primeira letra do padrão

    enquanto ainda restam letras do padrão
    e a letra do texto é igual à letra do padrão:
        avança para a próxima letra

    se todas as letras do padrão casaram:
        anota que o padrão ocorre na posição i
```

E em C, com o texto em `md T` (tamanho `md n`) e o padrão em `md P` (tamanho `md m`):

``` c
void forca_bruta(char *T, int n, char *P, int m) {
    // i é a posição em que a janela começa
    for (int i = 0; i + m <= n; i++) {
        int j = 0;  // quantas letras do padrão já casaram

        // compara letra por letra e para no primeiro erro
        while (j < m && T[i + j] == P[j]) {
            j++;
        }

        // se j chegou em m, todas as letras casaram
        if (j == m) {
            printf("achei em %d\n", i);
        }
    }
}
```

Se o código ainda não ficou totalmente claro, fique tranquilo: a ideia é simples e vamos trabalhar com exemplos que ajudam a fixar o mecanismo. Para isso, vale lembrar de uma coisa só: o algoritmo compara janela por janela e, em cada uma, só para quando encontra uma letra diferente.

Agora a pergunta que importa: quanto isso custa? Para descobrir, vamos pensar em um texto com $n = 12$ letras e um padrão com $m = 3$. Começando pelo mais simples:


??? Checkpoint

Quantas janelas a força bruta examina nesse caso?

::: Gabarito

**Passo 1.** Cada janela é identificada pela posição onde ela começa. O texto tem 12 posições (de 0 a 11), então, à primeira vista, poderia haver 12 janelas.

**Passo 2.** Só que a janela tem 3 letras e precisa caber inteira no texto. Se ela começasse na posição 10, só sobrariam as letras das posições 10 e 11, e faltaria uma. Se começasse na 11, faltariam duas. Então as posições 10 e 11 não servem, ou seja, ficam de fora as últimas $m - 1 = 2$ posições.

**Passo 3.** $12 - 2 = 10$ janelas, começando nas posições de 0 a 9.

**Resumindo:** em geral, das $n$ posições possíveis ficam de fora as últimas $m - 1$, então são $n - (m - 1) = n - m + 1$ janelas.

:::

???


Então são $n - m + 1$ janelas, e em cada uma o algoritmo faz no máximo $m$ comparações, já que o padrão só tem $m$ letras. Só que "no máximo" esconde uma sutileza: como a comparação desiste no primeiro erro, o custo depende do *conteúdo* do texto e do padrão, não só dos tamanhos. Vamos então caçar os dois extremos, começando pelo pior.


??? Checkpoint

Escreva um texto de 12 letras e um padrão de 3 letras que obriguem a força bruta a fazer 3 comparações **em todas as janelas**. Esse é o **pior caso**.

**Dica:** só dá para chegar na última letra da janela se todas as anteriores forem iguais às do padrão. Que letras repetidas você poderia usar?

::: Gabarito

Para chegar na terceira comparação, as duas primeiras letras de toda janela precisam casar, e uma forma de garantir isso é usar um texto com uma letra só: `md AAAAAAAAAAAA`. Com o padrão `md AAB`, as duas primeiras letras casam e a terceira diferencia. Com o padrão `md AAA`, toda janela casa por inteiro. Nos dois casos são 3 comparações em cada uma das 10 janelas, ou seja, $3 \cdot 10 = 30$ comparações.

Assim, o pior caso acontece quando quase tudo casa e a diferença só aparece no fim (ou nem aparece).

:::

???


No pior caso, são $m \cdot (n - m + 1)$ comparações, que nunca passam de $n \cdot m$. E no extremo oposto?


??? Checkpoint

Qual é o **melhor caso**? Com o mesmo $n = 12$ e $m = 3$, escreva um texto e um padrão em que a força bruta faça o menor número possível de comparações. Quantas são?

::: Gabarito

Com o texto `md AAAAAAAAAAAA` e o padrão `md BBB`, a primeira comparação de toda janela já falha. Como são 10 janelas, com uma comparação cada, são **10** comparações. Não dá para fazer menos, porque toda janela precisa de pelo menos uma comparação.

Então o melhor caso é proporcional a $n$, e o pior é proporcional a $n \cdot m$.

:::

???


Por isso dizemos que a força bruta é $O(n \cdot m)$. Se o padrão cresce junto com o texto (por exemplo, $m = n / 2$), isso é quadrático. Fica então a pergunta: onde está o desperdício? Cada janela recomeça a comparação do zero, letra por letra, sem aproveitar nada do que a janela anterior já mostrou. Será que dá para comparar uma janela inteira com o padrão em uma única operação?

A ideia: comparar impressões digitais
-------------------------------------

Cada janela custa até $m$ comparações porque comparamos letra por letra. E se pudéssemos resumir uma palavra inteira em **um único número inteiro**, uma espécie de impressão digital? Em vez de comparar a janela com o padrão letra por letra, compararíamos **dois inteiros**. Esse número que resume a palavra tem nome: **hash**.


!!! Por que isso acelera

Comparar `md DAE` com `md DAE` letra por letra custa até 3 comparações. Comparar os dois inteiros que representam essas palavras custa 1, e continuaria custando 1 mesmo que as palavras tivessem 3 mil letras. O custo da comparação deixa de depender do tamanho da palavra.

Isso vale desde que o número caiba numa variável.

!!!

Bonito na teoria, mas como montar esse número? Vamos descobrir com calma, começando com um alfabeto minúsculo: só as letras A (valor 1) e B (valor 2), e palavras de 3 letras. Primeira tentativa: o hash de uma palavra é a **soma** dos valores das suas letras. Por exemplo, `md ABA` vira $1 + 2 + 1 = 4$.

Com esse hash, a busca fica assim:

``` txt
calcula a soma do padrão

para cada posição i em que a janela cabe no texto (de 0 até n - m):
    calcula a soma da janela
    se a soma da janela é igual à soma do padrão:
        anota que o padrão ocorre na posição i
```


??? Checkpoint

Simule o pseudocódigo acima com o texto `md AABAB` e o padrão `md ABA`. Em quais posições ele anota uma ocorrência?

::: Gabarito

A soma do padrão é $1 + 2 + 1 = 4$. As janelas são:

| posição | 0 | 1 | 2 |
|---------|---|---|---|
| janela  | `md AAB` | `md ABA` | `md BAB` |
| soma    | 4 | 4 | 5 |

O pseudocódigo anota as posições **0 e 1**.

:::

???


??? Checkpoint

O pseudocódigo acertou as duas posições que anotou?

::: Gabarito

Errou na posição 0: `md AAB` não é `md ABA`, mas as duas somam 4. Então hash igual **não garante** palavra igual, e quem decide só pelo hash pode anotar ocorrências que não existem.

:::

???


Palavras diferentes com o mesmo hash é o que chamamos de **colisão**, e ela estraga a ideia de comparar só os inteiros. Precisamos de um hash que não confunda palavras diferentes. Mas por que a soma falha?


??? Checkpoint

Por que a soma não consegue diferenciar `md AAB` de `md ABA`?

**Dica:** os números 415 e 154 têm os mesmos dígitos. O que faz deles números diferentes?

::: Gabarito

As duas palavras têm as mesmas letras em ordem diferente, e a soma ignora a **posição** das letras. Para a ordem importar, cada posição precisa ter um peso diferente, como nos números decimais: em 415, o 4 vale 400, o 1 vale 10 e o 5 vale 5.

:::

???

É exatamente a ideia de usar a posição como peso. Tratamos a palavra como um número escrito em base 10, em que cada letra é um dígito:

$$\text{ABA} \rightarrow 1 \cdot 10^2 + 2 \cdot 10^1 + 1 \cdot 10^0 = 121$$


??? Checkpoint

Troque a soma por esse número no pseudocódigo e simule de novo com o texto `md AABAB` e o padrão `md ABA`. Quais posições ele anota agora?

::: Gabarito

O padrão vale 121. As janelas valem 112 (`md AAB`), 121 (`md ABA`) e 212 (`md BAB`), então só a posição **1** é anotada. A colisão da posição 0 sumiu.

:::

???

Como todo valor de letra é menor que 10, isso vale sempre: cada número corresponde a **uma única** palavra de 3 letras. Dois textos têm o mesmo inteiro se e somente se são iguais, ou seja, comparar inteiros passa a ser tão confiável quanto comparar letra por letra.

Parece que resolvemos o problema, não é? Só que nosso alfabeto tem apenas duas letras. Com um alfabeto de 25 letras, já existem $25^3 = 15625$ palavras de 3 letras, e cada uma precisaria de um número só dela. Isso ainda é tranquilo. Mas e se o padrão tiver 25 letras?


??? Checkpoint

Continuamos com o alfabeto de 25 letras, mas agora o padrão tem 25 letras, em vez de 3. Existem $25^{25}$ palavras diferentes assim, e cada uma precisa de um número só dela, então vamos precisar de números que chegam a pelo menos $25^{25}$.

Em C, um `md long long` guarda no máximo cerca de $9 \cdot 10^{18}$, um número de 19 dígitos. O número $25^{25}$ cabe em um `md long long`?

**Dica:** $25^2 = 625$ já tem quase 3 dígitos, então a cada duas letras a mais o número ganha quase 3 dígitos. Quantas duplas de letras existem em 25 letras?

::: Gabarito

**Passo 1.** Cada uma das 25 posições da palavra pode ter qualquer uma das 25 letras, então são $25^{25}$ palavras. Como cada palavra precisa de um número só dela, os números chegam a pelo menos $25^{25}$.

**Passo 2.** Cada duas letras multiplicam por $25^2 = 625$, que são quase 3 dígitos a mais. Em 25 letras são cerca de 12 duplas, o que dá uns 35 dígitos (o valor real é aproximadamente $9 \cdot 10^{34}$).

**Passo 3.** São 35 dígitos contra os 19 que o `md long long` aguenta, quase o dobro. Não cabe: dar um número diferente para cada palavra possível é confiável, mas os números ficam grandes demais para uma variável.

:::

???

Isso quebra a condição do aviso "Por que isso acelera": se o número não cabe numa variável, comparar dois números gigantes volta a custar proporcional ao tamanho da palavra, que é justamente o custo que queríamos evitar. (Aliás, com 25 letras o dígito passa de 9, então a base também teria de crescer, para 26, por exemplo, e os números ficariam ainda maiores.)

A saída é aceitar **menos números do que palavras**. Uma forma simples de fazer isso é pegar o **resto da divisão** por um número primo $q$ escolhido de antemão. Não importa o tamanho da palavra: o hash sempre fica entre 0 e $q - 1$ e cabe numa variável.

Esse resto tem uma notação própria. Como $17 = 3 \cdot 5 + 2$, o resto da divisão de 17 por 5 é 2, e escrevemos

$$17 \bmod 5 = 2$$

(lê-se "17 mod 5"). Em C, o operador equivalente é o `md %`, ou seja, `md 17 % 5` vale 2.

A partir daqui voltamos ao nosso exemplo. As letras que aparecem nele valem

| letra | A | B | C | D | E | H |
|-------|---|---|---|---|---|---|
| valor | 1 | 2 | 3 | 4 | 5 | 8 |

e, como todos os valores são menores que 10, a base 10 continua funcionando. Vamos usar $q = 13$, um primo minúsculo de propósito, para caber na mão. Só que isso tem um preço, e dá para descobri-lo contando:


??? Checkpoint

Com $q = 13$, existem só 13 hashes possíveis (os restos de 0 a 12). É possível dar um hash diferente para cada uma das 15625 palavras de 3 letras do alfabeto de 25 letras?

::: Gabarito

Não. São 15625 palavras para apenas 13 hashes, então em média mais de mil palavras diferentes dividem cada hash. Se há mais palavras do que hashes, palavras diferentes inevitavelmente vão cair no mesmo hash.

:::

???

Ou seja, o resto faz o número caber numa variável, mas deixa de ser um para um. Vamos ver isso acontecendo no nosso exemplo. O padrão `md DAE` vale 415 na base 10, então o primeiro passo é descobrir o hash dele.


??? Checkpoint

Calcule o hash do padrão `md DAE`, ou seja, o resto de 415 por 13.

**Dica:** procure o maior múltiplo de 13 que cabe em 415. Por exemplo, $13 \cdot 31 = 403$ e $13 \cdot 32 = 416$.

::: Gabarito

O múltiplo $13 \cdot 31 = 403$ cabe em 415, e $13 \cdot 32 = 416$ já não cabe. O que sobra é o resto:

$$415 - 403 = 12$$

O hash do padrão é **12**.

:::

???

Agora vamos olhar para algumas janelas do texto e comparar com esse 12. Comece pela janela da posição 5, que é `md DBH` e vale $4 \cdot 100 + 2 \cdot 10 + 8 = 428$.


??? Checkpoint

Calcule o hash da janela `md DBH`, ou seja, o resto de 428 por 13.

::: Gabarito

O maior múltiplo de 13 que cabe em 428 é $13 \cdot 32 = 416$ (o seguinte, $13 \cdot 33 = 429$, já passa). Então

$$428 - 416 = 12$$

e o hash é **12**, igual ao do padrão.

:::

???

Mesmo hash, mas `md DBH` não é `md DAE`: é uma colisão de novo. Com a soma, dava para escapar da colisão trocando de hash. Agora não dá, porque há mais palavras do que restos. Se o pseudocódigo usar esse resto como hash, ele vai anotar a posição 5 por engano.


??? Checkpoint

Como você mudaria o pseudocódigo para que ele nunca anote uma posição errada, como a 5?

::: Gabarito

Quando o resto da janela for igual ao do padrão, em vez de anotar direto, comparamos a janela com o padrão **letra por letra**, nos próprios caracteres, e só anotamos se todas casarem:

``` txt
se o resto da janela é igual ao resto do padrão:
    compara a janela com o padrão letra por letra
    se todas as letras casaram:
        anota que o padrão ocorre na posição i
```

Ou seja, há duas coisas diferentes que fazem o resto de uma janela bater com o do padrão: ela ser **de verdade** o padrão ou ser uma colisão (um **alarme falso**). A comparação letra por letra separa uma da outra.

:::

???

Então hash igual deixa a gente na dúvida. E quando o hash é diferente? Veja a primeira janela, `md CAD`, que vale 314 e tem resto 2.


??? Checkpoint

Como o hash de `md CAD` (2) é diferente do hash do padrão (12), dá para descartar essa janela sem olhar nenhuma letra dela?

::: Gabarito

Sim. Palavras iguais sempre dão o mesmo número e, portanto, o mesmo hash. Se os hashes são diferentes, as palavras com certeza são diferentes.

**Resumindo:** hash diferente descarta a janela com certeza; hash igual só diz que ela *talvez* seja o padrão, e aí é preciso comparar letra por letra.

:::

???

Então estamos de volta à força bruta? Ainda podemos cair nela, mas só nas janelas em que o hash bate. Com um primo $q$ grande, colisões são raras, e na grande maioria das janelas uma comparação entre dois inteiros já basta para descartar. A comparação letra por letra fica reservada para as poucas janelas suspeitas: as ocorrências de verdade e uma ou outra colisão. (O nosso $q = 13$ é minúsculo, por isso as colisões aparecem logo.)

Rolling hash
------------

Falta um detalhe importante. Para usar o hash, precisamos do hash de **todas** as janelas do texto.


??? Checkpoint

Suponha que, para cada janela, a gente monte o número olhando as $m$ letras da janela e depois tire o resto por $q$. Qual seria o custo total para todas as janelas, em função de $n$ e $m$?

**Dica:** quantas janelas existem e quanto custa montar o número de cada uma?

::: Gabarito

**Passo 1.** Montar o número de uma janela olha $m$ letras, então custa $O(m)$.

**Passo 2.** São $n - m + 1$ janelas, então o total é da ordem de $n \cdot m$.

**Passo 3.** É o **mesmo** custo da força bruta. Trocamos comparações de letras por contas com letras e não ganhamos nada. Pior: ainda gastamos tempo calculando o hash.

**Resumindo:** o hash só vale a pena se for possível calculá-lo **sem olhar a janela inteira de novo** a cada passo.

:::

???

??? Checkpoint

Compare a janela da posição 0, `md CAD`, com a da posição 1, `md ADA`. O que mudou de uma para a outra?

::: Gabarito

O `md C` saiu pela esquerda e um `md A` entrou pela direita. O trecho `md AD` do meio continua lá, só que uma casa mais à esquerda.

Em geral, de uma janela para a seguinte **uma letra sai e uma letra entra**, e as outras $m - 1$ letras continuam.

:::

???

Se quase tudo continua igual, dá para aproveitar o número da janela atual para calcular o da próxima?


??? Checkpoint

A janela atual é `md CAD`, de número 314. A próxima janela é `md ADA`, de número 141. Sem olhar para o texto de novo, use apenas o número 314, a letra que saiu (`md C`, valor 3) e a letra que entrou (`md A`, valor 1) para chegar em 141.

**Dica:** faça em duas etapas. Primeiro tire da conta o dígito que saiu (quanto ele vale na posição em que estava?). Depois pense no que acontece com os dígitos que sobraram quando a janela anda uma casa.

::: Gabarito

**Passo 1.** Tirar a letra que saiu. O `md C` valia 3 na casa das centenas, ou seja, $3 \cdot 100$:

$$314 - 3 \cdot 100 = 14$$

**Passo 2.** Deslocar os dígitos que sobraram uma casa para a esquerda, multiplicando por 10:

$$14 \cdot 10 = 140$$

**Passo 3.** Colocar a letra que entrou na casa das unidades:

$$140 + 1 = 141$$

**Resumindo:** $141 = (314 - 3 \cdot 100) \cdot 10 + 1$. São poucas contas, e o número de contas não depende de $m$. (O valor 100, que é $10^{m-1}$, só precisa ser calculado uma vez, no início.)

:::

???

Essa é a ideia do **rolling hash**, o hash que "rola" junto com a janela. Chamando de $h$ o número da janela atual, de $\text{saiu}$ o valor da letra que sai e de $\text{entrou}$ o valor da letra que entra, o número da próxima janela é

$$(h - \text{saiu} \cdot 10^{m-1}) \cdot 10 + \text{entrou}$$

e cada atualização custa tempo **constante**, não importa o tamanho do padrão. Foi isso que faltava para a ideia das impressões digitais valer a pena.

Veja a fórmula em ação na troca de `md CAD` para `md ADA`, a mesma que você acabou de fazer na mão:

:rolling-hash

Só falta combinar isso com o resto da divisão, porque não queremos carregar o número inteiro, só o resto por $q$. A boa notícia é que o resto de uma soma, de uma subtração ou de uma multiplicação pode ser calculado a partir dos restos (a demonstração fica de fora). Então fazemos a mesma conta usando só restos, trocando $10^{m-1} = 100$ pelo resto dele, que é $100 - 7 \cdot 13 = 9$. Vamos testar na mesma troca de janelas, de `md CAD` (resto 2) para `md ADA`.


??? Checkpoint

Use a fórmula só com restos para chegar ao resto da janela `md ADA` (saiu `md C`, valor 3; entrou `md A`, valor 1). Você vai chegar a um número negativo: como transformá-lo no resto de verdade, entre 0 e 12?

**Dica:** some múltiplos de 13 até o número ficar entre 0 e 12. E confira: o resto de 141 por 13 é 11.

::: Gabarito

Substituindo na fórmula o resto atual (2), a letra que saiu (3), a que entrou (1) e o resto de $10^{m-1}$ (9), temos

$$(2 - 3 \cdot 9) \cdot 10 + 1 = -249$$

Para achar o resto de verdade, somamos múltiplos de 13 até cair entre 0 e 12. Como $20 \cdot 13 = 260$,

$$-249 + 260 = 11$$

que bate com o resto de 141. Ou seja, a conta pode dar negativa, e o resto de verdade é o valor entre 0 e 12 equivalente a ela. Em C, o operador `md %` pode devolver um número negativo, então o código precisa corrigir isso somando $q$.

:::

???

Funcionou, e agora você já sabe a armadilha do negativo. Com isso, o hash de cada janela custa tempo constante e cabe numa variável.

O algoritmo completo
--------------------

Agora temos todas as peças. O pseudocódigo que você foi consertando ao longo do caminho (trocar a soma pela base 10, tirar o resto, conferir letra por letra quando os restos batem e atualizar o resto com o rolling hash) é o Rabin-Karp. Ele tem três partes:

* **preparar:** calcular o resto do padrão, o resto da primeira janela e o resto de $10^{m-1}$, uma única vez;

* **conferir:** em cada janela, se o resto bate com o do padrão, comparar letra por letra;

* **deslizar:** passar para a janela seguinte atualizando o resto com o rolling hash.

Conferir e deslizar se repetem, uma vez por janela. Descrito em alto nível:

``` txt
preparar:
    calcula o resto do padrão
    calcula o resto da primeira janela do texto
    calcula o resto de 10 elevado a (m - 1), uma única vez

para cada posição i em que a janela cabe no texto (de 0 até n - m):
    conferir:
        se o resto da janela é igual ao resto do padrão:
            compara a janela com o padrão letra por letra
            se todas as letras casaram:
                anota que o padrão ocorre na posição i

    deslizar:
        se ainda existe uma próxima janela:
            tira da conta a letra que saiu
            desloca os dígitos uma casa para a esquerda
            soma a letra que entrou
            se o resultado ficou negativo, soma q para corrigir
```

Vamos traduzir isso para C, uma parte de cada vez. Para ficar fiel ao exemplo, as letras valem A = 1, B = 2, C = 3 e assim por diante, a base é 10 e o primo é 13:

``` c
#define BASE 10  // cada letra é um "dígito" em base 10
#define Q 13     // o primo usado para tirar o resto

int valor(char c) {
    return c - 'A' + 1;  // A = 1, B = 2, C = 3, ...
}
```

Começando pelo **preparar**. A forma mais ingênua de calcular o resto do padrão seria montar o número inteiro e só depois dividir por 13, mas aí voltaríamos ao número que não cabe numa variável. Dá para fazer melhor: ler as letras da esquerda para a direita e carregar só o resto.


??? Checkpoint

Você já leu as letras `md D` e `md A` do padrão e guardou só o resto delas, que é 2 (porque $41 = 3 \cdot 13 + 2$). Usando apenas esse 2 e o valor da próxima letra (`md E`, valor 5), como chegar ao resto de 415 por 13?

::: Gabarito

A letra nova entra na casa das unidades, e as letras que já estavam lá sobem uma casa, o que multiplica o resto por 10:

$$2 \cdot 10 + 5 = 25 \qquad\text{e}\qquad 25 \bmod 13 = 12$$

que é exatamente o resto de 415.

**Resumindo:** a cada letra nova, `md hash = (hash * BASE + valor(letra)) % Q`. Basta uma passada pelo padrão, e o número guardado nunca passa de 12.

:::

???

É só repetir essa conta a cada letra. O mesmo laço serve para a primeira janela do texto e, de quebra, para o resto de $10^{m-1}$, que é o 1 multiplicado por 10 (sempre tirando o resto) $m - 1$ vezes:

``` c
int hash_padrao = 0;
int hash_janela = 0;
int potencia = 1;

for (int k = 0; k < m; k++) {
    hash_padrao = (hash_padrao * BASE + valor(P[k])) % Q;
    hash_janela = (hash_janela * BASE + valor(T[k])) % Q;
    if (k > 0) {
        potencia = (potencia * BASE) % Q;  // no fim: BASE^(m-1) % Q
    }
}
```

Agora o **conferir**. Dentro do laço das janelas, com `md i` sendo a posição em que a janela começa, ele só compara letra por letra quando os restos batem.


??? Checkpoint

Escreva o trecho do **conferir** em C. Reaproveite o que puder do código da força bruta.

::: Gabarito

É o laço de dentro da força bruta, protegido por um `md if` que olha os restos antes:

``` c
if (hash_janela == hash_padrao) {
    int j = 0;
    while (j < m && T[i + j] == P[j]) {
        j++;
    }
    if (j == m) {
        printf("achei em %d\n", i);
    }
}
```

:::

???

Por fim, o **deslizar**. A fórmula você já deduziu, então agora é só passá-la para o C. O trecho abaixo está quase pronto:

``` c
if (i + m < n) {
    int saiu = valor(T[i]);
    int entrou = valor(T[i + m]);

    hash_janela = /* complete aqui */;

    if (hash_janela < 0) {
        hash_janela += Q;  // o % do C pode dar negativo
    }
}
```


??? Checkpoint

Escreva a expressão que falta, usando `md saiu`, `md entrou`, `md potencia`, `md BASE` e `md Q`.

::: Gabarito

``` c
hash_janela = ((hash_janela - saiu * potencia) * BASE + entrou) % Q;
```

A subtração `md hash_janela - saiu * potencia` tira a letra que saiu, multiplicar por `md BASE` desloca os dígitos que sobraram e somar `md entrou` coloca a letra nova. O `md % Q` mantém o resultado pequeno e, como a conta pode ficar negativa, o `md if` logo abaixo soma `md Q` para corrigir.

É a mesma fórmula do rolling hash, só que usando restos.

:::

???

Repare também no `md if (i + m < n)` de fora: a última janela não tem uma próxima, e sem essa proteção o código leria `md T[n]`, que já está fora do texto.

Juntando as três partes, o código completo fica assim:

``` c
#define BASE 10  // cada letra é um "dígito" em base 10
#define Q 13     // o primo usado para tirar o resto

int valor(char c) {
    return c - 'A' + 1;  // A = 1, B = 2, C = 3, ...
}

void rabin_karp(char *T, int n, char *P, int m) {
    int hash_padrao = 0;
    int hash_janela = 0;
    int potencia = 1;

    // preparar: restos do padrão e da primeira janela
    for (int k = 0; k < m; k++) {
        hash_padrao = (hash_padrao * BASE + valor(P[k])) % Q;
        hash_janela = (hash_janela * BASE + valor(T[k])) % Q;
        if (k > 0) {
            potencia = (potencia * BASE) % Q;  // no fim: BASE^(m-1) % Q
        }
    }

    for (int i = 0; i + m <= n; i++) {
        // conferir: só olha as letras se os restos bateram
        if (hash_janela == hash_padrao) {
            int j = 0;
            while (j < m && T[i + j] == P[j]) {
                j++;
            }
            if (j == m) {
                printf("achei em %d\n", i);
            }
        }

        // deslizar: rolling hash para a próxima janela
        if (i + m < n) {
            int saiu = valor(T[i]);
            int entrou = valor(T[i + m]);
            hash_janela = ((hash_janela - saiu * potencia) * BASE + entrou) % Q;
            if (hash_janela < 0) {
                hash_janela += Q;  // o % do C pode dar negativo
            }
        }
    }
}
```

Vamos ver o algoritmo rodando no nosso exemplo, com $q = 13$ e resto do padrão igual a 12. Use as setas para acompanhar: o sinal entre as duas linhas compara o resto da janela com o resto do padrão e, quando os restos são iguais, as letras são comparadas uma a uma, como na força bruta (em vermelho ficam as que casaram).

:rabin-karp

Lembra das 14 comparações da força bruta? Hora de ver quanto o filtro do resto economiza.


??? Checkpoint

Quantas comparações de letras o Rabin-Karp fez no nosso exemplo?

**Dica:** só as janelas com resto 12 são conferidas, e a conferência para no primeiro erro, igual na força bruta.

::: Gabarito

**Passo 1.** Os restos iguais a 12 estão nas posições 2, 5 e 8.

**Passo 2.** Posição 2 (`md DAE`): 3 comparações. Posição 8 (`md DAE`): 3 comparações. Posição 5 (`md DBH`): `md D` = `md D` e depois `md B` ≠ `md A`, são 2 comparações.

**Passo 3.** $3 + 3 + 2 = 8$ comparações, contra 14 da força bruta.

O resto funcionou como um filtro: só as três janelas suspeitas foram conferidas, e uma delas era alarme falso.

:::

???

Em um exemplo tão pequeno a diferença é modesta, mas repare no que aconteceu com seis das nove janelas: foram descartadas sem olhar nenhuma letra. Num texto de milhões de letras, isso muda tudo. Mas será que é *sempre* assim? Para responder, precisamos olhar o custo do algoritmo.

Quanto custa?
-------------

Vamos olhar cada parte separadamente. Começando pelo **preparar**: o primeiro laço do código roda $m$ vezes, calculando de uma vez só o resto do padrão, o da primeira janela e o de $10^{m-1}$. Então o custo é $O(m)$. Já o **deslizar** é mais interessante:


??? Checkpoint

Cada atualização do rolling hash faz um número fixo de contas, que não depende de $m$. Qual é o custo total de **deslizar** ao longo do texto inteiro?

::: Gabarito

Já sabemos que são $n - m + 1$ janelas, e a primeira já começa posicionada, então o número de deslizes é uma unidade a menos: $n - m$. Como cada deslize custa $O(1)$, o total é

$$(n - m) \cdot O(1) = O(n)$$

:::

???

Até aqui tudo é linear. Falta a parte de **conferir**, e ela é a única que muda de um caso para outro. Chame de $k$ o número de janelas **suspeitas**: as que passam pelo filtro do resto, sejam elas ocorrências de verdade ou colisões.


??? Checkpoint

Somando preparar, deslizar e conferir, qual é o custo total do Rabin-Karp em função de $n$, $m$ e $k$?

**Dica:** cada janela suspeita é conferida letra por letra.

::: Gabarito

Cada janela suspeita é comparada letra por letra, o que custa até $O(m)$. São $k$ janelas suspeitas, então conferir custa $O(k \cdot m)$. As janelas que não passam pelo filtro custam só a comparação de dois inteiros, que já está contada no deslizar.

Somando preparar, deslizar e conferir:

$$O(m) + O(n) + O(k \cdot m) = O(n + m + k \cdot m)$$

:::

???

Tudo depende de $k$. Vamos reaproveitar o texto de 12 letras A, do pior caso da força bruta, aquele em que toda janela é `md AAA` ($n = 12$, $m = 3$, $q = 13$), e caçar os extremos, agora para o Rabin-Karp.


??? Checkpoint

Toda janela do texto `md AAAAAAAAAAAA` é `md AAA`, que vale 111. Com o padrão `md AAB` (que vale 112), quantas comparações de letras o Rabin-Karp faz?

**Dica:** como todas as janelas são iguais, basta calcular o resto de uma delas e o resto do padrão.

::: Gabarito

Dividindo por 13, temos

$$111 = 8 \cdot 13 + 7 \qquad\text{e}\qquad 112 = 8 \cdot 13 + 8$$

então o resto de todas as 10 janelas é 7 e o resto do padrão é 8. Nenhuma janela tem resto igual ao do padrão, ou seja, $k = 0$ e são **0** comparações de letras.

Com $k = 0$ sobra só $O(n + m)$, **linear**.

:::

???

Zero comparações, contra as 30 que a força bruta fazia nesse mesmo caso! Esse é o melhor caso, e também o caso esperado quando as colisões são raras e o padrão ocorre poucas vezes. Agora o outro extremo: será que dá para estragar o filtro?


??? Checkpoint

No mesmo texto, que padrão de 3 letras faz **todas** as janelas serem suspeitas?

::: Gabarito

O mais óbvio é o próprio `md AAA`, com resto 7, igual ao das janelas. Aí as 10 janelas são suspeitas ($k = 10$) e cada conferência custa 3 comparações, então são $10 \cdot 3 = 30$ comparações, as mesmas da força bruta (e ainda com o trabalho extra de calcular os restos).

**Resumindo:** o texto é o mesmo do caso anterior, e a diferença está em quantas janelas o resto deixa passar. Quando $k$ é da ordem de $n$, o total é $O(n \cdot m)$, **igual à força bruta**.

:::

???

Esse é o pior caso. Mas repare que, aqui, o padrão ocorre em todas as janelas. Será que o pior caso só acontece quando o padrão aparece de verdade?


??? Checkpoint

Desafio: ache um padrão de 3 letras que **não** ocorre em `md AAAAAAAAAAAA`, mas que ainda faz todas as janelas serem suspeitas.

**Dica:** some 13 ao número de `md AAA` (111) e veja qual palavra de 3 letras tem esse número.

::: Gabarito

Somar 13 a um número não muda o resto da divisão por 13. Então, partindo do número de `md AAA`,

$$111 + 13 = 124$$

temos outro número com o mesmo resto 7. E 124 tem os dígitos 1, 2 e 4, ou seja, é o padrão `md ABD`. Todas as 10 janelas são suspeitas, mas nenhuma é uma ocorrência: são 10 colisões. Em cada janela a comparação para na segunda letra (`md A` = `md A` e `md A` ≠ `md B`), o que dá $10 \cdot 2 = 20$ comparações.

As janelas suspeitas contam ocorrências **e** colisões. O pior caso do Rabin-Karp não depende de o padrão aparecer no texto, só de o filtro deixar passar muita coisa.

:::

???

Isso resume a história do algoritmo: ele é linear enquanto o filtro funciona e vira força bruta quando o filtro falha. Quanto à memória, além do texto e do padrão o algoritmo só guarda alguns números: o resto do padrão, o resto da janela atual, o resto de $10^{m-1}$ e o próprio $q$. Então a memória adicional é $O(1)$ nos dois casos.

Resumindo
---------

A força bruta recomeça a comparação do zero em cada janela. O Rabin-Karp troca isso por um hash, uma impressão digital que cabe numa variável, e só compara letra por letra quando os hashes batem. O rolling hash garante que cada hash novo custa tempo constante, e a conferência final garante que a resposta está sempre certa. O algoritmo é rápido enquanto o hash descarta quase todas as janelas. Se muitas passarem pelo filtro, ele volta a ser tão lento quanto a força bruta.

O que ficou de fora
-------------------

Para manter o foco no mecanismo do hash e no custo do algoritmo, este handout deixou algumas coisas de lado de propósito:

* como escolher a base e o primo $q$ na prática. Aqui usamos base 10 e $q = 13$ só para caber na mão, e a base precisa ser maior que o maior valor de letra. Na prática usam-se primos bem maiores, e as contas pedem `md long long` para não estourar. Escolher bem exige teoria de números, e para entender o algoritmo basta saber que esse primo existe e deve ser grande;

* por que, com um bom $q$, as colisões são raras. Isso exige uma análise probabilística do tempo esperado, que é um assunto bem avançado e específico. Aqui vimos só o efeito: com poucas janelas suspeitas, o algoritmo é linear;

* buscar vários padrões ao mesmo tempo, situação em que o Rabin-Karp se destaca, e aplicações como detecção de plágio. São usos do algoritmo e só fazem sentido depois de entender como ele funciona;

* a comparação com outros algoritmos de busca em texto, como o KMP (Knuth-Morris-Pratt, nome dos três pesquisadores que o criaram). Isso exigiria apresentar um segundo algoritmo, o que dobraria o conteúdo.