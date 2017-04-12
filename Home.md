Welcome to the lista_archivo wiki!

#include<stdio.h>
#include<stdlib.h>

typedef struct nodo
{
	struct nodo *anterior;
	int info;
	struct nodo *siguiente;
}*pnodo,*lista;

lista iniclista()
{
	return(NULL);
}
void inslista(lista *l,int valor)
{
	pnodo aux_nodo;
	lista aux;
	aux_nodo=(pnodo)malloc(sizeof(struct nodo));
	aux_nodo->anterior=aux_nodo->siguiente=NULL;
	aux_nodo->info=valor;
	
	if(*l==NULL)
	{
		*l=aux_nodo;
	}
	else
	{
		aux=*l;
		while(aux->siguiente==NULL)
		{
			aux=aux->siguiente;
		}
		aux->siguiente=aux_nodo;
		aux_nodo->anterior=aux;
	}
}
void imprimirlista(lista l)
{
	lista aux;
	aux=l;
	printf("\n\n Lista\n\n");
	while(aux!=NULL){
		printf("\n valor = %i\n",aux->info);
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

int tam_lista(lista* l){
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
	int tam;
	
	if(archivo!=NULL)
	{
		printf("Archivo creado con exito \n");
	}
	printf("%s Archivo",nombre);
	fclose(archivo);
	
	tam=tam_lista(&l);
	
	while(aux!=NULL){

		fwrite(&unEntero,1,sizeof(int),archivo);
	}
	

		
}

leer_lista();

void main()
{
	lista l;
	l=iniclista();
	
	crear_archivo();
	inslista(&l,3);
	imprimirlista(l);
	inslista(&l,5);
	imprimirlista(l);
	inslista(&l,7);
	imprimirlista(l);
	inslista(&l,9);
	imprimirlista(l);
	

	
}
