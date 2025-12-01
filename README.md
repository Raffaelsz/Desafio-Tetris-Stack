# Desafio-Tetris-Stack
#include <stdio.h>
#include <stdlib.h>
#include <string.h>


typedef struct {
    char nome[20];
} Peca;

/* Fila (peças futuras) */
typedef struct {
    Peca fila[MAX];
    int ini, fim, tam;
} Fila;

/* Pilha (peças reservadas) */
typedef struct {
    Peca pilha[MAX];
    int topo;
} Pilha;


void initFila(Fila *f){ f->ini=0; f->fim=0; f->tam=0; }
int filaVazia(Fila *f){ return f->tam==0; }
int filaCheia(Fila *f){ return f->tam==MAX; }

void enfileirar(Fila *f, Peca p){
    if(filaCheia(f)){ printf("Fila cheia!\n"); return; }
    f->fila[f->fim] = p;
    f->fim = (f->fim+1) % MAX;
    f->tam++;
}

Peca desenfileirar(Fila *f){
    Peca v = {"Vazia"};
    if(filaVazia(f)){ printf("Fila vazia!\n"); return v; }
    Peca aux = f->fila[f->ini];
    f->ini = (f->ini+1) % MAX;
    f->tam--;
    return aux;
}


void initPilha(Pilha *p){ p->topo = -1; }
int pilhaVazia(Pilha *p){ return p->topo == -1; }
int pilhaCheia(Pilha *p){ return p->topo == MAX-1; }

void push(Pilha *p, Peca x){
    if(pilhaCheia(p)){ printf("Pilha cheia!\n"); return; }
    p->pilha[++p->topo] = x;
}

Peca pop(Pilha *p){
    Peca v = {"Vazia"};
    if(pilhaVazia(p)){ printf("Pilha vazia!\n"); return v; }
    return p->pilha[p->topo--];
}

int main(){
    Fila f;
    Pilha p;
    initFila(&f);
    initPilha(&p);

    Peca atual = {"Nenhuma"};
    int op;

    do {
        printf("\n--- TRETIRS TRACK ---\n");
        printf("1 - Adicionar peça futura\n");
        printf("2 - Jogar próxima peça\n");
        printf("3 - Reservar peça atual\n");
        printf("4 - Recuperar peça reservada\n");
        printf("0 - Sair\nEscolha: ");
        scanf("%d", &op);

        if(op == 1){
            Peca x;
            printf("Nome da peça: ");
            scanf("%s", x.nome);
            enfileirar(&f, x);
        }

        else if(op == 2){
            atual = desenfileirar(&f);
            printf("Peça jogada: %s\n", atual.nome);
        }

        else if(op == 3){
            if(strcmp(atual.nome, "Nenhuma")==0)
                printf("Nenhuma peça para reservar!\n");
            else {
                push(&p, atual);
                printf("Peça reservada!\n");
                strcpy(atual.nome, "Nenhuma");
            }
        }

        else if(op == 4){
            Peca r = pop(&p);
            if(strcmp(r.nome,"Vazia")!=0)
                printf("Peça recuperada: %s\n", r.nome);
        }

    } while(op != 0);

    printf("Jogo encerrado.\n");
    return 0;
}
