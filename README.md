# Codigo-bank
Contiene el codigo del funcionamiento de la fila dentro de un banco
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct persona {
    char nombre[30];
    char estado;   // 'P' preferente, 'N' normal
    char tramite[25];
    int id;

    struct persona *sig;
    struct persona *ant;
} Persona;

// Crear persona
Persona *crearPersona(char nombre[], char estado, char tramite[], int id) {
    Persona *nuevo = (Persona*)malloc(sizeof(Persona));
    if (nuevo == NULL) {
        printf("Error al asignar memoria\n");
        return NULL;
    }
    strcpy(nuevo->nombre, nombre);
    nuevo->estado = estado;
    strcpy(nuevo->tramite, tramite);
    nuevo->id = id;

    nuevo->sig = NULL;
    nuevo->ant = NULL;

    return nuevo;
}

// Insertar preferente (al inicio)
Persona *insertarPreferente(Persona *cabeza, char nombre[], char tramite[], int id) {
    Persona *nuevo = crearPersona(nombre, 'P', tramite, id);
    if (nuevo == NULL) return cabeza;

    if (cabeza != NULL) {
        nuevo->sig = cabeza;
        cabeza->ant = nuevo;
    }
    return nuevo; // el nuevo se convierte en la cabeza
}

// Insertar normal (al final)
Persona *insertarNormal(Persona *cabeza, char nombre[], char tramite[], int id) {
    Persona *nuevo = crearPersona(nombre, 'N', tramite, id);
    if (nuevo == NULL) return cabeza;

    if (cabeza == NULL) {
        return nuevo; // primer elemento de la lista
    } else {
        Persona *aux = cabeza;
        while (aux->sig != NULL) { // recorrer hasta el último
            aux = aux->sig;
        }
        aux->sig = nuevo;
        nuevo->ant = aux;
        return cabeza; // la cabeza no cambia
    }
}

// Mostrar la fila
void mostrarFila(Persona *cabeza) {
    Persona *aux = cabeza;
    if (aux == NULL) {
        printf("\nLa fila está vacía.\n");
        return;
    }
    printf("\n--- FILA DEL BANCO ---\n");
    while (aux != NULL) {
        printf("ID: %d | Nombre: %s | Estado: %c | Tramite: %s\n",
               aux->id, aux->nombre, aux->estado, aux->tramite);
        aux = aux->sig;
    }
    printf("----------------------\n");
}

// Atender persona (eliminar primero)
Persona *atenderPersona(Persona *cabeza) {
    if (cabeza == NULL) {
        printf("La fila está vacía.\n");
        return NULL;
    }
    Persona *aux = cabeza;
    printf("Atendiendo a: %s (ID: %d)\n", aux->nombre, aux->id);

    cabeza = aux->sig;
    if (cabeza != NULL) cabeza->ant = NULL;

    free(aux);
    return cabeza;
}

// Eliminar por ID
Persona *eliminarPorID(Persona *cabeza, int id) {
    if (cabeza == NULL) {
        printf("La fila está vacía.\n");
        return NULL;
    }
    Persona *aux = cabeza;

    while (aux != NULL && aux->id != id) {
        aux = aux->sig;
    }

    if (aux == NULL) {
        printf("No se encontró persona con ID %d\n", id);
        return cabeza;
    }

    if (aux->ant != NULL) aux->ant->sig = aux->sig;
    else cabeza = aux->sig; // eliminamos al primero

    if (aux->sig != NULL) aux->sig->ant = aux->ant;

    printf("Eliminado: %s (ID: %d)\n", aux->nombre, aux->id);
    free(aux);

    return cabeza;
}

// Menú
int main() {
    Persona *cabeza = NULL; // inicio de la lista
    int opcion, id;
    char nombre[30], tramite[25];
    char estado;

    do {
        printf("\n--- MENU BANCO ---\n");
        printf("1. Insertar persona\n");
        printf("2. Mostrar fila\n");
        printf("3. Atender persona\n");
        printf("4. Eliminar por ID\n");
        printf("5. Salir\n");
        printf("Elige una opcion: ");
        scanf("%d", &opcion);

        switch(opcion) {
            case 1:
                printf("Nombre: ");
                scanf(" %s", nombre);
                printf("Tramite: ");
                scanf(" %s", tramite);
                printf("ID: ");
                scanf("%d", &id);
                printf("Estado (P = preferente, N = normal): ");
                scanf(" %c", &estado);

                if (estado == 'P' || estado == 'p')
                    cabeza = insertarPreferente(cabeza, nombre, tramite, id);
                else
                    cabeza = insertarNormal(cabeza, nombre, tramite, id);
                break;

            case 2:
                mostrarFila(cabeza);
                break;

            case 3:
                cabeza = atenderPersona(cabeza);
                break;

            case 4:
                printf("ID a eliminar: ");
                scanf("%d", &id);
                cabeza = eliminarPorID(cabeza, id);
                break;

            case 5:
                printf("Saliendo...\n");
                break;

            default:
                printf("Opcion invalida.\n");
        }

    } while (opcion != 5);

    return 0;
}