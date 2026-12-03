#include <stdio.h>

int main() {
    int A[2][3] = {{0,5,0},{3,0,0}};
    int B[2][3] = {{0,2,0},{0,4,0}};
    int S[2][3], T[3][2];

    int i, j;

    printf("Matrix A:\n");
    for(i=0; i<2; i++) {
        for(j=0; j<3; j++)
            printf("%d ", A[i][j]);
        printf("\n");
    }

    printf("\nTranspose of A:\n");
    for(i=0; i<2; i++) {
        for(j=0; j<3; j++)
            T[j][i] = A[i][j];
    }

    for(i=0; i<3; i++) {
        for(j=0; j<2; j++)
            printf("%d ", T[i][j]);
        printf("\n");
    }

    printf("\nMatrix B:\n");
    for(i=0; i<2; i++) {
        for(j=0; j<3; j++)
            printf("%d ", B[i][j]);
        printf("\n");
    }

    printf("\nSum of A + B:\n");
    for(i=0; i<2; i++) {
        for(j=0; j<3; j++) {
            S[i][j] = A[i][j] + B[i][j];
            printf("%d ", S[i][j]);
        }
        printf("\n");
    }

    return 0;
}
