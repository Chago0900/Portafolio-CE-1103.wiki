Welcome to the The Almost Best Portafolio-CE-1103 wiki ever! 

 
##  Conceptos Básicos en la Programación Orientada a Objetos  
**Objeto:**  
Se caracteriza por dos cosas:  
• Cualidades  
• Comportamientos  
Todos los objetos son referencias  

**Abtracción:**  
Tomar algo complicado y expresarlo en términos propios // Modelar en base a conceptos básicos  

**Encapsulamiento:**  
Privar los atributos de ser cambiados, solo leídos  
• Todos los atributos de los objetos deben ser private  

**Modificadores de acceso:**  
• Public:  
• Private:  
• Protected:  
• Friendly… nada:

**Overload:**  
Dos métodos con el mismo nombre, pero diferentes parámetros  
  
**Polimorfismo**  
Definir clases diferentes que tienen metodos iguales, pero se comportan diferente
  
**Código:**  
Crear clases que sirvan de “molde” para crear objetos en la clase principal con aquellos atributos. Clases = Moldes de los objetos  


##   UML y Patrones de Diseño

**SDLS (Software Development Lifecycle)**  
1. Recopilacion de requerimientos  
2. Analisis de requerimientos  
3. Diseño de software  
4. Implementacion  
5. Pruebas  
6. Instalacion y mantenimiento  

**Modelo de cascada / Waterfall:**  
Crisis de Software  
En orden concreto  
Falló después de un tiempo  
Modelo en espiral:  
Rational Unified Process:  
• UML  
Ingenieria de Software  
Codigo/Software de calidad:  
• Que funcione  
• Que sea mantenible  
• Que sea reusable  
• Que se ajuste al tiempo y presupuesto del proyecto  

Tutelada por SEI  
Existen estándares ISO  

## UML y Patrones de Diseño  

**Diseño Orientado a Objetos:**   
•	Modelo para guiar al programador durante el proceso de diseño de software bajo el paradigma OO  
•	Provee un conjunto de principios para calificar qué tan bien está el diseño de software  

**Primera Fase:** Modelo Conceptual  
•	Entender el dominio del problema y crear un modelo conceptual. Este modelo se puede hacer a criterio del diseñador  
•	Debe ser fácil de entender  
•	Story Board  
•	Cómo calza el software en el cuadro completo?  

**Segunda Fase:** Análisis  
•	Construir historias de usuario / Requerimientos  
•	User Stories siguen un formato: (“Entrevistar usuarios”)  
“Yo como __(rol)__ quiero ser capaz de __(acción)__ con el fin de __(objetivos)__”  
•	Se pueden crear prototipos para entender mejor el problema  

**Tercera Fase:** Arquitectura  
•	Definir la estructura de la solución para cumplir los requerimientos funcionales y de calidad  
•	Documentar las decisiones  

**Cuarta Fase:** Diseño Detallado  
•	Construir, de forma iterativa, un diseño del sistema por construir  
Paso #1: Identifique las clases  
•	Busque los sustantivos en las historias de usuario  
•	Algunos sustantivos se convertirán en clases. Otros se eliminarán y otros se unen  
•	Las clases deben tener una sola responsabilidad  
Paso #2: Identifique asociaciones  
•	Identificar cómo interactúan entre sí  
•	Una asociación tiende a convertirse en un articulo  
Paso #3: Identifique atributos y métodos  

## Patrones de Diseño  
•	Un patrón es una regularidad  
•	En el software hay regularidades o problemas recurrentes  
•	Reutilizar buenas soluciones es una buena práctica conocida por los ingenieros de software (Basar nuevas soluciones en experiencias previas)  

**Patrón de Diseño**  
•	Solución general para un problema común en un contexto dado  
•	Es una buena práctica  
•	Son conocidas por muchos profesionales a nivel mundial  

Hay tres categorías de Patrones de Diseño:   
 **Creacionales:** Determinan cómo crear objetos  
•	Patrón Factory: crea una clase factory que crea objetos concretos mediante un selector. El caller no conoce las clases concretas  
•	*Builder: Delegar la construcción de una clase compleja a una clase complementaria.  


public class Phone {  
     private camara;  
     private touchID;  
     private radio;  
     public Phone (Builder builder) {  
         this.camara = builder.camara;  
          …………………….  
     }  
     Public static class Builder  
     Phonepl = new Phone    
  

•	Singleton: Patrón que permite restringir la instanciación de una clase. Únicamente se puede instanciar una sola clase.  


public class Singleton {  
     private static Singleton instance = null;  
     private Singleton() {  
          ………………..   
          ………………..  
     }  
     public void doSomething() {  
         …………………  
         …………………  
     }  
     public static Singleton getInstance() {  
          if (instance == null) {  
               instance = new Singleton () {  
          }  
          return instance;  
     }  
}  

main:  
          Singleton.getInstance().doSomething();  
          Singleton var = Singleton.getInstance();  
     
  
•	Prototype  




**Estructurales:** cómo usar objetos entre sí mediante composición   
•	Adapter  
•	Bridge  
•	Cumposite  
•	Decorator  
•	*Facade: Crea una clase que funciona como fachada para un subsistema complejo. El caller interactúa con el Facade y no con el subsistema directamente  
•	Proxy  

**De comportamiento:** cómo comunicar objetos sin componentes directamente  
•	Intérprete  
•	Cadena de responsabilidad  
•	Comando  
•	Iterador  
•	Memento  
•	Observer  


## Estructuras de datos lineales  

TDA   
•	Tipos de datos abstractos  
•	Fundamento matemático  
•	Listas enlazadas:   
Add  
addFirst  
addLast  
remove  
removeFirst  
•	Arboles  
•	Grafos  
•	Colas/Pilas  

**Arrays**    
•	Colección finita y bien definida de elementos de “x” tipo  
•	Cada elemento está contiguo uno al otro en memoria  
•	Pros:   
Lectura / Escritura rápida  
•	Contras:   
Eliminación / Inserción en posiciones aleatorias si no hay espacio  
No puede crecer/decrecer por demanda  

  
Int [ ] a = new int [8]  
a [0] = 10;  
a [7] = 20;  

sys.out (a[3])  

**Matrices** (Arrays multidimensionales)   
•	No todos los elementos están contiguos  
int [ ] [ ] m = new int [2] [2];  

## Listas enlazadas  

•	Estructura de datos dinámica  
•	Crece o decrece por demanda  
•	No está contigua en memoria  
•	Lista secuencial de elementos  
•	Cada elemento es un nodo  

                                                                                    ||

•	Un nodo es un objeto compuesto por dos elementos:  
El valor que guarda o dato  
Referencia al siguiente elemento de la lista  




                                               
                                                          
•	La lista tiene una referencia al primer elemento  

Package list  
___ nodo  
public list       
    
class nodo {  
     int dato;  
     nodo next;  
     public nodo (int dato) {  
          this.dato = dato;  
          thist.next = null;  
     }  
}  

public class list {  
     private nodo first;  
     public list ( ) {  
          this.first = null;  
     }  
public void addLast (int e) {  
     if (this.first == null  
     }               

**Listas simples**   
.  
.  
.  
public void addFirst (int element) {  
     if (this.first == null) {  
          this.first = new Node (element);  
     }else {  
          Node temp = new Node (element);  
          temp.next = this.first;  
          this.first = temp;  
     }  
}  



public void deletefirst ( ) {                                                                                                                       
     if (this.first == null) {  
          return;  
     }else {  
          Node temp = this.first;  
          this.first = temp.next;  
          temp.next = null;  
     }  

public void delete last ( ) {  
     if (this.first != null) {  
          if (this.first.next == null) {  
               this.first = null;  
          }else {  
               node temp = this.first;  
               while (temp.next.next != null){  
                    temp = temp.next;  
          }  
}  




**Listas dobles**  
•	Se puede navegar hacia atrás  

void addFirst (int element) {  
     if (this.first == null){  
          this.first = new Node (element);  
     }else {  
          Node n = new Node (element);  
          n.next = this.first;  
          this.first.prev = n;  
          this.first = n;  
     }  




**Listas circulares**   
•	Es una lista en la que cada nodo tiene un sucesor y un predecesor  

El sucesor “último” es el “primero”  
El predecesor del “primero” es el “último”  

•	Iniciando en cualquier nodo, se puede reconocer la lista completa  
•	El “first” apunta al “último elemento”  
•	Son útiles cuando se necesita acceder rápidamente el inicio/fin de la lista  
•	El recorrido se detiene cuando el current es igual al first  

**Pilas**  
•	Conjunto de elementos colocados uno sobre el otro  
•	Únicamente se puede acceder el último elemento insertado  
•	Siempre se inserta al final (el final se llama tope)  
•	Naturaleza LIFO (Last input, first output)  
•	Tiene 3 operaciones:  
  
Push: insertar un elemento en el tope  
Pop: eliminar el elemento en el tope  
Peek: ver el elemento en el tope  

•	Se puede implementar con listas o con arrays  

class Stack {  
     private int maxsize;  
     private Object [ ] Stackarray;  
     private int topPosition = -1;  

     void push (Object newObject) {  
          if (topPosition < maxSize){  
               Stackarray [++topPosition] = newObject;  
          }  
     }  
     Object pop ( ) {  
          return Stackarray [topPosition--];  
     }  
}  

## Algoritmos de ordenamiento  

•	Mantener listas de elementos ordenados es importante para facilitar las búsquedas  
•	Una lista de elementos desordenados no permite realizar búsquedas de manera eficiente  
•	Hay muchos algoritmos de ordenamiento  
•	La meta es encontrar algoritmos cada vez más eficientes  

**Selección Sort:**  
•	Consiste en buscar el menor elemento, sacarlo de la lista, ponerlo en otra y repetir hasta que la lista original esté vacía  
•	Este enfoque es costoso en términos de espacio  
•	Se puede mejorar  
static void selectSort() {  
     int end = size – 1;  
     for (int current = 0, current < end; current ++) {  
          swap (current, minimo(current, end));                 / /current = primero de la lista  
     }  
}  

**Bubble Sort:**  
•	Consiste en “empujar” el mayor hacia el final de la lista  
•	Únicamente se comparan elementos adyacentes  
  
class BubbleSort 
{ 
    void bubbleSort(int arr[]) 
    { 
        int n = arr.length; 
        for (int i = 0; i < n-1; i++) 
            for (int j = 0; j < n-i-1; j++) 
                if (arr[j] > arr[j+1]) 
                { 
                    // swap arr[j+1] and arr[i] 
                    int temp = arr[j]; 
                    arr[j] = arr[j+1]; 
                    arr[j+1] = temp; 
                } 
    } 
  
    /* Prints the array */
    void printArray(int arr[]) 
    { 
        int n = arr.length; 
        for (int i=0; i<n; ++i) 
            System.out.print(arr[i] + " "); 
        System.out.println(); 
    } 
  
    // Driver method to test above 
    public static void main(String args[]) 
    { 
        BubbleSort ob = new BubbleSort(); 
        int arr[] = {64, 34, 25, 12, 22, 11, 90}; 
        ob.bubbleSort(arr); 
        System.out.println("Sorted array"); 
        ob.printArray(arr); 
    } 
} 

**Radixsort**  
class Radix { 
  
    // A utility function to get maximum value in arr[] 
    static int getMax(int arr[], int n) 
    { 
        int mx = arr[0]; 
        for (int i = 1; i < n; i++) 
            if (arr[i] > mx) 
                mx = arr[i]; 
        return mx; 
    } 
  
    // A function to do counting sort of arr[] according to 
    // the digit represented by exp. 
    static void countSort(int arr[], int n, int exp) 
    { 
        int output[] = new int[n]; // output array 
        int i; 
        int count[] = new int[10]; 
        Arrays.fill(count,0); 
  
        // Store count of occurrences in count[] 
        for (i = 0; i < n; i++) 
            count[ (arr[i]/exp)%10 ]++; 
  
        // Change count[i] so that count[i] now contains 
        // actual position of this digit in output[] 
        for (i = 1; i < 10; i++) 
            count[i] += count[i - 1]; 
  
        // Build the output array 
        for (i = n - 1; i >= 0; i--) 
        { 
            output[count[ (arr[i]/exp)%10 ] - 1] = arr[i]; 
            count[ (arr[i]/exp)%10 ]--; 
        } 
  
        // Copy the output array to arr[], so that arr[] now 
        // contains sorted numbers according to curent digit 
        for (i = 0; i < n; i++) 
            arr[i] = output[i]; 
    }
}


##     Árboles B

* Son árboles n-arios (Pueden tener más de 2 hijos.
* Optimizados para estar almacenados en el disco. Los árboles vistos hasta el momento asumen que están en memoria completamente.  
⮕ No es factible si hay muchos datos.
* El problema de tener una estructura en disco es la latencia asociada a estos.
* Los discos son sumamente lentos en comparación a la memoria principal.
* Los B-trees están optimizados para no tenes tantas operaciones en el disco.
* Un B-tree gráficamente:
* Los B-trees reducen la profundidad del árbol.
* Siempre está balanceado.
* Los nodos se llaman páginas.
* La excepción de la raíz, los nodos siempre están medio llenos.
* Un B-tree de orden m tiene las siguientes características.  
⮕ Todas las hojas están en el mismo nivel  
⮕ Todos los nodos tienen a lo sumo m ramas (y m-1 llaves)  
⮕ Como mínimo cada nodo (excepto la raíz) tiene al menos m/2 ramas  

![B-Tree](https://static.javatpoint.com/ds/images/b-tree.png)


//---------- CLASE ARBOL------------------//  
public class Arbol {  

	private NodoArbol raiz;  
	private int tamanio;  
	private int altura;  

	// contruir un arbol vacio  
	public Arbol() {  
		raiz = null;  
		tamanio = 0;  
	}  

	public synchronized boolean agregarNodo(String valorInsertar, ListaEnlazadaSimple lista_ocurrencias) {  
  
		Collator comparador = Collator.getInstance();  
		comparador.setStrength(Collator.TERTIARY);  
		NodoArbol nuevo = new NodoArbol(valorInsertar, lista_ocurrencias);  

		if (raiz == null) {  
			raiz = nuevo;  
			tamanio++;  
		} else {  
			NodoArbol auxiliar = raiz;  
			NodoArbol padre;  
			while (true) {  
				padre = auxiliar;  
				if (comparador.compare(valorInsertar, auxiliar.datos) == 0) {  
					tamanio++;  
					return false;  
				} else {  
					if (comparador.compare(valorInsertar, auxiliar.datos) < 0) {  
						auxiliar = auxiliar.nodoIzquierdo;  
						if (auxiliar == null) {  
							padre.nodoIzquierdo = nuevo;  
							tamanio++;  
							return true;  
						}  
					} else {  
						auxiliar = auxiliar.nodoDerecho;  
						if (auxiliar == null) {  
							padre.nodoDerecho = nuevo;  
							tamanio++;  
							return true;  
						}  
					}  
				}  
			}  
		}  
		return true;  
	}  

	// Metodo para buscar un Nodo en el arbol  //
	public NodoArbol buscarNodo(String valor) {  
		NodoArbol aux = raiz;  
		Collator comparador = Collator.getInstance();  
		comparador.setStrength(Collator.TERTIARY);  
  
		while (!aux.datos.equals(valor)) {  
			if (comparador.compare(valor, aux.datos) < 0) {  
				aux = aux.nodoIzquierdo;  
			} else {  
				aux = aux.nodoDerecho;  
			}  
  
			if (aux == null) {  
				return null;  
			}  
		}  
		return aux;  
	}  

	public int getTamanio() {  
		return tamanio;  
	}  
  
	// altura arbol  
	String[] niveles;  

	public void imprimirNivel() {  
		niveles = new String[altura + 1];  

		imprimirNivel(raiz, 0);  
		for (int i = 0; i < niveles.length; i++) {  
			System.out.println(niveles[i] + " En nivel: " + i);  
		}  
	}  

	private void imprimirNivel(NodoArbol pivote, int nivel2) {  
		if (pivote != null) {  
			niveles[nivel2] = pivote.getDatos() + ", " + ((niveles[nivel2] != null) ? niveles[nivel2] : "");  
			imprimirNivel(pivote.getNododerecho(), nivel2 + 1);  
			imprimirNivel(pivote.getNodoizquierdo(), nivel2 + 1);  
		}  
	}  

	public int retornarAltura() {  
		altura = 0;  
		retornarAltura(raiz, 1);  
		return altura;  
	}  

	private void retornarAltura(NodoArbol reco, int nivel) {  
		if (reco != null) {  
			retornarAltura(reco.getNodoizquierdo(), nivel + 1);  
			if (nivel > altura) {  
				altura = nivel;  
			}  
			retornarAltura(reco.getNododerecho(), nivel + 1);  
		}  
	}  
  
	/**  
	 * Elimina arbol  
	 */  
	public void eliminar() {  
		// Elimina el valor y la referencia a los demas nodos.  
		raiz = null;  
		// Reinicia el contador de tamanio de la lista a 0.  
		tamanio = 0;  
	}  

}// fin clase arbol  

public class NodoArbol {  

	// miembros de acceso  
	public NodoArbol nodoIzquierdo;  
	public NodoArbol nodoDerecho;  
	public String datos;  
	public ListaEnlazadaSimple lista_ocurrencias;  

	// iniciar dato y hacer de este nodo un nodo hoja  
	public NodoArbol(String datos, ListaEnlazadaSimple lista_ocurrencias) {  
		this.lista_ocurrencias = lista_ocurrencias;  
		this.datos = datos;  
		this.nodoIzquierdo = null; // el nodo no tiene hijos  
		this.nodoDerecho = null;  
	}  

	public void setNodoizquierdo(NodoArbol nodoizquierdo) {  
		this.nodoIzquierdo = nodoizquierdo;  
	}  

	public void setNododerecho(NodoArbol nododerecho) {  
		this.nodoDerecho = nododerecho;  
	}  

	public void setDatos(String datos) {  
		this.datos = datos;  
	}  

	public void setLista_ocurrencias(ListaEnlazadaSimple lista_ocurrencias) {  
		this.lista_ocurrencias = lista_ocurrencias;  
	}  

	public NodoArbol getNodoizquierdo() {  
		return nodoIzquierdo;  
	}  

	public NodoArbol getNododerecho() {  
		return nodoDerecho;  
	}  

	public String getDatos() {  
		return datos;  
	}  

	public ListaEnlazadaSimple getLista_ocurrencias() {  
		return lista_ocurrencias;  
	}  

} // fin clase nodoarbol  

###     Árboles de Expresión

* Una expresión una secuencia de "tokens" (componentes léxicos que siguen una estructura específica)  
⮕ operadores / palabras clave...   
* Un árbol de expresión es un árbol binario con las siguientes propiedades:  
⮕ Cada hoja es un operando    
⮕ Cada raíz son operadores   
⮕ Cada subárbol es una subexpresión  
* Los compiladores usan árboles de  expresión extensamente  

###       a * (b + c) + d

![](http://www.it.uc3m.es/java/2012-13/units/arboles/guides/2/img/ast_tree.jpg)

* Para convertir el árbol a expresión, simplemente se debe recorrer el árbol con alguna de las siguientes formas:   
⮕ Infijo (hijo izq, raíz, hijo derecho)   
⮕ Postfijo (izquierdo, derecha, raíz)   
⮕ Prefijo (raíz, izquierdo, derecho)

###      ((a+b) * (c-d))

![](https://users.dcc.uchile.cl/~bebustos/apuntes/cc30a/Estructuras/arbolExpresiones.gif)
     


## Estructuras de datos generales

* Los grafos son estructuras de datos generales aplicables en muchas áreas como 
⮕ Sociología  
⮕ Química  
⮕ Geografía  
⮕ Criminología  

* Un grafo G agrupa entidades ue representan conceptos
* Se compone de vértices / nodos que representan cada entidad y de aristas / arcos que representan relaciones entre los nodos

![](http://www.hci.uniovi.es/Products/DSTool/images/grafos/estructura1.gif)

* Un grupo puede ser dirigido o no dirigido. El ejemplo anterior es un grafo no dirigido. El siguiente es un grafo dirigido

![](http://www.hci.uniovi.es/Products/DSTool/images/grafos/estructura2.gif)


* Los arcos pueden tener magnitud, creando un grafo con peso

![](http://matematicasparacomputadora.weebly.com/uploads/1/3/9/6/13968799/7283403.png?388)


* El grado de un nodo es la cantidad de conexiones en las que participa. Por ejemplo: v1 = 2
* En un grafo dirigido hay garfo saliente y entrante

* Un camino P = {v0, v1, v2,...vn} es el conjunto de vértices que conectan v0 ⮕ vn
* Un ciclo es un camino que empieza y terminan en el mismo nodo
* Un grafo es acíclico si no tiene ciclos
* Un DAG (Directed aclyclic graph) es un nodo dirigido sin ciclos.


### Cómo se implementa un grafo?

* Hay dos formas :  
⮕ Matriz de adyacencia  
⮕ Listas de adyacencia  

### Matriz de adyacencia

* Dado un grafo de n vértices, se construye una matriz de n x n donde cada elemento aij tiene uno de los elementos de los siguientes valores:
⮕ 1 si hay arco ai - aj  
⮕ 0 en caso contrario  

![](http://1.bp.blogspot.com/_GGEsIjhj-Ro/S--QDhMNeHI/AAAAAAAAADI/6t1bWnnBQq4/s320/Matriz+Adyacentes.jpg)

* Una lista de adyacencia es una lista enlazada donde cada elemento es un nod de grafo. Cada elemento tiene una lista con sus conexiones

![](https://upload.wikimedia.org/wikipedia/commons/6/6f/Listas_de_adyacencia.jpg)


### Cómo se recorre un grafo?

* Se recorre desde un nodo específico y hasta recorrer todos los nodos alcanzables

⮕ Recorrido por anchura (FiFo) : 

![](https://pazmorales.files.wordpress.com/2014/06/imagen-1.png)

⮕ Recorrido por profundidad (LiFo) : 

![](https://pazmorales.files.wordpress.com/2014/06/imagen-2.png)





## La ruta más corta entre un nodo y el resto

* Es uno de los problemas más comunes de grafos
* Edgar Dijsktra propone un algoritmo que calcula la ruta más corta
⮕ Grafo con peso  
⮕ Grafo dirigido  

![Distancia entre nodos de un grafo](https://lamdiscreta.files.wordpress.com/2011/12/1.jpg)

### Pasos

* Asignar a todos los nodos infinitos menos al inicial

⮕ A: null  
⮕ B: infinito  
⮕ C: infinito  
⮕ D: infinito  
⮕ E: infinito  

* Calcular el valor a todos los nodos a partir de A

⮕ A: null  
⮕ B: 8
⮕ C: infinito  
⮕ D: 7
⮕ E: infinito  
⮕ F: infinito

* Seleccionar el nodo menor y nos movemos a este. Se recalculan usando el nuevo nodo como "puente". (Calcular la ruta más corta al nodo)(El mayor es infinito)

⮕ A: null  
⮕ B: 8
⮕ C: 10  
⮕ D: 7
⮕ E: 11
⮕ F: infinito  (Siempre va a a ser mayor a los demás)

* Se sigue seleccionando el menor no visitado y se recalcula


