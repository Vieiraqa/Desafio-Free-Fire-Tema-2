#include <stdio.h>
#include <string.h>

#define MAX_ITENS 10

// Estrutura do item
typedef struct {
    char nome[31];
    char tipo[21];
    int quantidade;
} Item;

Item mochila[MAX_ITENS];
int contador = 0;

// Inserir item
void inserirItem() {
    if (contador >= MAX_ITENS) {
        printf("\nA mochila está cheia! É preciso remover um item antes.\n");
        return;
    }

    printf("\nDigite o nome do item: ");
    scanf(" %30s", mochila[contador].nome);

    printf("Digite o tipo do item: ");
    scanf(" %20s", mochila[contador].tipo);

    printf("Digite a quantidade: ");
    scanf("%d", &mochila[contador].quantidade);

    contador++;
    printf("\nItem inserido com sucesso!\n");
}

// Remover item
void removerItem() {
    if (contador == 0) {
        printf("\nA mochila está vazia. Nada para remover.\n");
        return;
    }

    char nomeBusca[31];
    printf("\nDigite o nome do item que deseja remover: ");
    scanf(" %30s", nomeBusca);

    int encontrado = -1;

    // Procurar item
    for (int i = 0; i < contador; i++) {
        if (strcmp(mochila[i].nome, nomeBusca) == 0) {
            encontrado = i;
            break;
        }
    }

    if (encontrado == -1) {
        printf("\nItem nao encontrado.\n");
        return;
    }

    // Remover deslocando
    for (int i = encontrado; i < contador - 1; i++) {
        mochila[i] = mochila[i + 1];
    }

    contador--;
    printf("\nItem removido com sucesso!\n");
}

// Listar itens
void listarItens() {
    if (contador == 0) {
        printf("\nA mochila está vazia.\n");
        return;
    }

    printf("\n--- Itens na mochila ---\n");
    for (int i = 0; i < contador; i++) {
        printf("\nItem %d:\n", i + 1);
        printf("Nome: %s\n", mochila[i].nome);
        printf("Tipo: %s\n", mochila[i].tipo);
        printf("Quantidade: %d\n", mochila[i].quantidade);
    }
}

int main() {
    int opcao;

    do {
        printf("\n===== MENU =====\n");
        printf("1 - Inserir item\n");
        printf("2 - Remover item\n");
        printf("3 - Listar itens\n");
        printf("0 - Sair\n");
        printf("Escolha: ");
        scanf("%d", &opcao);

        switch (opcao) {
            case 1: inserirItem(); break;
            case 2: removerItem(); break;
            case 3: listarItens(); break;
            case 0: printf("\nSaindo...\n"); break;
            default: printf("\nOpcao invalida!\n");
        }

    } while (opcao != 0);

    return 0;
}
