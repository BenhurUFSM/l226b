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

*continua...*
