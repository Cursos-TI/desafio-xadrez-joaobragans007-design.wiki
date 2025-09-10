#include <stdio.h>

#define N 8 // tamanho do tabuleiro de xadrez (8x8)

// Função para imprimir tabuleiro com posições válidas
void imprimirTabuleiro(int tabuleiro[N][N]) {
    for (int i = 0; i < N; i++) {
        for (int j = 0; j < N; j++) {
            printf("%d ", tabuleiro[i][j]);
        }
        printf("\n");
    }
    printf("\n");
}

// ----------- NÍVEL MESTRE: Função recursiva para Bispo ------------
void movimentoBispo(int x, int y, int tabuleiro[N][N]) {
    if (x < 0 || y < 0 || x >= N || y >= N) return;
    tabuleiro[x][y] = 1;

    movimentoBispo(x+1, y+1, tabuleiro);
    movimentoBispo(x-1, y-1, tabuleiro);
    movimentoBispo(x+1, y-1, tabuleiro);
    movimentoBispo(x-1, y+1, tabuleiro);
}

int main() {
    int tabuleiro[N][N] = {0};

    // ---------- NÍVEL NOVATO ----------
    printf("Movimentação do Bispo (diagonal a partir de 3,3):\n");
    movimentoBispo(3, 3, tabuleiro);
    imprimirTabuleiro(tabuleiro);

    // Torre para a direita (linha fixa)
    printf("Movimentação da Torre para a direita (linha 4, col 2):\n");
    int torre[N][N] = {0};
    int linha = 4, coluna = 2;
    for (int j = coluna; j < N; j++) {
        torre[linha][j] = 1;
    }
    imprimirTabuleiro(torre);

    // Rainha para a esquerda (linha fixa)
    printf("Movimentação da Rainha para a esquerda (linha 5, col 6):\n");
    int rainha[N][N] = {0};
    linha = 5; coluna = 6;
    for (int j = coluna; j >= 0; j--) {
        rainha[linha][j] = 1;
    }
    imprimirTabuleiro(rainha);

    // ---------- NÍVEL AVENTUREIRO ----------
    printf("Movimentação do Cavalo em L (posição 4,4):\n");
    int cavalo[N][N] = {0};
    int movimentos[8][2] = {
        {2, 1}, {2, -1}, {-2, 1}, {-2, -1},
        {1, 2}, {1, -2}, {-1, 2}, {-1, -2}
    };

    int x = 4, y = 4;
    cavalo[x][y] = 9; // posição inicial do cavalo
    for (int i = 0; i < 8; i++) {
        int nx = x + movimentos[i][0];
        int ny = y + movimentos[i][1];
        if (nx >= 0 && ny >= 0 && nx < N && ny < N) {
            cavalo[nx][ny] = 1;
        }
    }
    imprimirTabuleiro(cavalo);

    // ---------- NÍVEL MESTRE ----------
    printf("Movimentação avançada do Cavalo (com loops, continue/break):\n");
    int cavalo2[N][N] = {0};
    cavalo2[2][2] = 9; // cavalo em (2,2)

    for (int dx = -2; dx <= 2; dx++) {
        for (int dy = -2; dy <= 2; dy++) {
            if (dx == 0 || dy == 0 || dx == dy || dx == -dy) continue; // ignora movimentos inválidos
            if ((dx*dx + dy*dy) != 5) continue; // regra do movimento em L
            int nx = 2 + dx, ny = 2 + dy;
            if (nx < 0 || ny < 0 || nx >= N || ny >= N) continue;
            cavalo2[nx][ny] = 1;
        }
    }
    imprimirTabuleiro(cavalo2);

    return 0;
}
