## Exercícios Complementares

### Listas

Nos exercícios abaixo, os `p*` são pilhas, `f*` são filas, de inteiros, inicialmente vazias. O comando `p1 = [ 1, 2, 3 ]` corresponde à inserção, em ordem, dos valores 1, 2 e 3 na pilha `p1`.
O que será impresso em cada exercício se ao final cada pilha e cada fila forem esvaziadas com um laço como o abaixo?
```c
  printf("p1: ");
  while (!vazio(p1)) {
      printf("%d ", remove(p1));
  }
  printf("\n");
```
1. ```c
   p = [ 1, 2, 3 ];
   while (!vazio(p)) {
       insere(f, remove(p));
   }
   ```
2. ```c
   f = [ 1, 2, 3 ];
   while (!vazio(p)) {
       insere(p, remove(f));
   }
   ```
3. ```c
   f = [ 1, 2, 3, 4 ];
   while (!vazio(f)) {
       insere(p1, remove(f));
       insere(p2, remove(f));
   }
   while (!vazio(p1)) {
       insere(p2, remove(p1));
   }
   while (!vazio(p2)) {
       insere(p1, remove(p2));
       insere(f, remove(p1))
   }
   ```
4. ```c
   f = [ 1, 2, 3, 4 ];
   while (!vazio(f)) {
       insere(p, remove(f));
       insere(p, remove(f));
       insere(f, remove(p));
   }
   ```
5. A inserção em uma fila é feita pela função C abaixo:
   ```c
   void insere(struct fila *f, int val)
   {
       struct nó *n = malloc(sizeof(*n));
       n->val = val;
       n->prox = f->prim;
       f->prim = n;
       f->n++;
   }
   ```
   Dê a possível declaração de `struct fila` e `struct nó`, e a implementação da função de remoção, que retorna o próximo valor da fila ou `-1` se estiver varia.
6. Refaça a questão acima, trocando "fila" por "pilha".
7. Se um programa usa uma estrutura do tipo "deque", e todas as inserções feitas pelo programa são realizadas no final do deque, e todas as remoções no início, que estrutura de dados poderia ser usada pelo programa em substituição ao deque, sem prejuízo a seu funcionamento?

### Árvores

1. Considere uma ABB não auto equilibrada inicialmente vazia, na qual são inseridos os valores, em ordem, `7 3 9 2 5 8 19 1 40 6 25 4 12 14 18`. Qual a altura final da árvore?
2. Na árvore acima, é feito um percurso "em ordem". Qual a ordem de visita dos nós?
3. Se `a` é um ponteiro para o nó raiz da árvore anterior, o que será impresso se for executado `f(a)`, com `f` como abaixo? Considere que `esq` e `dir` são ponteiros para a árvore filha erquerda e direita do nó, e `dado` o valor do dado no nó.
   ```c
   void f(árvore *a)
   {
       if (a == NULL) {
           printf(".");
           return;
       }
       f(a->esq);
       f(a->dir);
       printf("%d ", a->dado);
   }
   ```
4. Na mesma árvore, que será impresso chamando `g(a)`? E chamando `h(a)`?
   ```c
   void g(árvore *a)
   {
       if (a == NULL) {
           printf(".");
           return;
       }
       h(a->esq);
       h(a->dir);
       printf("%d ", a->dado);
   }

   void h(árvore *a)
   {
       if (a == NULL) return;
       printf("%d ", a->dado);
       g(a->dir);
       g(a->esq);
   }
   ```
5. Ainda na mesma árvore, qual o valor retornado chamando `i(a)`? E `j(a)`?
   ```c
   int i(árvore *a)
   {
       if (a == NULL) return 1;
       return 2 * a->dado + i(a->dir);
   }

   int j(árvore *a)
   {
       return a == NULL ? 0 : 1 + j(a->dir) + j(a->esq);
   }
   ```
6. Uma fila de prioridade é geralmente implementada em uma árvore heap. Nessa árvore, os nós são colocados em um vetor, e a posição de um nó é calculada, economizando-se o espaço para ponteiros e simplificando o gerenciamento da memória utilizada pelos nós da árvore. A seu ver, por que não é usual essa forma de alocação para uma árvore binária de busca?
7. Implemente uma função recursiva que retorna o maior valor em uma árvore binária (não ABB).
   Os valores na árvore são inteiros positivos; a função deve retornar -1 caso não encontre o elemento procurado.
8. Implemente uma função não recursiva que retorna o maior valor em uma ABB.
   Os valores na árvore são inteiros positivos; a função deve retornar -1 caso não encontre o elemento procurado.

### Grafos

Considere o grafo orientado `AB7, AC2, CD3, DE9, CE1, EB4, DB2, CE8`.

1. O grafo é acíclico?
2. O grafo é conexo?
1. O grafo é uma árvore?
1. Dê um exemplo de ordem topológica para os nós dessa grafo, ou diga por que não é possível.
3. Mostre uma árvore geradora de custo mínimo do grafo.
4. Qual o resultado da execucão do algoritmo de Dijkstra à partir do nó `D` do grafo?
