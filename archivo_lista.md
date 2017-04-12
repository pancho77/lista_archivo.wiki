#include<stdio.h>
#include<stdlib.h>

typedef struct nodo{
	struct nodo *anterior;
	int info;
	struct nodo *siguiente;
}*pnodo,*lista;

lista iniclista()
{
	return(NULL);
}

int inslista(lista *l,int valor)
{
	pnodo nuevo_nodo;
	pnodo aux1, aux2;
	nuevo_nodo=(pnodo)malloc(sizeof(struct nodo));
	nuevo_nodo->anterior=nuevo_nodo->siguiente=NULL;
	nuevo_nodo->info=valor;
	
	aux1=*l;
	if((*l)==NULL)
	{
		(*l)=nuevo_nodo;
		nuevo_nodo->siguiente=aux1;
	}
	else
	{
		aux2=aux1;
		aux1=aux1->siguiente;
		aux2->siguiente=nuevo_nodo;
		nuevo_nodo->siguiente=aux1;
	}
	return 1;
}
void imprimirlista(lista l)
{
	lista aux;
	aux=l;
	printf("\n\n Lista\n\n");
	while(aux!=NULL){
		printf("\n[%i]\n",aux->info);
		aux=aux->siguiente;
	}
}
void eliminarlista(lista *l)
{	lista aux;
	aux=*l;
	if(aux==NULL){printf("\n error no se puede eliminar datos de una lista vacia");
	}
	else
	{
		while(aux->siguiente != NULL){aux=aux->siguiente;
		}
		if(aux->anterior == NULL){*l=NULL;
		}
		else{
			aux->anterior->siguiente=NULL;
		}
		free(aux);
	}
}

int tam_lista(lista l){
	lista aux;
	aux=l;
	int cont=0;
	while(aux!=NULL){
		cont=aux->info;
		aux=aux->siguiente;
	}
	return cont;
}

void crear_archivo(lista *l)
{
	FILE *archivo;
	char nombre[10]="datos.txt";
	archivo=fopen(nombre,"w");
	int tam,unEntero;
	lista aux=*l;
	
	if(archivo!=NULL)
	{
		printf("Archivo creado con exito \n");
	}
	printf("%s Archivo",nombre);
		
	//tam=tam_lista(&l);
	
	while(aux!=NULL){
        unEntero=aux->info;
		fwrite(&unEntero,1,sizeof(int),archivo);
		aux=aux->siguiente;
	}
	fclose(archivo);
}

void main()
{
	lista l;
	l=iniclista();
	
	crear_archivo(&l);
	inslista(&l,3);
	inslista(&l,5);
	imprimirlista(l);
	
	
}