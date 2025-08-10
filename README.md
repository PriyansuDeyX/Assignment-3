Reverse an array (Hackerrank: Arrays - DS)
c
Copy code
#include <stdio.h>

void reverseArray(int arr[], int n) {
    int start = 0, end = n - 1;
    while (start < end) {
        int temp = arr[start];
        arr[start] = arr[end];
        arr[end] = temp;
        start++;
        end--;
    }
}

int main() {
    int arr[] = {1, 4, 3, 2};
    int n = sizeof(arr) / sizeof(arr[0]);
    reverseArray(arr, n);
    printf("Reversed array: ");
    for (int i = 0; i < n; i++)
        printf("%d ", arr[i]);
    return 0;
}






5. Check if matrix is sparse
c
Copy code
#include <stdio.h>
#include <stdbool.h>

#define ROWS 3
#define COLS 3

bool isSparse(int mat[ROWS][COLS]) {
    int zeroCount = 0;
    for (int i = 0; i < ROWS; i++)
        for (int j = 0; j < COLS; j++)
            if (mat[i][j] == 0)
                zeroCount++;
    return zeroCount > (ROWS * COLS) / 2;
}

int main() {
    int mat[ROWS][COLS] = {{0, 0, 3},
                            {0, 0, 0},
                            {0, 7, 0}};
    if (isSparse(mat))
        printf("Matrix is sparse");
    else
        printf("Matrix is not sparse");
    return 0;
}







6. Add two polynomials
Polynomial represented as array where index = power, value = coefficient.

c
Copy code
#include <stdio.h>

#define MAX 100

void addPolynomials(int poly1[], int poly2[], int result[], int size) {
    for (int i = 0; i < size; i++)
        result[i] = poly1[i] + poly2[i];
}

int main() {
    int poly1[MAX] = {5, 0, 10, 6};  // 5 + 0x + 10x^2 + 6x^3
    int poly2[MAX] = {1, 2, 4};      // 1 + 2x + 4x^2
    int result[MAX] = {0};

    int size = 4; // max degree + 1
    addPolynomials(poly1, poly2, result, size);

    printf("Sum polynomial: ");
    for (int i = size - 1; i >= 0; i--) {
        if (result[i] != 0) {
            printf("%dx^%d ", result[i], i);
            if (i > 0) printf("+ ");
        }
    }
    return 0;
}







#include <stdio.h>

#define MAX 100

void multiplyPolynomials(int poly1[], int size1, int poly2[], int size2, int result[]) {
    for (int i = 0; i < size1; i++) {
        for (int j = 0; j < size2; j++) {
            result[i + j] += poly1[i] * poly2[j];
        }
    }
}

int main() {
    int poly1[MAX] = {5, 0, 10, 6}; // 5 + 0x + 10x^2 + 6x^3
    int poly2[MAX] = {1, 2, 4};     // 1 + 2x + 4x^2
    int result[MAX] = {0};

    int size1 = 4, size2 = 3;
    multiplyPolynomials(poly1, size1, poly2, size2, result);

    printf("Product polynomial: ");
    for (int i = size1 + size2 - 2; i >= 0; i--) {
        if (result[i] != 0) {
            printf("%dx^%d ", result[i], i);
            if (i > 0) printf("+ ");
        }
    }
    return 0;
}





Dynamic array operations (HackerRank style)
c
Copy code
#include <stdio.h>
#include <stdlib.h>

int main() {
    int N, Q;
    scanf("%d %d", &N, &Q);
    
    int **seqList = (int **)malloc(N * sizeof(int *));
    int *sizes = (int *)calloc(N, sizeof(int));
    
    for (int i = 0; i < N; i++)
        seqList[i] = NULL;
    
    int lastAnswer = 0;
    for (int i = 0; i < Q; i++) {
        int type, x, y;
        scanf("%d %d %d", &type, &x, &y);
        int idx = (x ^ lastAnswer) % N;
        
        if (type == 1) {
            sizes[idx]++;
            seqList[idx] = (int *)realloc(seqList[idx], sizes[idx] * sizeof(int));
            seqList[idx][sizes[idx] - 1] = y;
        } 
        else if (type == 2) {
            int pos = y % sizes[idx];
            lastAnswer = seqList[idx][pos];
            printf("%d\n", lastAnswer);
        }
    }
    return 0;
}





9. Identity matrix check
c
Copy code
#include <stdio.h>
#include <stdbool.h>

#define N 3

bool isIdentityMatrix(int mat[N][N]) {
    for (int i = 0; i < N; i++) {
        for (int j = 0; j < N; j++) {
            if ((i == j && mat[i][j] != 1) ||
                (i != j && mat[i][j] != 0))
                return false;
        }
    }
    return true;
}

int main() {
    int mat[N][N] = {{1, 0, 0},
                     {0, 1, 0},
                     {0, 0, 1}};
    if (isIdentityMatrix(mat))
        printf("Matrix is identity");
    else
        printf("Matrix is not identity");
    return 0;
}







(Matrix sorted row-wise and column-wise)

c
Copy code
#include <stdio.h>

#define N 3

int countZeros(int mat[N][N]) {
    int count = 0;
    int row = 0, col = N - 1;
    while (row < N && col >= 0) {
        if (mat[row][col] == 0) {
            count += col + 1; // all elements in this row till col are 0
            row++;
        } else {
            col--;
        }
    }
    return count;
}

int main() {
    int mat[N][N] = {{0, 0, 1},
                     {0, 1, 1},
                     {0, 1, 1}};
    printf("Number of zeros: %d", countZeros(mat));
    return 0;
}




1. Linked list insertion (at end)
c
Copy code
#include <stdio.h>
#include <stdlib.h>

struct Node {
    int data;
    struct Node* next;
};

struct Node* insertAtEnd(struct Node* head, int data) {
    struct Node* newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->data = data;
    newNode->next = NULL;

    if (head == NULL)
        return newNode;

    struct Node* temp = head;
    while (temp->next != NULL)
        temp = temp->next;
    temp->next = newNode;

    return head;
}

void printList(struct Node* head) {
    while (head != NULL) {
        printf("%d ", head->data);
        head = head->next;
    }
}

int main() {
    struct Node* head = NULL;

    head = insertAtEnd(head, 1);
    head = insertAtEnd(head, 2);
    head = insertAtEnd(head, 3);

    printList(head);
    return 0;
}







2. Insert in middle of linked list
c
Copy code
#include <stdio.h>
#include <stdlib.h>

struct Node {
    int data;
    struct Node* next;
};

int getCount(struct Node* head) {
    int count = 0;
    while (head) {
        count++;
        head = head->next;
    }
    return count;
}

struct Node* insertInMiddle(struct Node* head, int data) {
    int count = getCount(head);
    int mid = count / 2;

    struct Node* newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->data = data;

    if (head == NULL) {
        newNode->next = NULL;
        return newNode;
    }

    struct Node* temp = head;
    for (int i = 1; i < mid; i++)
        temp = temp->next;

    newNode->next = temp->next;
    temp->next = newNode;

    return head;
}

void printList(struct Node* head) {
    while (head != NULL) {
        printf("%d ", head->data);
        head = head->next;
    }
}

int main() {
    struct Node* head = NULL;
    head = insertInMiddle(head, 1);
    head = insertInMiddle(head, 2);
    head = insertInMiddle(head, 3);
    head = insertInMiddle(head, 4);

    printList(head);
    return 0;
}







Delete a node (by position)
c
Copy code
#include <stdio.h>
#include <stdlib.h>

struct Node {
    int data;
    struct Node* next;
};

struct Node* deleteNode(struct Node* head, int position) {
    if (head == NULL) return NULL;

    struct Node* temp = head;

    if (position == 1) {
        head = head->next;
        free(temp);
        return head;
    }

    for (int i = 1; temp != NULL && i < position - 1; i++)
        temp = temp->next;

    if (temp == NULL || temp->next == NULL)
        return head;

    struct Node* next = temp->next->next;
    free(temp->next);
    temp->next = next;

    return head;
}

void printList(struct Node* head) {
    while (head) {
        printf("%d ", head->data);
        head = head->next;
    }
}

int main() {
    struct Node* head = NULL;
    head = deleteNode(head, 1); // safe even if empty
    return 0;
}






Search in linked list
c
Copy code
#include <stdio.h>
#include <stdlib.h>
#include <stdbool.h>

struct Node {
    int data;
    struct Node* next;
};

bool search(struct Node* head, int key) {
    while (head) {
        if (head->data == key)
            return true;
        head = head->next;
    }
    return false;
}

int main() {
    struct Node a = {1, NULL};
    struct Node b = {2, NULL};
    struct Node c = {3, NULL};
    a.next = &b;
    b.next = &c;

    if (search(&a, 2))
        printf("Found");
    else
        printf("Not Found");

    return 0;
}





Reverse linked list
c
Copy code
#include <stdio.h>
#include <stdlib.h>

struct Node {
    int data;
    struct Node* next;
};

struct Node* reverseList(struct Node* head) {
    struct Node* prev = NULL;
    struct Node* current = head;
    struct Node* next = NULL;

    while (current != NULL) {
        next = current->next;
        current->next = prev;
        prev = current;
        current = next;
    }
    return prev;
}

void printList(struct Node* head) {
    while (head) {
        printf("%d ", head->data);
        head = head->next;
    }
}

int main() {
    struct Node a = {1, NULL};
    struct Node b = {2, NULL};
    struct Node c = {3, NULL};
    a.next = &b;
    b.next = &c;

    struct Node* newHead = reverseList(&a);
    printList(newHead);
    return 0;
}









Check if linked list is circular
c
Copy code
#include <stdio.h>
#include <stdlib.h>
#include <stdbool.h>

struct Node {
    int data;
    struct Node* next;
};

bool isCircular(struct Node* head) {
    if (head == NULL) return false;
    struct Node* temp = head->next;
    while (temp != NULL && temp != head)
        temp = temp->next;
    return (temp == head);
}

int main() {
    struct Node* head = NULL;
    // Example creation and test
    return 0;
}
